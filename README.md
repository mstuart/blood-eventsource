# blood-eventsource

Decode server-sent events (SSE) one at a time from a stream of bytes. Stop after any event and pick up at the same byte offset. If the connection drops in the middle of an event, you can resume from the last complete block.

The `eventsource` package uses the Blood standard library and requests no capabilities. Your application opens the HTTP connection, checks the response, and schedules retries.

[Get started](docs/pages/start.md) · [Streaming guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

## Verify the package

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. Run these commands from the library root.

```sh
blood check --frozen --offline
blood lint
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the examples in a separate application. All input comes from local test data.

## Install in an application

Use a Git checkout of this package. If you downloaded a source archive, run these commands in the extracted directory to create the checkout.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-eventsource 0.1.0"
```

From your application root, set `lib` to the absolute checkout path. Use a path without spaces in the file URL.

```sh
lib=/absolute/path/to/blood-eventsource
blood pkg add "file://$lib" --name=eventsource --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For a shared project, use a Git URL that every contributor and CI runner can fetch. Pin a commit available on that remote and commit both `package.blood` and `package.lock`.

## Read a stream

Pass the response body to `Decoder.next(chunk, mut at)?` after HTTP transfer and content decoding. Keep one decoder for the subscription. Each chunk starts at offset zero. Continue with the updated offset until `.None` means you've consumed the chunk.

Save this [test](examples/chunks_tests.blood) as `chunks_tests.blood` in the source directory of a package named `examples`. Change the namespace if your package has a different name.

```blood
namespace examples

test "read two updates across a chunk boundary" {
    let decoder = eventsource.Decoder.new()
    let payloads: Vec<str> = []
    let chunks: Vec<str> = [
        "id: 41\nevent: stock\ndata: red\r",
        "\ndata: blue\r\n\r\nid: 42\ndata: green\n\n",
    ]
    for chunk in chunks {
        let at = 0u64
        while decoder.next(chunk, mut at)? is .Some(item) {
            payloads.push(item.data.clone())
        }
    }
    decoder.finish()
    assert payloads == ["red\nblue", "green"]
    assert decoder.last_event_id_header()? == .Some("42")
}
```

Run `blood test --engine native --frozen`. The first chunk ends between CR and LF. The decoder treats them as one line ending and joins the two `data` fields with a newline. Each returned `Event` owns its `event`, `data`, and `id` strings. The event name defaults to `message`.

The decoder accepts [byte slices](examples/bytes_tests.blood), including splits inside a UTF-8 character. It removes one leading byte order mark, replaces malformed UTF-8 with U+FFFD, and ignores comments and unknown fields. A blank line dispatches an event only if the block contains a `data` field. A single empty `data` field produces an empty string.

## Reconnect after a disconnect

Call `finish()` at EOF. It discards any incomplete block. In the [reconnect example](examples/resume_tests.blood), ID `42` arrives before the disconnect, but the block lacks a blank line. The next request uses `41`.

- `last_event_id()` returns the ID committed at a blank line, even for an ID-only block. An empty ID clears it. The decoder ignores IDs containing NUL.
- `last_event_id_header()?` returns the value to send as `Last-Event-ID`. Omit the header for `.None`. The helper rejects nonprintable bytes, non-ASCII text, outer spaces, and values over 4,096 bytes by default with `.InvalidHeader`. The original ID stays available.
- `retry_ms()` returns the last valid delay as `Option<u64>`. A complete `retry` line takes effect immediately. Empty values, non-ASCII digits, signs, and overflow leave the previous hint intact. Bound the delay and number of attempts in your application.

Check for HTTP 200 and a media type of `text/event-stream` before reading a response. Stop reconnecting on HTTP 204. Call `reconnect()` before feeding a new body for the same subscription. It keeps the committed ID and retry hint. Use a new decoder when switching subscriptions.

## Bound input

`Decoder.new(max_line_bytes, max_data_bytes)` accepts two optional, inclusive byte limits.

| Limit | Default | What counts | Failure |
| --- | ---: | --- | --- |
| `max_line_bytes` | 65,536 | Raw line, including any leading BOM and excluding CR or LF | `.LineTooLong` |
| `max_data_bytes` | 1,048,576 | Decoded event data, including inserted newlines | `.DataTooLong` |

Either [limit failure](examples/limits_tests.blood) closes the decoder. Discard the rest of that response. Further reads fail with `.Closed` until you call `reconnect()`. An offset past the end of a chunk fails with `.InvalidOffset` and leaves the decoder open.

See the [WHATWG event stream parsing rules](https://html.spec.whatwg.org/multipage/server-sent-events.html#parsing-an-event-stream) for the wire format. The byte limits, `u64` retry range, and conservative header checks are package policies.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP. From the repository root, run these commands and open [the local site](http://127.0.0.1:4180).

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

## License

[MIT](LICENSE) © 2026 mstuart.
