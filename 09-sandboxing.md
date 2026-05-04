# Module 09: Sandboxing & Security 🔴 Advanced

---

## Sandboxing ဆိုတာ ဘာလဲ?

**Sandboxing** သည် AI tool execution ကို host system မှ isolate လုပ်ပေးသော security mechanism ဖြစ်ပါသည်။

### Sandboxing ၏ အကျိုးကျေးဇူးများ

| Benefit | ရှင်းလင်းချက် |
|---------|----------------|
| **Security** | System damage / data loss ကာကွယ်ခြင်း |
| **Isolation** | File system access ကို project directory အတွင်းသာ ကန့်သတ်ခြင်း |
| **Consistency** | System အမျိုးမျိုးတွင် reproduce လုပ်နိုင်ခြင်း |
| **Safety** | Untrusted code / experimental command run ရဲခြင်း |

---

## Enable Methods

### Method 1: Command Flag

```bash
gemini -s -p "analyze the code structure"
```

### Method 2: Environment Variable

```bash
# macOS/Linux
export GEMINI_SANDBOX=true
gemini -p "run the test suite"

# Windows PowerShell
$env:GEMINI_SANDBOX="true"
```

### Method 3: Settings File

```json
{
  "tools": {
    "sandbox": "docker"
  }
}
```

---

## Sandbox Providers

### 1. sandbox-exec (macOS)

Lightweight built-in sandboxing using macOS sandbox-exec.

```bash
gemini -s -p "run tests"
```

#### Built-in Profiles

| Profile | Description |
|---------|-------------|
| `permissive-open` | (Default) Write restriction, network allowed |
| `permissive-proxied` | Write restriction, network via proxy |
| `restrictive-open` | Strict restriction, network allowed |
| `restrictive-proxied` | Strict restriction, network via proxy |
| `strict-open` | Read+write restriction, network allowed |
| `strict-proxied` | Read+write restriction, network via proxy |

```bash
export SEATBELT_PROFILE=restrictive-open
```

### 2. Docker (Cross-platform)

Complete process isolation using container technology.

```bash
export GEMINI_SANDBOX=docker
gemini -p "build the project"
```

#### Custom Sandbox Image

```json
{
  "tools": {
    "sandbox": {
      "command": "docker",
      "image": "us-central1-docker.pkg.dev/my-project/my-repo/my-custom-sandbox:latest"
    }
  }
}
```

#### Auto-build from Dockerfile

```bash
# .gemini/sandbox.Dockerfile ထဲတွင် Dockerfile ရေးပါ
BUILD_SANDBOX=1 GEMINI_SANDBOX=docker gemini -p "run my custom build"
```

### 3. Podman

Docker alternative — ထပ်တူ syntax အသုံးပြုနိုင်ပါသည်:

```bash
export GEMINI_SANDBOX=podman
```

### 4. gVisor/runsc (Linux)

Strongest isolation — user-space kernel ဖြင့် container run ခြင်း:

```bash
export GEMINI_SANDBOX=runsc
```

#### Prerequisites

- Linux only
- Docker installed
- gVisor/runsc runtime configured

### 5. LXC/LXD (Linux)

Full-system container sandboxing:

```bash
# LXD initialize
lxd init --auto

# Container ဖန်တီး
lxc launch ubuntu:24.04 gemini-sandbox

# Enable
export GEMINI_SANDBOX=lxc
```

---

## Tool-level Sandboxing

Gemini CLI သည် individual tool execution (shell_exec, write_file) အတွက် tool-level sandboxing ပေးပါသည်။

### Disable Tool Sandboxing

```json
{
  "security": {
    "toolSandboxing": false
  }
}
```

---

## Sandbox Expansion

Sandboxed command သည် permission restriction ကြောင့် fail ဖြစ်ပါက Gemini CLI သည် **Sandbox Expansion Request** ပြပေးပါမည်:

1. **Detection** — Permission denial detect
2. **Request** — Additional permission ဘာလိုတယ် modal ပြ
3. **Approval** — User approve → extended permission ဖြင့် re-run

---

## External Mounts

Sandbox ကို project directory ပြင်ပ file များ access ပေးလိုပါက:

```bash
export SANDBOX_MOUNTS="/data/input:/data/input:ro,/data/output:/data/output:rw"
```

Format: `from:to:opts` (opts: `ro` = read-only, `rw` = read-write)

---

## Trusted Folders

Gemini CLI သည် folder trust system ဖြင့် security ထိန်းချုပ်ပါသည်:

```bash
# Skip trust check
gemini --skip-trust
```

---

## Security Best Practice

1. **Production တွင် sandbox သုံးပါ** — `gemini -s` flag အမြဲသုံးပါ
2. **`yolo` mode ရှောင်ပါ** — Destructive operation အတွက် `default` mode သုံးပါ
3. **Environment variable ကာကွယ်ပါ** — `.env` file ကို `.geminiignore` ထဲထည့်ပါ
4. **MCP server trust စစ်ပါ** — Unknown server ကို `trust: false` ထားပါ
5. **Docker sandbox** — Untrusted code အတွက် Docker sandbox သုံးပါ
6. **Custom image** — Project-specific dependency ရှိပါက custom sandbox image ဖန်တီးပါ

---

**နောက် module:** [10 - Headless Mode & CI/CD →](./10-headless-cicd.md)
