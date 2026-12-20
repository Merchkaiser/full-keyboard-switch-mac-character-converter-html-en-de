# Mac Character Conversion Unicode Toolkit

Convert letters and numbers into a broad set of Unicode character styles from a floating macOS menu.

## Features

- Small caps, superscript and subscript
- Mathematical regular, italic and bold-italic alphabets
- Script, Fraktur and doublestruck alphabets
- Sans-serif, monospace and fullwidth variants
- Conflict-safe mapping selection
- Global shortcut support
- Fully local operation

## Included

- `MAIN-PRODUCT-HTML-20261220T152851Z.html` - direct Shopify HTML-box product page
- `SOURCE-MAPPING.txt` - complete mapping reference
- `META` - publication metadata

## Requirements

macOS, AppKit, ApplicationServices, swiftc, codesign, shasum and pbpaste, plus macOS Accessibility permission for a global event tap.

## Installation

Run the macOS conversion script through Keyboard Maestro or zsh. Configure `MappingSources` with the included `SOURCE-MAPPING.txt`, then grant Accessibility permission when prompted.
