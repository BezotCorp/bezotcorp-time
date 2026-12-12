# bezotcorp-time

**English** · [Français](i18n/fr/README.md)

Clock abstractions, test clocks, durations, retry backoff, and asynchronous timeout utilities.

## Installation

```toml
[dependencies]
bezotcorp-time = "0.1.0"
```

## Example

```rust
use bezotcorp_time::TimeSpan;

let duration = TimeSpan::from_millis(2500);

assert_eq!(duration.as_secs(), 2);
assert_eq!(duration.as_duration().as_millis(), 2500);
```

## Features

- Abstract time access through the `Clock` trait.
- Use `SystemClock` for system time.
- Use `FakeClock` for controlled tests.
- Represent durations with `TimeSpan`.
- Represent monotonic instants with `MonoInstant`.
- Manage retry delays with `Backoff`.
- Apply asynchronous timeouts with `with_timeout`.
- Retrieve timestamps and predefined duration constants.

## Documentation

- [Documentation](documentation/TOC.md)

## License

[Apache-2.0](LICENSE)
