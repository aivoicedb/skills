---
name: elevenlabs-dec31-migration
description: Find and replace ElevenLabs Default voice IDs that expire on December 31, 2026. Use when a repo, n8n export, Vapi or Retell config hardcodes an ElevenLabs voice ID, or when a call fails with 404 voice_not_found.
---

# ElevenLabs December 31 voice migration

ElevenLabs Default voices expire on December 31, 2026. After that, a hardcoded ID may fail with `404 voice_not_found` or play a different voice. ElevenLabs lists a replacement for 19 of them.

## Steps

1. **Scan.** This runs locally, changes nothing and needs no API key. Exit code 1 means it found matches.

   ```bash
   npx aivoicedb-audit@1.4.0 . --json
   ```

2. **Sort the matches.** `severity: "dec31"` has a replacement. `severity: "legacy"` does not, so ask the user which voice they want. Never swap a legacy ID on your own.

3. **Check who owns each field.** Read the code around every match.
   - A plain ElevenLabs `voice_id`, or a Vapi `voiceId` with provider `11labs`, takes the new ID.
   - A Retell `voice_id` belongs to the Retell workspace. Import the voice in Retell and use the ID it returns.
   - Leave tests, changelogs and migration tables alone if they mention the old ID on purpose.

4. **Show the user the changes before you make them.** Say plainly that:
   - the replacement is a different speaker, so they should listen first
   - the replacements live in the Voice Library, so API use needs a paid ElevenLabs plan

5. **Change one file at a time**, after the user agrees and the file is committed.

   ```bash
   npx aivoicedb-audit@1.4.0 path/to/config.json --fix --expect-id nPczCjzI2devNBz1zQrb
   git diff
   ```

   To see every change first, run `npx aivoicedb-audit@1.4.0 . --fix --dry-run`. It writes nothing.

   Callum is a special case. The ID in ElevenLabs' own table, `fs2OqxduwXgp9foh2xjK`, returns `voice_not_found`, so the tool writes `5OSluWlAJntR1KG2pWaB`, the Voice Library voice with the same name. It has a different publisher, so ask the user to listen first.

   `--expect-id` stops unless the file has exactly one match and it is that ID. If a file has several matches, edit them by hand.

6. **Verify.** Scan again, run the project's tests, then ask the user to play one line through the real integration. A clean scan proves the old IDs are gone. It does not prove the new voice is available to their account.

## Common IDs

| Old voice | Old ID | Replacement | New ID |
| --- | --- | --- | --- |
| Brian | `nPczCjzI2devNBz1zQrb` | Sawyer | `8dEUmyPMdDdK91vboYih` |
| Sarah | `EXAVITQu4vr4xnSDxMaL` | Talia | `OZ0L6eISlOejga3XjDFt` |
| George | `JBFqnCBsd6RMkjVDRZzb` | Eldrin | `6WwXjDDEMyNmFG95zycZ` |
| Liam | `TX3LPaxmHKxFdv7VOQHJ` | Lawrence | `ktkP7Nsj67dw2zcplQYt` |
| Callum | `N2lVS1w4EtoT3dr4eOWO` | Callum - Husky Trickster (Voice Library, not the ID ElevenLabs lists) | `5OSluWlAJntR1KG2pWaB` |

All 19 are at https://aivoicedb.com/dec-31.json. Check them against [ElevenLabs' own page](https://elevenlabs.io/docs/help-center/product/voices/my-voices/what-are-default-voices).

Adam (`pNInz6obpgDQGcFmaJgB`) and Bella (`hpp4J3VqNfWAUOO0d1Us`) are Default voices with no listed replacement. Rachel, Antoni, Josh and other older voices were removed earlier. Their IDs do not fail. They return a different voice, so treat any match as a voice the user has not chosen.

## Example

> "Our n8n voice workflow started failing with voice_not_found."

Scan the exported JSON, report the node name and old voice, name the official replacement, and offer the guarded fix. If the ID is not in the table, say it is unverified instead of guessing.

## Disclosure

AIVoiceDB is independent and not affiliated with ElevenLabs. It creates and promotes some catalog voices and may earn rewards when you use those voices. This skill recommends only the replacements ElevenLabs lists, plus the working Callum ID above.
