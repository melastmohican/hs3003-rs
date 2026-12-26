# hs3003

Platform-agnostic Rust driver for the Renesas HS3003 temperature and humidity sensor.

[![crates.io](https://img.shields.io/crates/v/hs3003.svg)](https://crates.io/crates/hs3003)
[![Docs](https://docs.rs/hs3003/badge.svg)](https://docs.rs/hs3003)
[![CI](https://github.com/melastmohican/hs3003-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/melastmohican/hs3003-rs/actions/workflows/ci.yml)

## Features

- `no_std` compatible
- Platform-agnostic using `embedded-hal` traits
- Simple, ergonomic API
- Supports temperature range: -40°C to +125°C
- Supports humidity range: 0% to 100% RH
- I2C interface
- Blocking (`embedded-hal`) or async (`embedded-hal-async`) API from the same source, chosen by the `blocking` feature

### Example

```rust
# #[cfg(feature = "blocking")]
# fn main() -> Result<(), hs3003::Error<embedded_hal::i2c::ErrorKind>> {
# use embedded_hal_mock::eh1::i2c::{Mock as I2cMock, Transaction as I2cTransaction};
# use embedded_hal_mock::eh1::delay::NoopDelay;
use hs3003::Hs3003;

# let expectations = [
#     I2cTransaction::write(0x44, vec![0x00]),
#     I2cTransaction::read(0x44, vec![0x1F, 0xFF, 0x66, 0x64]),
# ];
# let i2c = I2cMock::new(&expectations);
# let mut delay = NoopDelay::new();
// Create sensor instance with I2C interface
let mut sensor = Hs3003::new(i2c);

// Read temperature and humidity
let measurement = sensor.read(&mut delay)?;

# #[cfg(feature = "std")]
println!("Temperature: {:.2}°C", measurement.temperature);
# #[cfg(feature = "std")]
println!("Humidity: {:.2}%", measurement.humidity);
# let mut i2c = sensor.destroy();
# i2c.done();
# Ok(())
# }
# #[cfg(not(feature = "blocking"))]
# fn main() {}
```

### Async Example (Embassy)

The `blocking` feature is on by default. Turn it off to get the async API: the same type and method
names, with `read` an `async fn` that takes an `embedded-hal-async` I2C bus and delay.

```toml
hs3003 = { version = "0.3.0", default-features = false }
```

```rust,ignore
use hs3003::Hs3003;

// Create sensor instance with an async I2C interface
let mut sensor = Hs3003::new(i2c);

// Read temperature and humidity asynchronously
let measurement = sensor.read(&mut delay).await?;
```

The two modes are mutually exclusive. If any crate in your build enables `blocking`, every user of
`hs3003` gets the blocking API, so a library that depends on `hs3003` should keep
`default-features = false` and leave the choice to the final application. docs.rs shows the
blocking API.

### Platform-Specific Examples

#### Raspberry Pi Pico (RP2350/RP2040)

A complete Raspberry Pi Pico 2 (RP2350) example is available at `examples/rp235x/`.

- Build the example for the RP2350 (Cortex-M33) target:

```bash
cd examples/rp235x
cargo build --target thumbv8m.main-none-eabihf
```

- Run or flash the example using the runner configured in `examples/rp235x/.cargo/config.toml` (for example `probe-rs`):

```bash
cd examples/rp235x
cargo run --target thumbv8m.main-none-eabihf
```

See `examples/rp235x/.cargo/config.toml` and `examples/rp235x/build.rs` for per-example target configuration and linker scripts.

An **Embassy-based async example** for RP2350 is available at `examples/rp235x_async/`.

#### ESP32-C3

A complete ESP32-C3 example application is provided in the repository at `examples/esp32c3/`.

- Build the example for the ESP32-C3 (RISC‑V) target:

```bash
cd examples/esp32c3
cargo build --target riscv32imc-unknown-none-elf
```

- Run or flash the example to hardware using the runner configured in `examples/esp32c3/.cargo/config.toml` (for example, `probe-rs`, `espflash` or `cargo run` if your runner is set up):

```bash
# from repository root or from the example directory
cd examples/esp32c3
cargo run --target riscv32imc-unknown-none-elf
```

See `examples/esp32c3/.cargo/config.toml` and `examples/esp32c3/rust-toolchain.toml` for per-example target and runner configuration.

## Sensor Information

The HS3003 is a digital temperature and humidity sensor with:

- High accuracy: ±2% RH, ±0.2°C
- Low power consumption
- I2C interface (fixed address 0x44)
- 14-bit resolution for both temperature and humidity
- Fast response time

## License

Licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the
work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any
additional terms or conditions.
