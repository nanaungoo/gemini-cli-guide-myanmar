# Module 04: Context & Memory (GEMINI.md) 🟡 Intermediate

---

## Context System ဆိုတာ ဘာလဲ?

Gemini CLI သည် **GEMINI.md** file များမှတစ်ဆင့် project-specific context ကို model ထံ ပေးပို့ပါသည်။ ဤ system ကြောင့်:

- Prompt တိုင်းတွင် instruction ထပ်ရေးစရာ မလိုပါ
- Project coding style ကို define လုပ်ထားနိုင်ပါသည်
- AI response များကို project နှင့် ကိုက်ညီအောင် customize လုပ်နိုင်ပါသည်

---

## Context File Hierarchy

Gemini CLI သည် context file များကို hierarchy အလိုက် load လုပ်ပါသည်:

### 1. Global Context

```
~/.gemini/GEMINI.md
```

- **Scope:** Project အားလုံးအတွက် default instruction
- သင်၏ default coding preference များ သတ်မှတ်ပါ

### 2. Workspace Context

```
# Project root နှင့် subdirectory များထဲရှိ GEMINI.md
./GEMINI.md
./src/GEMINI.md
```

- **Scope:** လက်ရှိ project အတွက် instruction
- Project-specific style guide, architecture notes

### 3. Just-in-Time (JIT) Context

```
# Tool ဖြင့် file/directory access လုပ်သောအခါ auto-scan
./components/GEMINI.md
```

- **Scope:** Specific component အတွက် instruction
- Tool မှ file access လုပ်သောအခါ auto-load ဖြစ်ပါသည်

---

## GEMINI.md ရေးသားခြင်း

### ဥပမာ: TypeScript Project

```markdown
# Project: My TypeScript Library

## General Instructions

- When you generate new TypeScript code, follow the existing coding style.
- Ensure all new functions and classes have JSDoc comments.
- Prefer functional programming paradigms where appropriate.

## Coding Style

- Use 2 spaces for indentation.
- Prefix interface names with `I` (for example, `IUserService`).
- Always use strict equality (`===` and `!==`).
- Use `const` by default, `let` when reassignment is needed.

## Architecture

- Source code lives in `src/`
- Tests live in `tests/`
- Use barrel exports (`index.ts`) for public APIs

## Dependencies

- Prefer native APIs over external libraries
- Ask before adding new dependencies
```

### ဥပမာ: Python Project

```markdown
# Project: Data Pipeline

## Instructions

- Use Python 3.11+ features (type hints, match statements)
- Follow PEP 8 style guide
- All functions must have docstrings (Google style)
- Use dataclasses for data structures

## Testing

- Write pytest tests
- Aim for >80% code coverage
- Use fixtures for test data

## Conventions

- Database models in `models/`
- Business logic in `services/`
- API routes in `routes/`
```

---

## Memory Commands

### View Loaded Context

```
/memory show
```

ဤ command သည် loaded context file အားလုံး၏ concatenated content ကို ပြပေးပါမည်။

### Reload Context

```
/memory reload
```

GEMINI.md file များကို ပြန် load လုပ်ပါသည်။ File ပြင်ပြီးနောက် run ပါ။

### Add Memory

```
/memory add Always use TypeScript strict mode
```

Global `~/.gemini/GEMINI.md` သို့ text ထည့်ပေးပါသည်။

---

## File Import System

GEMINI.md file ထဲတွင် အခြား file များကို import လုပ်နိုင်ပါသည်:

### ဥပမာ

```markdown
# Main GEMINI.md

This is the main project context.

@./components/instructions.md

More content here.

@../shared/style-guide.md
```

- `@./relative/path.md` — Relative path
- `@../shared/file.md` — Parent directory
- `@/absolute/path.md` — Absolute path

ဤ feature ကြောင့် large context များကို file ငယ်များခွဲပြီး organize လုပ်နိုင်ပါသည်။

---

## Custom Context File Name

Default `GEMINI.md` အမည်အစား custom name သုံးလိုပါက:

### settings.json

```json
{
  "context": {
    "fileName": ["AGENTS.md", "CONTEXT.md", "GEMINI.md"]
  }
}
```

File name အမျိုးမျိုးကို priority အလိုက် scan လုပ်ပေးပါမည်။

---

## .geminiignore

`.gitignore` ကဲ့သို့ပင် Gemini CLI ကို ignore လုပ်သော file/directory များ သတ်မှတ်နိုင်ပါသည်:

```
# .geminiignore
node_modules/
.env
*.log
dist/
build/
.git/
```

---

## Context Best Practice

1. **Global GEMINI.md** — Default preference များထည့်ပါ (language, style)
2. **Project GEMINI.md** — Architecture, conventions, dependencies
3. **Component GEMINI.md** — Specific component instruction
4. **Import သုံးပါ** — Large context ကို file ငယ်များခွဲပါ
5. **.geminiignore** — Sensitive file များ exclude လုပ်ပါ

---

**နောက် module:** [05 - Shell Commands & Automation →](./05-shell-automation.md)
