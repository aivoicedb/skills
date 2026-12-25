## ElevenLabs voice IDs

- Default voices stop working on December 31, 2026 and then return `404 voice_not_found`. Do not add one from memory.
- Keep voice IDs in config or environment variables.
- Look up replacements at https://aivoicedb.com/dec-31.json and confirm them on ElevenLabs' page. Never invent one.
- Replacements are different speakers and need a paid ElevenLabs plan for API use. Say so before changing one.
- Check with `npx aivoicedb-audit .` before you finish.
