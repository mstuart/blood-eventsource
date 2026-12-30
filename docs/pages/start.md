# Get started

Decode two events from two reads. The first read ends halfway through a CRLF line ending, and the second contains the rest of both events.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. Git fetches the pinned source from GitHub. The library has no package dependencies.

For a new project, run `git init` in an empty directory and save this file as `package.blood`. Skip this step if you have a package.

```text
Package {
    name: "examples"
    toolchain: "0.0.27"
    caps: []
}
```

From your package root, add `eventsource` at this commit.

```sh
blood pkg add https://github.com/mstuart/blood-eventsource.git --name=eventsource --rev=d5a429f47f7dfa51b2631a77bb51b5cd09b52e5e
```

Commit `package.blood` and `package.lock` together so other builds use the same revision.

## Read a stream

Save `chunks_tests.blood` next to the manifest. If your package sets `src`, use that directory. Change `namespace examples` to your package's namespace.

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

Run these commands from the package root.

```sh
blood check --frozen
blood test --engine native --frozen
```

The first two `data` fields become one payload separated by a newline. The second event has the default name `message`. Its ID, `42`, is available for the next request.

A return value of `.None` means the decoder needs more bytes. Call `finish()` only after the response ends. The [streaming guide](guide.md) covers pauses, disconnects, and oversized events. See the [API reference](api.md) for defaults and errors.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-eventsource/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Verify your checkout

To check the library itself, extract the source archive and run these commands from its root.

<!-- download -->

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the examples against your working copy in a separate project. The fixtures use no live event server.
