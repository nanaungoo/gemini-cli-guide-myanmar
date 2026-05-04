# Module 07: Extensions & Agent Skills 🟡 Intermediate

---

## Extensions ဆိုတာ ဘာလဲ?

**Extension** သည် Gemini CLI ၏ capability ကို expand လုပ်ပေးသော package ဖြစ်ပါသည်။ Extension တစ်ခုတွင် ပါဝင်သည်များ:

- **Prompts** — Pre-built prompt template များ
- **MCP Servers** — External tool/service connection
- **Custom Commands** — Slash command များ
- **Themes** — UI customization
- **Hooks** — Event-driven script များ
- **Sub-agents** — Specialized agent များ
- **Agent Skills** — Task-specific expertise

---

## Extension Management

### Install

```bash
# GitHub URL မှ install
gemini extensions install https://github.com/user/my-extension

# Specific branch/tag ဖြင့်
gemini extensions install https://github.com/user/my-extension --ref develop

# Auto-update enable ဖြင့်
gemini extensions install https://github.com/user/my-extension --auto-update
```

### List

```bash
gemini extensions list
```

### Update

```bash
# Specific extension
gemini extensions update my-extension

# All extensions
gemini extensions update --all
```

### Enable/Disable

```bash
gemini extensions enable my-extension
gemini extensions disable my-extension
```

### Uninstall

```bash
gemini extensions uninstall my-extension
```

### Development

```bash
# Template မှ extension အသစ်ဖန်တီး
gemini extensions new ./my-extension

# Local extension link (development)
gemini extensions link /path/to/extension

# Validate extension
gemini extensions validate ./my-extension
```

---

## Extension Gallery

https://geminicli.com/extensions/browse/ တွင် community extension များကို browse လုပ်နိုင်ပါသည်။

---

## Agent Skills ဆိုတာ ဘာလဲ?

**Agent Skill** သည် specialized expertise ဖြစ်ပြီး Gemini CLI ကို specific task များအတွက် capability ပေးပါသည်။

### Skills vs Context Files

| Feature | GEMINI.md (Context) | Agent Skills |
|---------|---------------------|-------------|
| Loading | Always loaded | On-demand activation |
| Scope | Workspace-wide | Task-specific |
| Token Usage | Always consumes | Only when activated |
| Content | General instruction | Specialized expertise |

### Skill Lifecycle

1. **Discovery** — Session စတင်သောအခါ available skill များ scan
2. **Activation** — Task နှင့် ကိုက်ညီသော skill ကို activate
3. **Consent** — User confirmation prompt
4. **Injection** — Skill content ကို conversation ထဲထည့်ပေးပါသည်
5. **Execution** — Specialized expertise ဖြင့် task လုပ်ဆောင်

---

## Skill Discovery Locations

Priority အလိုက် (အနိမ့်ဆုံး → အမြင့်ဆုံး):

| Priority | Location | Description |
|----------|----------|-------------|
| 1 (Lowest) | Built-in skills | Gemini CLI ပါဝင်သော standard skills |
| 2 | Extension skills | Extension ထဲတွင်ပါဝင်သော skills |
| 3 | User skills | `~/.gemini/skills/` |
| 4 (Highest) | Workspace skills | `.gemini/skills/` (project-level) |

---

## Skill Management

### Interactive Commands

```
/skills list              # Skill များ ပြခြင်း
/skills list all          # Built-in skill များအပါအဝင်
/skills list nodesc       # Description မပါဘဲ
/skills reload            # Skill များ reload
/skills disable <name>    # Skill disable
/skills enable <name>     # Skill enable
```

### CLI Commands

```bash
# List all skills
gemini skills list --all

# Install from Git
gemini skills install https://github.com/user/repo.git

# Uninstall
gemini skills uninstall my-skill --scope workspace

# Link local skill
gemini skills link /path/to/my-skills
```

### Scope Option

| Scope | Description |
|-------|-------------|
| `user` | Global (default) — သင့် user account အတွက် |
| `workspace` | Project-level — team နှင့် share လုပ်နိုင် |

---

## Creating Skills

### Skill Directory Structure

```
my-skill/
├── SKILL.md           # Skill instruction (required)
├── scripts/           # Helper scripts
├── templates/         # Template files
└── examples/          # Example data
```

### SKILL.md Example

```markdown
# Security Audit Skill

## Purpose
Perform security audit on codebase.

## Instructions
1. Check for hardcoded secrets
2. Scan for SQL injection vulnerabilities
3. Review authentication implementation
4. Check dependency vulnerabilities

## Tools Required
- grep, find (shell commands)
- npm audit (dependency check)
```

---

## Skills Best Practice

1. **Specific skill ဖန်တီးပါ** — Scope ကျဥ်းကျဥ်းထားပါ
2. **Resource bundle လုပ်ပါ** — Script, template, example data ထည့်ပါ
3. **Progressive disclosure** — Metadata ပဲ load ပြီး detail ကို activate မှ load
4. **Version control** — Workspace skill များကို git ထဲထည့်ပါ
5. **Test ပါ** — Skill ကို activate ပြီး စမ်းကြည့်ပါ

---

**နောက် module:** [08 - MCP Server Integration →](./08-mcp-servers.md)
