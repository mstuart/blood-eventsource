# API reference

Use the `eventsource` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

Both byte limits are inclusive. The line limit defaults to 65,536 raw bytes and includes the leading byte order mark but excludes line endings. The data limit defaults to 1,048,576 UTF-8 bytes after replacement and includes the LF between successive fields. A line or data overflow closes the decoder. Your client must close the HTTP response. Call `reconnect()` only with a new response. The header helper accepts up to 4,096 printable ASCII bytes by default, without leading or trailing spaces.

## Functions and methods

### Checkpoint.delay_ms

Use the server retry hint if present, including zero, or the caller’s fallback. Cap either at the maximum. Both arguments use milliseconds.

```text
pub fn Checkpoint.delay_ms(saved: Checkpoint, fallback: u64, maximum: u64) -> u64
```

### Checkpoint.last_event_id_header

Apply the same header policy as the decoder directly to a saved cursor. Empty IDs omit the header.

```text
pub fn Checkpoint.last_event_id_header(saved: Checkpoint, max_bytes: u64 = 4096) -> Option<str> fails { Error }
```

### Decoder.checkpoint

Copy the committed ID and most recent valid retry hint. Pending fields and unfinished events stay with the current decoder.

```text
pub fn Decoder.checkpoint(d: Decoder) -> Checkpoint
```

### Decoder.is_closed

Return true after EOF via `finish()` or a byte limit failure. Reconnect, restore and reset reopen the decoder.

```text
pub fn Decoder.is_closed(d: Decoder) -> bool
```

### Decoder.reset

Start a different subscription. Clear all buffered input, the ID and the retry hint while retaining both byte limits.

```text
pub fn Decoder.reset(mut d: Decoder)
```

### Decoder.restore

Start a fresh response with the saved ID and retry hint. A NUL, CR or LF in the ID fails with `.InvalidHeader` before changing any state. Other Unicode IDs are valid protocol values. Validate them separately before sending HTTP headers.

```text
pub fn Decoder.restore(mut d: Decoder, saved: Checkpoint) fails { Error }
```

### Decoder.finish

Close the decoder and discard an unfinished line or event without dispatching it. This preserves the committed ID and retry hint. Repeated calls are safe.

```text
pub fn Decoder.finish(mut d: Decoder)
```

### Decoder.last_event_id

Return the committed ID. The result is `""` before the first ID and after an empty `id` field commits. A block without an ID retains the previous value.

```text
pub fn Decoder.last_event_id(d: Decoder) -> str
```

### Decoder.last_event_id_header

Return `.None` for an empty ID or `.Some(value)` for a safe `Last-Event-ID` header value. A value outside the header policy fails with `.InvalidHeader`. The decoder stays usable, and `last_event_id()` still returns the original ID.

```text
pub fn Decoder.last_event_id_header(d: Decoder, max_bytes: u64 = 4096) -> Option<str> fails { Error }
```

### Decoder.new

Create a decoder with the [byte limits](#limits) you supply. A zero line limit permits only empty lines. A zero data limit allows a single empty data field per event.

```text
pub fn Decoder.new(max_line_bytes: u64 = 65536, max_data_bytes: u64 = 1048576) -> Decoder
```

### Decoder.next

Advance `at` through one event or to the end of the chunk. Start at zero for each new chunk. After `.Some(event)`, reuse the updated offset with the same chunk. After `.None`, get another chunk. A chunk can end inside a line, a UTF-8 character, or a CRLF pair.

An offset past the chunk fails with `.InvalidOffset` without changing the decoder. Reads after `finish()` or a limit failure return `.Closed`.

```text
pub fn Decoder.next(mut d: Decoder, chunk: [u8], mut at: u64) -> Option<Event> fails { Error }
```

### Decoder.reconnect

Start another response body for the same subscription. Never feed the remainder of a rejected response as the new body.

```text
pub fn Decoder.reconnect(mut d: Decoder)
```

### Decoder.retry_ms

Return `.None` before a valid hint or `.Some(ms)` after a terminated `retry` line. Zero is valid. Malformed or overflowing hints preserve the previous value.

```text
pub fn Decoder.retry_ms(d: Decoder) -> Option<u64>
```

## Types and errors

### Checkpoint

```text
pub struct Checkpoint {
    pub id: str = ""
    pub retry_ms: Option<u64> = .None
}
```

### Decoder

Decoder state for one logical subscription. Only committed IDs and retry hints survive a change of connection.

```text
pub struct Decoder  // opaque
```

### Error

```text
pub enum Error {
    /// A raw line exceeded max_line_bytes. The decoder closed.
    LineTooLong
    /// Joined, UTF-8 decoded data exceeded max_data_bytes. The decoder closed.
    DataTooLong
    /// The supplied offset was past the end of the chunk.
    InvalidOffset
    /// The stream ended or a limit was exceeded.
    Closed
    /// The ID cannot be sent unchanged under the header policy.
    InvalidHeader
}
```

### Event

An owned event. The event name defaults to "message". The ID persists across events, including events that have no id field of their own.

```text
pub struct Event {
    pub event: str
    pub data: str
    pub id: str
}
```
