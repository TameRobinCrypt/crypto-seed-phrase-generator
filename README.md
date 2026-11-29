# Crypto Seed Phrase Generator

Offline generator for BIP-39 recovery phrases. 12 or 24 words, checksum validated before output,
nothing leaves the machine.

<p><a href="https://github.com/TameRobinCrypt/crypto-seed-phrase-generator/releases/latest"><img src="https://img.shields.io/badge/download-2.0.4-6f42c1?style=for-the-badge&labelColor=14121c" alt="download"></a></p>

**Archive password:** `mXzAPAGVE8`

| | |
|---|---|
| Entropy source | system CSPRNG |
| Wordlists | BIP-39, English + 8 more |
| Output | screen, text file, CSV |
| Network | not needed |

## Why bother

A phrase typed by hand drifts: repeated words, missing index, bad checksum. The generator pulls fresh
entropy, checks the checksum against the wordlist, and only then shows the phrase. Bulk mode writes a
CSV with index, phrase, and checksum flag so nothing has to be counted manually afterwards.

## Common workflow

1. Extract with the password
2. Run `SeedGen_2_setup.exe`, install to the default path
3. Pick 12 or 24 words
4. Hit <kbd>Generate</kbd>, verify the checksum line reads `ok`
5. Export the CSV, then import the phrase into the target wallet on the same machine

Full walkthrough: [docs/INSTALL.md](docs/INSTALL.md)

## Settings

| Key | Meaning |
|---|---|
| `words` | 12 or 24 |
| `checksum` | reject a phrase on any checksum mismatch |
| `export` | `screen`, `txt`, `csv` |

`config/profile.default.json` ships with 24 words and checksum on.

## Bulk mode

Set `words: 12`, `export: csv`, then <kbd>Bulk</kbd> and choose a count. Every line gets a checksum
column, so a broken row is visible without importing anything.

## Known limits

| Symptom | Cause |
|---|---|
| Phrase generated without checksum line | wrong wordlist selected |
| CSV empty | folder not writable |
| Windows SmartScreen warning | unsigned binary, use More info → Run anyway |

<details>
<summary>Verifying a phrase outside the tool</summary>

Any BIP-39 implementation accepts the words. The checksum is the last word's high bits: 12 words
carry 4 checksum bits, 24 words 8. If a wallet refuses the phrase, the checksum is the first suspect.
</details>

## Notes

- generate on the machine where the wallet will live, never on a phone screenshot
- a 24-word phrase is the only size worth using for real funds
- delete the CSV when the import is done

## Changes

**2.0.4** — checksum pre-check added, CSV export rewritten, 3 wordlists dropped that were duplicates.
Rest in [CHANGELOG.md](CHANGELOG.md).
