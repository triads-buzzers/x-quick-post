# しょうへいジャーナルに追加.shortcut

This is a working iOS Shortcut (not just instructions). It receives text as
Shortcut Input and writes it to `しょうへいジャーナル/<today's date>.txt` in
iCloud Drive → Shortcuts: appends to today's file if it already exists,
otherwise creates it. This is the target for the "ジャーナル連携" setting in
the main app (`../index.html`).

## Install on iPhone

1. AirDrop / Files-app-open / Messages the `.shortcut` file to the iPhone.
2. Shortcuts will show an "Untrusted Shortcut" import screen the first time
   (Settings → Shortcuts → Advanced → Allow Untrusted Shortcuts must be on).
   Review the actions, then tap Add Shortcut.
3. Confirm the imported shortcut's name is exactly `しょうへいジャーナルに追加`
   (rename it if Shortcuts appended anything to the name on import), and make
   sure the app's settings field matches that name exactly.
4. In the Files app, journal entries land in iCloud Drive → Shortcuts →
   しょうへいジャーナル → `YYYY-MM-DD.txt`.

## Regenerating / editing

The source is `shohei-journal.cherri`, written in
[Cherri](https://cherrilang.org), a compiled DSL that targets the Shortcuts
file format directly (no iOS device needed to build it). To rebuild after
editing:

```sh
git clone https://github.com/electrikmilk/cherri.git
cd cherri && go build -o cherri .
./cherri ../shohei-journal.cherri --skip-sign -o ../しょうへいジャーナルに追加.shortcut
```

`--skip-sign` avoids sending the shortcut to any third-party signing
service; the output is an unsigned `.shortcut`, which iOS can still import
locally once "Allow Untrusted Shortcuts" is enabled.
