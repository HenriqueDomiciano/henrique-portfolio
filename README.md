# Henrique Domiciano

Personal portfolio for Henrique Domiciano, a firmware engineer working with
embedded systems, Rust, C, Python, Linux, and real-time operating systems.

The site presents selected hardware and firmware projects alongside browser-based
tools for embedded development:

- ASCII-to-byte inspection with offset, hexadecimal, decimal, binary, and ASCII values
- Client-side SHA-1, SHA-256, and SHA-512 file hashing
- 64-bit bitwise operations for decimal, binary, and hexadecimal inputs

## Technology

- [Leptos 0.8](https://leptos.dev/) for server-side rendering and hydration
- [Axum 0.8](https://github.com/tokio-rs/axum) for the Rust web server
- [WebAssembly](https://webassembly.org/) for interactive browser tools
- SCSS for the responsive interface
- [Playwright](https://playwright.dev/) for end-to-end tests

## Local development

### Requirements

- Rust nightly
- `cargo-leptos`
- `wasm32-unknown-unknown` Rust target
- Node.js and npm for Playwright tests

Install the Rust tools:

```bash
rustup toolchain install nightly --allow-downgrade
rustup target add wasm32-unknown-unknown --toolchain nightly
cargo install cargo-leptos --locked
```

Then run the development server:

```bash
cargo leptos watch
```

The site is available at `http://127.0.0.1:3000`. Changes to Rust, SCSS, and public
assets are rebuilt automatically.

## Production build

Build an optimized server and WebAssembly bundle:

```bash
cargo leptos build --release
```

The output is written to:

- `target/server/release/henrique-portfolio` - server executable
- `target/site/` - generated HTML, CSS, JavaScript, and WebAssembly assets

## End-to-end tests

Install the test dependencies:

```bash
cd end2end
npm install
npx playwright install
cd ..
```

Start the application, then run:

```bash
cargo leptos end-to-end
```

To test a release build:

```bash
cargo leptos end-to-end --release
```

## Project structure

```text
src/
  app.rs                         Application routes and portfolio content
  app/components/mod.rs          Project card component
  app/components/applications.rs Browser-based utility components
  main.rs                        Axum server entry point
  lib.rs                         WebAssembly hydration entry point
style/main.scss                  Portfolio and tool styles
public/                          Static assets
end2end/                        Playwright end-to-end tests
```

## Featured projects

- [RP2040 USB UART](https://github.com/HenriqueDomiciano/rp2040-usb-uart-cdc)
- [ESP32 BLE UART Bridge](https://github.com/HenriqueDomiciano/Esp32-BLE-to-UART-bridge)
- [ESP32 BLE to MODBUS Relay Adapter](https://github.com/HenriqueDomiciano/ESP32-Modbus-Relay-BLE-server)
- [Rust MODBUS RTU Relay Board Controller CLI](https://github.com/HenriqueDomiciano/relay_board_rs_485)

## Author

- GitHub: [HenriqueDomiciano](https://github.com/HenriqueDomiciano)
- LinkedIn: [Henrique Domiciano Osinski](https://www.linkedin.com/in/henrique-domiciano-osinski-8b683a217/)

## License

This project is released under the [Unlicense](https://unlicense.org/).
