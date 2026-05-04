# Module 01: Introduction & Installation 🟢 Beginner

---

## Gemini CLI ဆိုတာ ဘာလဲ?

**Gemini CLI** သည် Google ၏ Gemini language model ကို terminal ထဲတွင် တိုက်ရိုက် အသုံးပြုနိုင်သော **AI-powered command line tool** ဖြစ်ပါသည်။

### Gemini CLI ၏ အဓိက အင်္ဂါရပ်များ

- **Code Understanding** — Codebase ကို ဖတ်/ခွဲခြမ်း/ရှင်းပြပေးနိုင်ခြင်း
- **File Management** — File များကို read/write/edit လုပ်ပေးနိုင်ခြင်း
- **Shell Integration** — Terminal command များကို run ပေးနိုင်ခြင်း
- **Task Automation** — Complex workflow များကို automate လုပ်ပေးနိုင်ခြင်း
- **Web Search** — Internet မှ အချက်အလက် ရှာဖွေပေးနိုင်ခြင်း
- **Session Management** — Conversation history ကို ထိန်းချုပ်နိုင်ခြင်း
- **Extensible** — Extensions, MCP servers, Agent Skills ဖြင့် စွမ်းဆောင်ရည် တိုးချဲ့နိုင်ခြင်း

### Gemini CLI သည် ဘယ်သူတွေအတွက်လဲ?

| အသုံးပြုသူ | အသုံးပြုပုံ |
|-------------|-------------|
| Developer | Code exploration, generation, refactoring, debugging |
| DevOps | Script automation, CI/CD pipeline integration |
| Data Scientist | Data processing, file transformation |
| Technical Writer | Documentation generation, code analysis |

---

## Installation

### Method 1: NPM (Recommended)

```bash
npm install -g @google/gemini-cli
```

Version စစ်ဆေးခြင်း:

```bash
gemini --version
```

### Method 2: NPX (Quick Try)

```bash
npx @google/gemini-cli
```

---

## Authentication Setup

Gemini CLI အသုံးပြုရန် Google account ဖြင့် authenticate လုပ်ရန် လိုအပ်ပါသည်။

### Step 1: Gemini CLI ကို run ပါ

```bash
gemini
```

### Step 2: Authentication method ရွေးပါ

```
How would you like to authenticate for this project?
1. Sign in with Google
2. Use API key
```

**Option 1** ကို ရွေးပါ — Google account ဖြင့် sign in လုပ်ပါ။

### Step 3: Google account ရွေးပြီး authorize လုပ်ပါ

Browser popup ပေါ်လာပြီး Google account ရွေးချယ်ပြီး sign in လုပ်ပါ။

### Alternative: API Key ဖြင့်

Google Cloud Console မှ API key ရယူပြီး environment variable သတ်မှတ်နိုင်ပါသည်:

```bash
export GEMINI_API_KEY="your-api-key-here"
```

### Enterprise Authentication

Enterprise account အတွက် Google Cloud project configure လုပ်ရန် လိုအပ်ပါသည်။ အသေးစိတ်ကို [Authentication docs](https://geminicli.com/docs/get-started/authentication) တွင် ကြည့်ပါ။

---

## ပထမဆုံး Session

### Interactive Mode စတင်ခြင်း

```bash
gemini
```

ဤ command run လိုက်ပါက interactive REPL (Read-Eval-Print Loop) စတင်ပါမည်။

### ပထမ Prompt စမ်းကြည့်ခြင်း

```
> What is this project about?
```

Gemini CLI သည် လက်ရှိ directory ရှိ file များကို ဖတ်ပြီး project အကြောင်း ရှင်းပြပေးပါမည်။

### Code Generation စမ်းကြည့်ခြင်း

```
> Write a Python function to calculate fibonacci numbers
```

### File Analysis စမ်းကြည့်ခြင်း

```
> Explain the code in src/main.js
```

---

## Non-Interactive Mode

Prompt တစ်ခုတည်း run ပြီး ပြန်ထွက်လိုပါက `-p` flag အသုံးပြုပါ:

```bash
gemini -p "summarize README.md"
```

Piped input အသုံးပြုခြင်း:

```bash
cat logs.txt | gemini "analyze these logs and find errors"
```

---

## Update

```bash
gemini update
```

---

## ✅ Setup Checklist

- [ ] Node.js v18+ install ထားပြီ
- [ ] `npm install -g @google/gemini-cli` run ပြီးပြီ
- [ ] `gemini --version` ဖြင့် version စစ်ဆေးပြီးပြီ
- [ ] Google account ဖြင့် authenticate လုပ်ပြီးပြီ
- [ ] ပထမဆုံး interactive session စတင်ပြီးပြီ

---

**နောက် module:** [02 - Core Commands & REPL →](./02-core-commands.md)
