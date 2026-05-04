# Module 02: Core Commands & REPL 🟢 Beginner

---

## CLI Command Reference

### Launch Commands

| Command | Description | ဥပမာ |
|---------|-------------|-------|
| `gemini` | Interactive REPL စတင်ခြင်း | `gemini` |
| `gemini -p "query"` | Non-interactive mode | `gemini -p "explain this code"` |
| `gemini "query"` | Query + interactive continue | `gemini "what is this project"` |
| `gemini -i "query"` | Prompt run ပြီး interactive continue | `gemini -i "check for bugs"` |
| `cat file \| gemini` | Piped content process လုပ်ခြင်း | `cat error.log \| gemini` |

### Session Commands

| Command | Description | ဥပမာ |
|---------|-------------|-------|
| `gemini -r "latest"` | နောက်ဆုံး session ကို continue | `gemini -r "latest"` |
| `gemini -r "latest" "query"` | Latest session + new prompt | `gemini -r "latest" "fix the bug"` |
| `gemini -r "<id>" "query"` | Session ID ဖြင့် resume | `gemini -r "abc123" "continue"` |
| `gemini --list-sessions` | Session များကို list လုပ်ခြင်း | `gemini --list-sessions` |
| `gemini --delete-session <n>` | Session ဖျက်ခြင်း | `gemini --delete-session 3` |

### Management Commands

| Command | Description |
|---------|-------------|
| `gemini update` | နောက်ဆုံး version သို့ update |
| `gemini extensions list` | Install ထားသော extension များ |
| `gemini mcp list` | MCP server များ |
| `gemini skills list` | Agent skill များ |

---

## CLI Options

| Option | Alias | Description |
|--------|-------|-------------|
| `--model` | `-m` | Model ရွေးချယ်ခြင်း (auto/pro/flash/flash-lite) |
| `--prompt` | `-p` | Non-interactive prompt |
| `--sandbox` | `-s` | Sandbox mode ဖွင့်ခြင်း |
| `--resume` | `-r` | Session resume |
| `--output-format` | `-o` | Output format (text/json/stream-json) |
| `--debug` | | Debug mode (verbose logging) |
| `--version` | `-v` | Version ပြခြင်း |
| `--help` | `-h` | Help ပြခြင်း |
| `--approval-mode` | | Tool approval (default/auto_edit/yolo/plan) |
| `--worktree` | `-w` | Git worktree အသစ်ဖြင့် run |

### Model Selection

| Alias | Model | အသုံးပြုပုံ |
|-------|-------|-------------|
| `auto` | gemini-2.5-pro / gemini-3-pro-preview | Default — အကောင်းဆုံး model ကို auto ရွေးပေးပါသည် |
| `pro` | gemini-2.5-pro / gemini-3-pro-preview | Complex reasoning task များအတွက် |
| `flash` | gemini-2.5-flash | ပုံမှန် task များအတွက် — မြန်ပြီး balanced |
| `flash-lite` | gemini-2.5-flash-lite | ရိုးရှင်းသော task များအတွက် — အမြန်ဆုံး |

```bash
# Model ရွေးပြီး run ခြင်း
gemini -m pro -p "analyze complex algorithm"
gemini -m flash -p "quick summary of this file"
```

---

## Interactive REPL Commands

Gemini CLI interactive session ထဲတွင် slash command များ အသုံးပြုနိုင်ပါသည်:

| Command | Description |
|---------|-------------|
| `/help` | Command အားလုံးကို ပြပေးခြင်း |
| `/quit` | Session မှ ထွက်ခြင်း |
| `/memory show` | Loaded context ပြခြင်း |
| `/memory reload` | Context file များ ပြန် load ခြင်း |
| `/memory add <text>` | Global GEMINI.md သို့ text ထည့်ခြင်း |
| `/skills list` | Available skill များ ပြခြင်း |
| `/skills reload` | Skill များ ပြန် load ခြင်း |
| `/mcp reload` | MCP server များ restart |
| `/extensions reload` | Extension များ reload |
| `/commands list` | Custom command များ |
| `/stats` | Token usage / quota ပြခြင်း |

---

## Approval Mode

Gemini CLI သည် tool execution အတွက် approval mode အမျိုးမျိုး ပေးပါသည်:

| Mode | Description |
|------|-------------|
| `default` | အရာရာ confirmation တောင်းပါသည် |
| `auto_edit` | File edit များကို auto-approve |
| `yolo` | အားလုံး auto-approve (⚠️ သတိထားပါ) |
| `plan` | Read-only mode — file modify မလုပ်ပါ |

```bash
# Plan mode ဖြင့် safe exploration
gemini --approval-mode plan

# Auto-edit mode
gemini --approval-mode auto_edit
```

---

## Keyboard Shortcuts

Interactive session ထဲတွင် အသုံးဝင်သော shortcut များ:

| Shortcut | Action |
|----------|--------|
| `Enter` | Prompt submit |
| `Shift+Enter` | New line (multiline prompt) |
| `Ctrl+C` | Cancel / Exit |
| `Ctrl+L` | Screen clear |
| `Up/Down` | History navigation |

---

## Output Format

```bash
# Plain text (default)
gemini -p "list files"

# JSON output
gemini -o json -p "analyze this code"

# Streaming JSON (JSONL)
gemini -o stream-json -p "explain the project"
```

JSON output schema:
```json
{
  "response": "model ၏ answer",
  "stats": { "tokens": "...", "latency": "..." },
  "error": { "message": "..." }
}
```

---

## ဥပမာ Workflow များ

### Quick Code Review

```bash
gemini -p "review the code in src/ and suggest improvements"
```

### Log Analysis

```bash
tail -100 /var/log/app.log | gemini "find errors and suggest fixes"
```

### Project Summary

```bash
gemini -p "summarize what this project does based on the codebase"
```

---

**နောက် module:** [03 - File Management & Code Tasks →](./03-file-management.md)
