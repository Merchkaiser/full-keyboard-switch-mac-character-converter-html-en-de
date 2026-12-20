# Change the way your Mac types characters

This tool changes selected keys into different Unicode characters while you type. For example, it can turn ordinary letters into small caps, mathematical bold letters, script letters, or fullwidth characters.

It runs locally on macOS. A small floating menu lets you turn character mappings on or off. You do not need to change your Mac's keyboard layout.

## Start here

### What you need

- A Mac running macOS
- The built-in Swift compiler (`swiftc`). If it is missing, install Apple's Xcode Command Line Tools.
- Accessibility permission for the app that runs the script (Terminal or Keyboard Maestro)
- Keyboard Maestro only if you want to use the optional macro file

### Try it from Terminal

1. Download these two files and keep them together:
   - `Full Keyboard Switch - KM PWL Part - Many Options - via Source File - Active TIL Cancelled or Timeout or Mac-Off - 11_12_26_01_03_86105.txt`
   - `SOURCE FOR SCRIPTS - BSPW KEYBOARD-SWITCHING - TO OTHER CHAR-TYPES - 11_12_26_01_03_86104.txt`
2. Open the mapping file and copy its mapping text. The script's default input is your clipboard.
3. Open Terminal. Type `zsh `, then drag the script file from Finder into Terminal. Press Return.
4. If macOS asks, allow Accessibility access for Terminal. If it does not ask and the menu does not appear, open **System Settings → Privacy & Security → Accessibility** and enable Terminal, then run the script again.
5. Click the small Ⓚ button near the right edge of your screen. Turn on a mapping in the menu, then type in any app.

The script opens its menu on start by default. Mappings start turned off by default, so choose one before testing.

### What you should see

With the small-caps mapping enabled, typing `ABC` produces characters similar to `ᴀʙᴄ`. The exact result depends on the mapping you selected and the characters it supports. Characters without a mapping stay unchanged.

## The files in this repository

| File | What it is |
| --- | --- |
| `Full Keyboard Switch - KM PWL Part - Many Options - via Source File - Active TIL Cancelled or Timeout or Mac-Off - 11_12_26_01_03_86105.txt` | The main program. It is a zsh script that builds and launches a small Swift app. |
| `SOURCE FOR SCRIPTS - BSPW KEYBOARD-SWITCHING - TO OTHER CHAR-TYPES - 11_12_26_01_03_86104.txt` | The character map: each line pairs characters to replace with their replacements. |
| `(Optional) KBOARD-SWITCH.kmmacros.txt` | An optional Keyboard Maestro macro export. It contains a path from the original setup; change that path to your own file locations before using it. |
| `full-keyboard-switch-mac-character-converter-html-en-de-HTML-20261220T184503Z.html` | A self-contained web page with the product explanation and the full source files embedded. Open it locally in a browser; it does not need this repository or an internet connection. |
| `LICENSE` | GNU General Public License version 3. |

## Stop the tool

Use **Quit** in the floating menu, or press the default quit shortcut, **Shift + Control + Option + Command + 2**. The session also ends after the default one-hour timeout. The default menu shortcut is **Shift + Control + Option + Command + 1**.

## Change which mappings are available

The script reads mapping text from the clipboard by default. To use a mapping file instead, edit the `MappingSources...` setting near the top of the script and replace `CBoard` with `path=/full/path/to/your/mapping-file.txt`. Keep the path on one line and use the real path on your Mac. For paths containing spaces, the `path=` value is still a single setting value.

Each mapping line uses this format:

```text
⎣characters to replace:::::replacement characters⎤
```

The two sides must contain the same number of characters. For example, `⎣012:::::₀₁₂⎤` changes `0`, `1`, and `2` to `₀`, `₁`, and `₂`.

## Troubleshooting

- **The menu does not appear:** Confirm that you are on macOS and granted Accessibility access to Terminal or Keyboard Maestro. Run the script again.
- **The menu says no mappings were found:** Copy valid mapping lines to the clipboard before starting, or point `MappingSources...` to a mapping file. Check that each line has the `⎣...:::::...⎤` markers and equal character counts on both sides.
- **A mapping is unavailable:** Another enabled mapping uses one or more of the same original characters. Turn off the other mapping first.
- **The optional macro opens the wrong file:** Update the file paths inside the macro export to match where you saved the script and mapping file.

## What the script does on your Mac

The script compiles a Swift application into `~/Library/Application Support/Character Conversion/`. macOS Accessibility permission lets that app read keyboard events and replace mapped characters. The supplied script says it sends no data externally. Stop it with **Quit** when you no longer want character conversion active.

## License

GNU General Public License version 3. See `LICENSE`.
