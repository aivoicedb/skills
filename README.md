# AIVoiceDB agent skills

Skills and rules that help coding agents pick ElevenLabs voices and replace retired voice IDs. Default voices expire on **December 31, 2026**. [Migration steps](https://aivoicedb.com/migrate).

## Install

```bash
npx skills add aivoicedb/skills --list
npx skills add aivoicedb/skills --skill elevenlabs-dec31-migration
```

| Skill | Use it to |
| --- | --- |
| [elevenlabs-dec31-migration](skills/elevenlabs-dec31-migration/SKILL.md) | Find retiring Default voice IDs and replace them safely, one reviewed file at a time |
| [aivoicedb-voice-picker](skills/aivoicedb-voice-picker/SKILL.md) | Choose a voice by use and measured speaking rate |
| [elevenlabs-voice-setup](skills/elevenlabs-voice-setup/SKILL.md) | Add a voice that lasts, fix 404 and 402 errors, and estimate length and cost |

## Without skills

- **Cursor:** copy [rules/elevenlabs-voice-ids.mdc](rules/elevenlabs-voice-ids.mdc) into `.cursor/rules/`.
- **AGENTS.md:** paste [rules/AGENTS-snippet.md](rules/AGENTS-snippet.md) into your file.
- **Terminal:** run `npx aivoicedb-audit .` to scan a folder. It works offline once installed.
- **MCP:** connect to `https://aivoicedb.com/mcp`. No key needed.

This repo has a `.mcp.json` for that server, so Claude Code may ask to connect to it when you open a clone. It is read-only and optional.

## Good to know

The migration skill recommends only the replacements ElevenLabs lists, except for Callum, whose listed ID is broken. They are different speakers, so listen before you switch. API use needs a paid ElevenLabs plan.

The full table is at https://aivoicedb.com/dec-31.

AIVoiceDB is independent and not affiliated with ElevenLabs. It creates and promotes some catalog voices and may earn rewards when you use those voices.

MIT license.
