# Module 05: Shell Commands & Automation 🟡 Intermediate

---

## Shell Integration

Gemini CLI သည် shell command များကို directly run ပေးနိုင်ပါသည်။ AI သည် သင့် system ကို interact လုပ်ပြီး task များ လုပ်ဆောင်ပေးပါသည်။

### Shell Command Execution

```
> Run 'ls -la' and tell me the largest files
```

Gemini CLI သည်:
1. `ls -la` command ကို run ပါမည်
2. Output ကို analyze လုပ်ပါမည်
3. Largest file များကို ပြပေးပါမည်

### Multi-Step Command

```
> Find all JavaScript files larger than 1MB, count the lines in each, and create a summary report
```

---

## Task Automation

### Batch File Processing

```
> Convert all .png images in the assets folder to .webp format
```

### Git Automation

```
> Create a new branch called 'feature/user-auth', stage all changes, and commit with a descriptive message
```

### Build & Test

```
> Run the test suite, and if all tests pass, build the project and create a production bundle
```

### Dependency Management

```
> Check for outdated npm packages and update them to the latest versions
```

---

## Advanced Automation Patterns

### Pattern 1: Conditional Execution

```
> Check if the Docker container 'myapp' is running. If not, build and start it.
```

### Pattern 2: Error Recovery

```
> Run the migration script. If it fails, rollback the database and alert me.
```

### Pattern 3: Pipeline

```
> Fetch the latest data from the API, transform it to CSV, and upload it to the S3 bucket
```

---

## Custom Commands

Gemini CLI တွင် frequently used prompt များအတွက် **custom slash command** ဖန်တီးနိုင်ပါသည်။

### Custom Command Setup

Project directory ထဲတွင် `.gemini/commands/` folder ဖန်တီးပါ:

```
.gemini/
├── commands/
│   ├── deploy.md
│   ├── review.md
│   └── test.md
└── GEMINI.md
```

### Command File (deploy.md)

```markdown
Run the following steps in order:
1. Run all tests with `npm test`
2. Build the project with `npm run build`
3. Deploy to staging with `npm run deploy:staging`
4. Verify the deployment by checking the health endpoint
```

### Using Custom Commands

```
/deploy
```

ဤ command ကို run လိုက်ပါက deploy.md ထဲရှိ instruction အတိုင်း step-by-step run ပေးပါမည်။

---

## Hooks

**Hooks** သည် Gemini CLI ရှိ specific event များတွင် custom script များ run လုပ်ပေးပါသည်။

### Hook Event များ

| Event | ဖြစ်သောအချိန် |
|-------|---------------|
| `before_prompt` | User prompt မပို့ခင် |
| `after_prompt` | User prompt ပို့ပြီးနောက် |
| `before_tool` | Tool execution မလုပ်ခင် |
| `after_tool` | Tool execution ပြီးနောက် |
| `on_error` | Error ဖြစ်သောအခါ |

### Hook Configuration

settings.json ထဲတွင်:

```json
{
  "hooks": {
    "before_prompt": [
      {
        "command": "echo 'Processing...'",
        "description": "Log before each prompt"
      }
    ],
    "after_tool": [
      {
        "command": "scripts/validate-output.sh",
        "description": "Validate tool output"
      }
    ]
  }
}
```

---

## IDE Integration

Gemini CLI ကို IDE များနှင့် integrate လုပ်နိုင်ပါသည်:

### VS Code Integration

VS Code terminal ထဲတွင် `gemini` ကို directly run နိုင်ပါသည်။

### Zed Editor Integration

```bash
gemini --experimental-zed-integration
```

---

## Automation Examples

### Daily Backup

```
> Every day at 9am, backup the database, compress the backup file, and upload it to Google Cloud Storage
```

### Code Quality Check

```
> Run ESLint, Prettier, and TypeScript compiler checks on the entire project. Create a report of all issues found.
```

### Release Process

```
> Bump the version in package.json, update CHANGELOG.md, create a git tag, and push everything to the remote repository
```

---

## 💡 Best Practice — Automation

1. **Step-by-step prompt ရေးပါ** — Complex task ကို step ခွဲပါ
2. **Error handling ထည့်ပါ** — "If X fails, do Y" pattern သုံးပါ
3. **Approval mode ဂရုစိုက်ပါ** — Destructive command အတွက် `default` mode သုံးပါ
4. **Test first** — Non-production environment မှာ test ပါ
5. **Custom command** — Repeated task များအတွက် command file ဖန်တီးပါ

---

**နောက် module:** [06 - Session Management →](./06-session-management.md)
