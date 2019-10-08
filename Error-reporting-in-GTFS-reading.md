The goal of this document is to track all the error reporting when parsing a GTFS. Multiple situations are possible:
- the error is ignored
- the error is logged (might be an `INFO`, a `WARN` or a `ERROR`)
- the error is raised as a Rust `Err` in a `Result`
  - the error might be caught and a default behavior is triggered
  - the error is never caught and the code panic
- the code panics