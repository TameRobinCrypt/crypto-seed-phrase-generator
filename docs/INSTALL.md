# Install

## Requirements

- Windows 10 22H2 / 11, x64
- 200 MB free
- no network needed at any point

## Steps

1. Extract the archive with the password from the README
2. Run `SeedGen_2_setup.exe`, default path, no launch at the end
3. Start the app from the shortcut
4. Open Settings, pick the wordlist and the word count
5. Generate, confirm the checksum line reads `ok`
6. Export and store the file offline

## Settings file

`%APPDATA%\SeedGen\profile.json`

```json
{ "words": 24, "checksum": true, "export": "csv", "wordlist": "english" }
```

## Bulk generation

1. Settings → export `csv`, words `12`
2. Bulk, enter the count
3. Wait for the progress bar, then open the CSV and check the checksum column

## Problems

- No checksum line: the wordlist did not load, reinstall
- Empty CSV: pick a different output folder
- SmartScreen: More info → Run anyway, the binary is unsigned
- Antivirus eats the exe: add an exclusion for the install folder
