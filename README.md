# blood-eventsource

[![Blood checks](https://github.com/mstuart/blood-eventsource/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-eventsource/actions/workflows/check.yml)

Read server-sent events (SSE) one at a time in Blood. A single network read might contain two complete events or only half a character. Keep the decoder between reads and choose when to process the next event.

[Install](#install-in-an-application) · [Get started](docs/pages/start.md) · [Streaming guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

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

The first call stops at the blank line after `red`. Passing the same chunk and the updated offset returns `blue`. A fresh chunk starts at offset zero.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. The package uses only the standard library and requests no capabilities.

From your package root, add `eventsource` at this commit.

```sh
blood pkg add https://github.com/mstuart/blood-eventsource.git --name=eventsource --rev=d5a429f47f7dfa51b2631a77bb51b5cd09b52e5e
```

Save the [test above](examples/pause_tests.blood) in your source directory as `pause_tests.blood`. Replace `examples` with your package name. Run the following commands from the package root.

```sh
blood check --frozen
blood test --engine native --frozen
```

Commit `package.blood` and `package.lock` together.

## Read a stream

Your HTTP client opens the connection and decodes HTTP framing and compression. Check for status 200 and media type `text/event-stream` before passing response bytes to `next`.

- For [multiple chunks](examples/chunks_tests.blood), keep calling `next(chunk, mut at)?` until it returns `.None`. That ends the chunk. Keep the decoder for the next read.
- For [split UTF-8 characters](examples/bytes_tests.blood), pass the original bytes. Converting each chunk to text separately can corrupt a valid character.
- At the end of the HTTP body, call `finish()`. It discards an incomplete event. A single empty `data` field followed by a blank line still emits an event with empty data.

## Reconnect after a disconnect

When a connection drops after `id: 42` but before the next blank line, the [resume example](examples/resume_tests.blood) keeps the previous ID, `41`. Use `last_event_id_header()?` for the `Last-Event-ID` value. Omit the header for `.None`. An ID-only block can also change the ID.

Your application decides when to retry. Bound the server's `retry_ms()` hint and stop on HTTP 204. Call `reconnect()` for a new body on the same subscription. Use a new decoder for a different subscription.

## Bound input

`Decoder.new()` accepts up to 65,536 raw bytes per line and 1,048,576 decoded data bytes per event, including the newlines between data fields. You can [set both limits](examples/limits_tests.blood). Either overflow closes the decoder. Discard the remaining response bytes before reconnecting.

See the [API reference](docs/pages/api.md#limits) for counting rules and header restrictions, and the [WHATWG event stream format](https://html.spec.whatwg.org/multipage/server-sent-events.html#parsing-an-event-stream) for the wire format.

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify the package

To check local changes, run these commands from the library root.

```sh
blood check --frozen --offline
blood lint
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script tests a snapshot of the working source with a fresh package cache.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP. Run these commands from the repository root.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

Open `localhost:4180` in your browser. To use an installed Chromium, set `CHROMIUM_PATH` to its executable and skip the browser installation.

## License

[MIT](LICENSE) © 2026 mstuart.
