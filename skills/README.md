# Helium agent skills

Skills that teach AI agents (Claude Code, Codex, Cursor and others) how to work with Helium. Customers install them with:

```bash
npx skills add cloudcaptainai/docs --skill helium-data-access
npx skills add cloudcaptainai/docs --skill helium-diagnostics
```

This folder is excluded from the published docs site by `.mintignore`. See the [Data Access skill page](https://docs.tryhelium.com/data-access/agent-skill) and the [diagnostic report guide](https://docs.tryhelium.com/guides/diagnostic-report) for setup and usage.

## Adding an investigation

1. Add `helium-data-access/references/<name>.md`. Follow the existing recipes: when to use it, numbered steps with one runnable query each, how to read the result, and what to report.
2. Add one line for it under **Investigation recipes** in `helium-data-access/SKILL.md`, and in the list on `data-access/agent-skill.mdx`.
3. Run every query against `customer_v1` as an org user before merging. Use only columns from `data-access/schema.mdx`.

Keep rules that apply to every query in `SKILL.md`, and anything specific to one investigation in its recipe. When the `customer_v1` schema or API limits change, update `SKILL.md` along with the docs pages.
