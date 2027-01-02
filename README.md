# hirsel.ai/trace

Structured JSON lines, spans and W3C Trace Context for Hirsel. The only
dependency is toolchain std with `authority: []`. Supply the IDs, timestamps
and output buffer. Your application decides how to write or transmit the bytes.

```sh
hirsel add hirsel.ai/trace@1 --as trace
```

## Continue a trace

```hirsel
let parent = result.unwrap(trace.parse_traceparent(
    "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
))
let mut span = result.unwrap(trace.child(parent, 42, 100, "fetch", []))
let ctx = trace.context(span)
let next_header = trace.format_traceparent(ctx, Level2)
result.unwrap(trace.event(mut span, trace.Event(unix_ns: 105, name: "connected", fields: [])))
let mut out: Bytes = list.new()
trace.encode_line(mut out, 106, Info, Some(ctx), "ready", [])
result.unwrap(trace.export_span(mut out, take span, 110, Succeeded))
```

For untrusted input handle the parse error and start a fresh trace. Ignore
`tracestate` unless `traceparent` is valid. For a new root, construct a
`telemetry.context(trace_hi, trace_lo, span_id, flags)` and pass it to
`trace.root`. A child inherits trace ID and flags and needs a fresh nonzero
span ID distinct from its parent. Events must be in nondecreasing order
between start and end. Export consumes the span, checking its end before
appending a JSON line with attributes, IDs, flags, UTC times, status and
ordered events. The output is application JSON, not an OTLP envelope.

## HTTP fields

* `parse_traceparent` accepts surrounding HTTP spaces and tabs. It checks
  lowercase hex, field widths, separators and both IDs. Version 00 has
  exactly 55 bytes. Versions 01 through fe use the known prefix and may
  carry a dash followed by opaque visible ASCII. Version ff is forbidden.
  Parsing retains all flags. `format_traceparent` emits version 00 with
  the sampled bit for Level1 and sampled and random bits for Level2.
* `parse_tracestate(header, Level1)` checks simple and tenant@system keys.
  Level2 allows a leading digit and additional @ characters. Combine field
  lines with commas in arrival order before parsing. This package limits
  the combined input to 512 bytes and 32 members, counting empty members.
  Keys are unique and keys and values each have a 256-byte limit. Values
  are printable ASCII excluding comma and equals. Leading spaces in
  values are data. `members` exposes ordered entries. `format_tracestate`
  removes empty members and optional whitespace. Omit an empty result.
  Discard an invalid state independently of a valid parent.

## Logs

`encode_line` appends one line at a supplied Unix nanosecond timestamp.
For a severity threshold use `logger(unix_ns, mono_ns, Info)`, then
`log(mut out, logger, later_mono_ns, level, context, message, fields)`.
It returns false for filtered lines without touching the buffer or doing
time arithmetic. Check `enabled` before building expensive fields.
Monotonic readings before the anchor and timestamp overflow return false
without touching the buffer. Clear the caller-owned buffer between writes to reuse storage.
The caller handles partial writes and errors.

## Export through a bounded queue

`queue(limit)` holds at most `limit` bytes of encoded lines between the code
that records and a slow writer. `offer(mut q, line)` copies one line, or
returns false and counts it in `dropped(q)` when it does not fit; lines
already queued stay. Write from `pending(q)` and then call
`advance(mut q, n)` with the bytes written, which may end inside a line. A
writer cancelled before `advance` leaves its bytes queued for the next one,
so a line may be sent again but is not lost. The buffer stays within twice
`limit`.

Times are UTC with nine fractional digits. Fields sort by key, last value
wins. Strings use JSON escaping, integers keep full precision, nonfinite
doubles become quoted names, and blobs use padded base64. Only supply
values safe to disclose. Use `secret.render` for a redacted placeholder.

Run `hirsel test . --frozen --rerun` for the JSON contracts and W3C vectors.
