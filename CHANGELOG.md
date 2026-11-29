# Change Log

## [Unreleased]

## [1.0.0] - 2026-11-05

### Added

- Convert file to hexadecimal byte array
- Convert file to hexadecimal byte array w/gzip file
- Build C++ Header from hexliteral.json

## [1.1.0] - 2026-11-06

### Added

- Introduced the `hexliteral.showInContextMenu` configuration to toggle the visibility of Hexliteral commands in the Explorer context menu.
- Context menu commands are now opt-in (default: `false`) to keep the Explorer environment clean by default.

## [1.2.0] - 2026-11-29

### Changed

- Modified the conditional compilation generation for the `macro` property. It now expands directly as an expression (`#if macro`) instead of a defined check (`#if defined(macro)`). This allows for complex logical expressions (e.g., `"macro": "defined(ESP32) || defined(ESP8266)"`) in `hexliteral.json`.
