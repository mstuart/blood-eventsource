# Get started

Decode server-sent events in Blood with bounded buffers, resumable event IDs and incremental UTF-8 handling.

<!-- download -->

## Verify your checkout

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a supported C compiler. Extract the source archive and run these commands in the library directory.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script uses a temporary application and a fresh package cache. Allow Git access to fetch any dependencies. The examples use local fixtures.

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

Save this test as `chunks_tests.blood` in the source directory of a package named `examples`. Change the namespace if your package has a different name.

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

The decoder accepts byte slices, including splits inside a UTF-8 character. It removes one leading byte order mark, replaces malformed UTF-8 with U+FFFD, and ignores comments and unknown fields. A blank line dispatches an event only if the block contains a `data` field. A single empty `data` field produces an empty string.

Read the [guide](guide.md) for more examples and the [API reference](api.md) for signatures.
