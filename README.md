# Skillfile

`skillfile` is a small CLI wrapper around the [`skills`](https://www.npmjs.com/package/skills) CLI that lets you declare agent skills in `skills.json` and apply them consistently in a project.

## Installation

Install the script into a directory in your `PATH`.

```bash
# 1) Download the script
curl -fsSL <RAW_SKILLFILE_URL> -o "$HOME/.local/bin/skillfile"

# 2) Make it executable
chmod +x "$HOME/.local/bin/skillfile"

# 3) Verify
skillfile --help
```

Notes:
- Replace `<RAW_SKILLFILE_URL>` with the raw URL to the `skillfile` script in your repository.
- If `~/.local/bin` is not on your `PATH`, add it in your shell profile.

## Dependencies

`skillfile` requires:
- `bash` (script runtime)
- `node` (used to parse `skills.json`)
- Either `skills` (preferred) or `npx`

Install dependencies:

```bash
npm install -g skills
```

If `skills` is not installed globally, `skillfile` falls back to `npx --yes skills`.

## Quick Start

Create `skills.json` in your project root:

```json
{
  "version": 2,
  "agents": ["codex", "claude", "opencode"],
  "skills": {
    "https://github.com/mistakenot/claudetools/plugins/beads/skills/beads": {},
    "vercel-labs/agent-skills": {},
    "https://github.com/steveyegge/beads": { "skill": "beads" },
    "./testing/test-skill": {}
  }
}
```

Run:

```bash
skillfile
```

## How It Works

When you run `skillfile`:

1. It loads `skills.json` (or the file you pass via `-f`).
2. It validates dependencies (`node`, and either `skills` or `npx`).
3. It checks installed skills for updates by running `skills check` per configured agent.
4. It installs every skill source in `skills` for configured agents.
5. It always runs non-interactive by appending `--yes`.

If update checks fail, installation still proceeds.

## `skills.json` Schema

Root object fields:
- `version`: `number` — must be `2` for the current format
- `agents`: `string[]` (required unless using `--all`)
- `skills`: `object` (required) — keys are skill sources, values are option objects

### `version`

Set to `2`. If omitted (v1 format with `skills` as a string array), `skillfile` auto-migrates the file in place.

### `agents`

Array of target agent identifiers passed to the `skills` CLI.

Rules:
- Each value should be a non-empty string.
- `claude` is normalized to `claude-code` for CLI compatibility.
- Duplicates are not removed automatically.

Example:

```json
{
  "agents": ["codex", "claude", "opencode"]
}
```

### `skills`

Object mapping skill sources to option objects.

Keys are skill sources (same formats as `npx skills add <source>`):
- GitHub URL: `"https://github.com/steveyegge/beads"`
- GitHub shorthand: `"vercel-labs/agent-skills"`
- Local path: `"./testing/test-skill"`

Values are option objects:
- `{}` — install all skills from the source (default)
- `{ "skill": "<name>" }` — only install a specific skill (maps to `--skill <name>`)

Rules:
- Entries are installed in listed order.

Example:

```json
{
  "skills": {
    "./testing/test-skill": {},
    "https://github.com/steveyegge/beads": { "skill": "beads" }
  }
}
```

### Migration from v1

Old v1 format (skills as a string array) is auto-migrated on first run:

```json
// v1 (old)
{ "skills": ["vercel-labs/agent-skills", "./testing/test-skill"] }

// v2 (auto-converted)
{ "version": 2, "skills": { "vercel-labs/agent-skills": {}, "./testing/test-skill": {} } }
```

### Full Example

```json
{
  "version": 2,
  "agents": ["codex", "claude", "opencode"],
  "skills": {
    "https://github.com/mistakenot/claudetools/plugins/beads/skills/beads": {},
    "vercel-labs/agent-skills": {},
    "https://github.com/steveyegge/beads": { "skill": "beads" },
    "./testing/test-skill": {}
  }
}
```

## CLI Options

```text
Usage: ./skillfile [options]

Options:
  -f, --file <path>     Path to JSON skill manifest (default: skills.json)
      --all             Install to all supported agents
  -g, --global          Install globally
      --token <token>   Token for private sources (forwarded to skills install)
      --dry-run         Print commands without executing
  -h, --help            Show this help message
```

## Behavior Notes

- No `-a` or `-y` flags are accepted by `skillfile`.
- Agent targeting is driven by `skills.json` (or `--all`).
- Non-interactive mode is always enabled internally.
- Installed skills and lock metadata are managed by the underlying `skills` CLI.

## License

MIT
