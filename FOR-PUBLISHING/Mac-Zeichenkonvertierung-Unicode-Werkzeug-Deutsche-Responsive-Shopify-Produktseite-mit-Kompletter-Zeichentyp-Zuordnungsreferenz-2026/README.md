# Mac-Zeichenkonvertierung und Unicode-Werkzeug

Wandele Buchstaben und Zahlen über ein schwebendes macOS-Menü in zahlreiche Unicode-Zeichenstile um.

## Funktionen

- Kapitälchen, hochgestellte und tiefgestellte Zeichen
- Mathematische normale, kursive und fett-kursive Alphabete
- Script-, Fraktur- und Doublestruck-Alphabete
- Sans-serif-, Monospace- und Fullwidth-Varianten
- Konfliktsichere Zuordnungsauswahl
- Unterstützung globaler Tastenkürzel
- Vollständig lokale Verarbeitung

## Enthalten

- `MAIN-PRODUCT-HTML-20261220T152851Z.html` - direkt einfügbare Shopify-HTML-Box-Seite
- `SOURCE-MAPPING.txt` - vollständige Zuordnungsreferenz
- `META` - Veröffentlichungsmetadaten

## Voraussetzungen

macOS, AppKit, ApplicationServices, swiftc, codesign, shasum und pbpaste sowie die macOS-Bedienungshilfe-Berechtigung für einen globalen Event-Tap.

## Installation

Das macOS-Konvertierungsskript über Keyboard Maestro oder zsh starten. `MappingSources` auf die enthaltene `SOURCE-MAPPING.txt` setzen und bei Bedarf die Bedienungshilfe-Berechtigung erteilen.
