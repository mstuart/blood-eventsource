# Streaming guide

Read incomplete chunks, keep the last event ID, and reconnect after a dropped response.

Run `bash scripts/check-examples.sh` in the library root to try each example in a separate consumer package. Start with the [installation instructions](start.md).

## Reconnect after a disconnect

Call `finish()` at EOF. It discards any incomplete block. In the reconnect example, ID `42` arrives before the disconnect, but the block lacks a blank line. The next request uses `41`.

- `last_event_id()` returns the ID committed at a blank line, even for an ID-only block. An empty ID clears it. The decoder ignores IDs containing NUL.
- `last_event_id_header()?` returns the value to send as `Last-Event-ID`. Omit the header for `.None`. The helper rejects nonprintable bytes, non-ASCII text, outer spaces, and values over 4,096 bytes by default with `.InvalidHeader`. The original ID stays available.
- `retry_ms()` returns the last valid delay as `Option<u64>`. A complete `retry` line takes effect immediately. Empty values, non-ASCII digits, signs, and overflow leave the previous hint intact. Bound the delay and number of attempts in your application.

Check for HTTP 200 and a media type of `text/event-stream` before reading a response. Stop reconnecting on HTTP 204. Call `reconnect()` before feeding a new body for the same subscription. It keeps the committed ID and retry hint. Use a new decoder when switching subscriptions.

## Bound input

`Decoder.new(max_line_bytes, max_data_bytes)` accepts two optional, inclusive byte limits.

| Limit            |   Default | What counts                                                | Failure        |
| ---------------- | --------: | ---------------------------------------------------------- | -------------- |
| `max_line_bytes` |    65,536 | Raw line, including any leading BOM and excluding CR or LF | `.LineTooLong` |
| `max_data_bytes` | 1,048,576 | Decoded event data, including inserted newlines            | `.DataTooLong` |

Either limit failure closes the decoder. Discard the rest of that response. Further reads fail with `.Closed` until you call `reconnect()`. An offset past the end of a chunk fails with `.InvalidOffset` and leaves the decoder open.

See the [WHATWG event stream parsing rules](https://html.spec.whatwg.org/multipage/server-sent-events.html#parsing-an-event-stream) for the wire format. The byte limits, `u64` retry range, and conservative header checks are package policies.

## Decode a split UTF-8 character one byte at a time

A chunk can end halfway through a Unicode character. Pass bytes in order and let the decoder carry unfinished input.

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

## Resume from the last complete block after a disconnect

Use the last committed ID when the connection closes mid-event. Check the server response before you feed a new body.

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

## Stop reading a rejected response

Reject a response that exceeds a configured bound. Don't reuse its remaining bytes.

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

See the [API reference](api.md) for the complete list of declarations.
