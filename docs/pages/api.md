# API reference

Use the `eventsource` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

The default decoder accepts 65,536 raw bytes per line and 1,048,576 decoded data bytes per event. A line or data overflow closes the current response. Call `reconnect()` only with a new response. The header helper accepts up to 4,096 printable ASCII bytes by default, without leading or trailing spaces.

## Functions and methods

### Decoder.finish

Discard any unterminated line and unfinished event. Safe to call twice.

```text
pub fn Decoder.finish(mut d: Decoder)
```

### Decoder.last_event_id

Last ID committed by a blank line, or "" before the first ID or after a reset.

```text
pub fn Decoder.last_event_id(d: Decoder) -> str
```

### Decoder.last_event_id_header

Return the Last-Event-ID value, or None when the header should be omitted. Use printable ASCII without outer spaces so trimming cannot alter the ID.

```text
pub fn Decoder.last_event_id_header(d: Decoder, max_bytes: u64 = 4096) -> Option<str> fails { Error }
```

### Decoder.new

Line bytes include a leading BOM and exclude terminators. Data bytes include the LF between successive data fields. Both limits are inclusive.

```text
pub fn Decoder.new(max_line_bytes: u64 = 65536, max_data_bytes: u64 = 1048576) -> Decoder
```

### Decoder.next

Read through the next event or the end of this chunk. Start at zero for each new chunk. Continue with the same offset until next returns None.

```text
pub fn Decoder.next(mut d: Decoder, chunk: [u8], mut at: u64) -> Option<Event> fails { Error }
```

### Decoder.reconnect

Start another response body for the same subscription. Never feed the remainder of a rejected response as the new body.

```text
pub fn Decoder.reconnect(mut d: Decoder)
```

### Decoder.retry_ms

Last valid retry hint in milliseconds. A terminated retry line takes effect immediately, even without an event or a following blank line.

```text
pub fn Decoder.retry_ms(d: Decoder) -> Option<u64>
```

## Types and errors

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
