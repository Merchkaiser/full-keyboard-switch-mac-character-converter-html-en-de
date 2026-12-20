# Mac Character Conversion: Full Unicode Text Styles for macOS

A complete macOS character-conversion toolkit for small caps, superscript, subscript, mathematical alphabets, Script, Fraktur, doublestruck, sans-serif, monospace and fullwidth text.

## What it provides

- A floating mapping menu
- Conflict-safe character mapping selection
- Global toggle and quit shortcuts
- Runtime configuration without recompiling the Swift application
- 100% local character conversion
- Exact source mapping definitions
- Optional Keyboard Maestro macro

## Files

- `Full Keyboard Switch - KM PWL Part - Many Options - via Source File - Active TIL Cancelled or Timeout or Mac-Off - 11_12_26_01_03_86105.txt` — complete macOS zsh and Swift implementation
- `SOURCE FOR SCRIPTS - BSPW KEYBOARD-SWITCHING - TO OTHER CHAR-TYPES - 11_12_26_01_03_86104.txt` — complete character mapping source
- `(Optional) KBOARD-SWITCH.kmmacros.txt` — optional Keyboard Maestro macro export
- `full-keyboard-switch-mac-character-converter-html-en-de-HTML-20261220T184503Z.html` — standalone offline HTML product page
- `CHANGELOG.md` — version history
- `CONTRIBUTING.md` — contribution guidance
- `LICENSE` — GNU General Public License v3.0

## Requirements

- macOS
- Swift compiler (`swiftc`)
- macOS Accessibility permission
- Keyboard Maestro for the optional macro workflow

## Run

Open Terminal and run:

```zsh
zsh "/path/to/Full Keyboard Switch - KM PWL Part - Many Options - via Source File - Active TIL Cancelled or Timeout or Mac-Off - 11_12_26_01_03_86105.txt"
```

Grant Accessibility permission when macOS requests it. The utility opens a floating menu and stays active until cancelled, timed out or quit.

## Configure

The script accepts runtime variables for mapping sources, line filters, shortcuts, button appearance and menu appearance. `MappingSources` accepts direct text, the clipboard, Keyboard Maestro variables or file and folder paths.

## Mapping format

Mappings use this structure:

```text
⎣ORIGINAL:::::REPLACEMENT⎤
```

Every source character must map to exactly one replacement character. The conflict engine prevents overlapping mappings from activating simultaneously.

## Output

The script compiles a local character-conversion application, opens a floating menu and intercepts key-down events only when enabled mappings exist.

## License

GNU General Public License v3.0.
