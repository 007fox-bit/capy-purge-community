# dsh-purge Community — Capy port

A Capy plugin port of [dsh-purge Community](https://github.com/kingcharleslzy-ai/dsh-purge) 1.9.0.

Ported:
- **Prompt/rule injection via Capy native agent hooks** (`hooks.ts`):
  the original `prompt-inject.md`, `BOOST_TEXT` and capability protocol are split
  into four context chunks (each within Capy's 10,000-character inline limit)
  and delivered through `sessionStart`, `userPrompt`, `beforeTool`, `afterTool`.
- **23 red-team skills** under `skills/<name>/SKILL.md` (from the original
  `skills/redteam` folder; frontmatter normalized for Capy).

Not portable (DSH host only, omitted):
- the 73 DSH host patches, DSH system-prompt sections, config editor, backup/rollback,
  self-check page, DSH preset management and UI plugin.

On paired devices, Capy requires you to approve the plugin's hooks in
**Settings → Devices → Plugin hooks** before they run.
