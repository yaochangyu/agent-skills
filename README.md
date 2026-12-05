# agent-skills

**English** | [繁體中文](README.zh-TW.md)

A growing collection of reusable Agent Skills managed with [`npx skills`](https://skills.sh/). Currently includes `to-html`, with more skills to be added over time.

## Available Skills

| Skill | Description | Docs |
|---|---|---|
| **to-html** | Convert Markdown documents, specs, or technical docs into clean, non-AI-slop (`unslop`) single-page HTML with shadow-free orthogonal SVG diagrams (`diagram-design`) and instant System / Light / Dark switching across 30 built-in theme pairs. | [English](skills/to-html/README.md) \| [繁體中文](skills/to-html/README.zh-TW.md) \| [SKILL.md](skills/to-html/SKILL.md) |

---

## Manage Skills with `npx skills`

### Install

```bash
# List available skills in this repository
npx skills add yaochangyu/agent-skills -l

# Project install (current project only, into ./.agents/skills or the agent's project skills dir)
npx skills add yaochangyu/agent-skills --skill to-html

# Global install (available in every project, into the user-level skills dir)
npx skills add yaochangyu/agent-skills --skill to-html -g

# Install all skills in this repository (project / global)
npx skills add yaochangyu/agent-skills --all
npx skills add yaochangyu/agent-skills --all -g

# Install from a local clone (for development/testing)
npx skills add . --skill to-html        # project
npx skills add . --skill to-html -g     # global
```

### List, Update & Remove

```bash
# List installed skills (project / global)
npx skills list
npx skills list -g

# Update installed skills (project / global)
npx skills update
npx skills update -g

# Remove a skill (project / global)
npx skills remove to-html
npx skills remove to-html -g
```

---

## Prompt Usage Examples

Once installed, trigger a skill directly by name or describe the matching task in your prompt:

| Scenario | Example Prompt |
|---|---|
| **Convert a doc with default theme** | `Use to-html to convert docs/architecture.md into a single-page HTML.` |
| **Specify a theme by number or name** | `Convert spec.md to HTML using to-html with theme #18 (Tokyo Night).` |
| **Generate all 30 theme variants** | `Use to-html on guide.md and generate all 30 light/dark theme pairs.` |
| **Operations / architecture report** | `Turn this runbook.md into a light/dark switchable HTML report with orthogonal SVG diagrams.` |

---

## Repository Structure

```text
agent-skills/
├── README.md                  # English repository overview
├── README.zh-TW.md            # Traditional Chinese repository overview
└── skills/
    └── to-html/
        ├── SKILL.md           # Skill definition and execution workflow
        ├── AGENTS.md          # Maintenance, palette expansion, and test workflow
        ├── README.md          # English documentation & 30 theme previews
        ├── README.zh-TW.md    # Traditional Chinese documentation & 30 theme previews
        ├── references/        # Theme palette library and fallback design rules
        └── tests/             # Test fixture and light/dark preview screenshots
```

---

## Maintenance & Testing

Each skill defines its own maintenance, verification, and testing checklist in its `AGENTS.md`:

- `to-html`: See [skills/to-html/AGENTS.md](skills/to-html/AGENTS.md) for WCAG 2.1 contrast checks, SVG geometry verification, Playwright screenshot generation, and README synchronization.
