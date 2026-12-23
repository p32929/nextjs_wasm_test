# Changelog

What changed in nextjs_wasm_test, newest first. It has no releases or tags, and the versions in `package.json` (1.0.0) and `Cargo.toml` (0.1.0) have not changed since the start, so changes are grouped by month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps.

## 2026-09

### Added

- Docs: a Sponsor button (Buy Me a Coffee) and a clearer README.

## 2023-05

### Added

- First version: a Next.js and TypeScript app that calls a Rust function compiled to WebAssembly. The Rust side adds two numbers; a React component loads `adder.wasm` and calls it from the page.
- The Next.js webpack settings that make WebAssembly load, and TypeScript types for the module.
- Material-UI and usm-redux around the demo.
