# Streaming guide

Use one decoder per subscription. Your HTTP client handles connection setup, transfer decoding, and decompression. Feed the resulting bytes to the decoder in arrival order. The [first test](start.md#read-a-stream) shows how to drain each chunk.

## Pause within a chunk

If the consumer needs time to process an event, keep the current chunk and `at` together. Calling `next` again with the updated offset resumes where the previous call stopped. Resetting `at` too early would replay data.

```blood
namespace examples

test "pause between two events in one chunk" {
    let stream = eventsource.Decoder.new()
    let chunk = "id: 41\ndata: red\n\nid: 42\ndata: blue\n\n"
    let at = 0u64
    let assert .Some(first) = stream.next(chunk, mut at)?
    assert first.data == "red"
    assert stream.last_event_id() == "41"
    let assert .Some(second) = stream.next(chunk, mut at)?
    assert second.data == "blue"
    assert stream.next(chunk, mut at)? is .None
    stream.finish()
}
```

Each returned `Event` owns its strings. You can retain an event after releasing the chunk. A `.None` result means there are no more complete events in that chunk. Only your HTTP client knows when the body has ended.

## Decode a split UTF-8 character one byte at a time

In this test the two bytes of `é` arrive separately. The decoder waits for the end of the line before decoding its bytes.

```blood
namespace examples

test "decode a split UTF-8 character one byte at a time" {
    let decoder = eventsource.Decoder.new()
    let wire: [u8] = "data: café\r\n\r\n"
    let payloads: Vec<str> = []
    for i in 0..wire.len() {
        let at = 0u64
        while decoder.next(wire[i..i+1], mut at)? is .Some(item) {
            payloads.push(item.data.clone())
        }
    }
    decoder.finish()
    assert payloads == ["café"]
}
```

A lone CR, a lone LF, or a CRLF pair ends a line. Empty reads between CR and LF leave the pair intact. The decoder strips one leading byte order mark and replaces malformed UTF-8 sequences with U+FFFD.

A blank line ends a block. The decoder ignores comments beginning with `:` and unknown field names. Field names are case-sensitive. It removes at most one space after the first colon, then joins repeated `data` values with a newline. Blocks without `data` produce no event.

## Reconnect after a disconnect

Call `finish()` at the end of the response. It discards the partial block and preserves two pieces of state that take effect at different times.

- A blank line commits the most recent valid `id`, even in a block with no `data`. An empty ID clears it. The decoder ignores an ID containing NUL.
- A terminated `retry` line takes effect immediately. The value must contain only ASCII digits and fit in `u64`. Bound the delay and attempt count before scheduling another request.

## Resume from the last complete block after a disconnect

The server's retry hint of 2,500 milliseconds survives the disconnect. The incomplete block for ID `42` doesn't replace ID `41`.

```blood
namespace examples

test "resume from the last complete block after a disconnect" {
    let decoder = eventsource.Decoder.new()
    let first = "id: 41\ndata: saved\n\nretry: 2500\nid: 42\ndata: incom"
    let at = 0u64
    assert decoder.next(first, mut at)? is .Some(_)
    assert decoder.next(first, mut at)? is .None
    decoder.finish()
    assert decoder.retry_ms() == .Some(2500)
    assert decoder.last_event_id_header()? == .Some("41")

    // Start a fresh response after the application reconnects.
    decoder.reconnect()
    at = 0
    let second = "id: 42\nevent: stock\ndata: complete\n\n"
    let result = decoder.next(second, mut at)?
    assert result == .Some(eventsource.Event { event: "stock", data: "complete", id: "42" })
    assert decoder.next(second, mut at)? is .None
    decoder.finish()
}
```

Use the value from `last_event_id_header()?` as the `Last-Event-ID` request header. Omit it for `.None`. On `.InvalidHeader`, avoid trimming or rewriting the ID because that changes the resume position. See the [header policy](api.md#limits).

Stop on HTTP 204. For a fresh 200 response with media type `text/event-stream`, call `reconnect()` before the first read. The server controls replay. If processing an event twice could cause problems, track which updates your application has already applied.

## Bound input

`Decoder.new(max_line_bytes, max_data_bytes)` accepts two optional, inclusive byte limits.

| Limit            |   Default | What counts                                                | Failure        |
| ---------------- | --------: | ---------------------------------------------------------- | -------------- |
| `max_line_bytes` |    65,536 | Raw line, including any leading BOM and excluding CR or LF | `.LineTooLong` |
| `max_data_bytes` | 1,048,576 | Decoded event data, including inserted newlines            | `.DataTooLong` |

Either limit failure closes the decoder. Discard the rest of that response. Further reads fail with `.Closed` until you call `reconnect()`. An offset past the end of a chunk fails with `.InvalidOffset` and leaves the decoder open.

See the [WHATWG event stream parsing rules](https://html.spec.whatwg.org/multipage/server-sent-events.html#parsing-an-event-stream) for the wire format. The byte limits, `u64` retry range, and conservative header checks are package policies.

## Stop reading a rejected response

The two values use four bytes. The newline between them pushes the event over the four-byte budget. The decoder closes before the later event can be mistaken for a valid continuation.

```blood
namespace examples

test "stop reading a rejected response" {
    let decoder = eventsource.Decoder.new(64, 4)
    let wire = "id: 7\n\nid: 8\ndata: ab\ndata: cd\n\ndata: end\n\n"
    let at = 0u64
    // The newline between the two values is the fifth byte.
    assert (try decoder.next(wire, mut at)) is .Err(.DataTooLong)
    assert decoder.last_event_id() == "7"
    assert (try decoder.next(wire, mut at)) is .Err(.Closed)
}
```

The last committed ID remains available. If the same event exceeds the limit on every retry, stop and inspect the producer or adjust the budget before starting a new subscription.

## Resume after a process restart

After processing an event successfully, take a checkpoint **before reading ahead**. Store its ID and optional retry hint with the subscription. A later blank line can commit a new ID even without dispatching an event. Saving that later ID too early could skip unprocessed work.

Rebuild a `Checkpoint` from trusted storage and call `saved.last_event_id_header()` to prepare the next request. Omit the header on `.None`. If validation fails, follow the provider’s recovery policy. Never substitute the raw ID. Use `saved.delay_ms(3000, 30000)` for a three-second fallback and a thirty-second ceiling. Apply a local minimum if a zero hint could cause a tight loop.

Call `decoder.restore(saved)` before feeding the new body. For another connection in the same process, `reconnect()` keeps the current cursor. For a different subscription, `reset()` clears it. All three retain the configured byte limits.
