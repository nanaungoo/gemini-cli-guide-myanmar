# Module 10: Headless Mode & CI/CD 🔴 Advanced

---

## Headless Mode ဆိုတာ ဘာလဲ?

**Headless mode** သည် Gemini CLI ကို non-interactive / programmatic interface ဖြင့် အသုံးပြုနိုင်သော mode ဖြစ်ပါသည်။

### Trigger Condition

- Non-TTY environment တွင် run သောအခါ
- `-p` / `--prompt` flag ဖြင့် run သောအခါ

---

## Output Format

### Text (Default)

```bash
gemini -p "explain this project"
```

Plain text output ပြန်ပေးပါသည်။

### JSON

```bash
gemini -o json -p "analyze this code"
```

Output schema:

```json
{
  "response": "model ၏ answer text",
  "stats": {
    "tokens": "...",
    "latency": "..."
  },
  "error": {
    "message": "..."
  }
}
```

### Stream JSON (JSONL)

```bash
gemini -o stream-json -p "explain the project"
```

Newline-delimited JSON event များ streaming:

| Event Type | Description |
|-----------|-------------|
| `init` | Session metadata (session ID, model) |
| `message` | User/assistant message chunks |
| `tool_use` | Tool call requests + arguments |
| `tool_result` | Tool execution output |
| `error` | Non-fatal warnings / system errors |
| `result` | Final outcome + aggregated stats |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | General error / API failure |
| `42` | Input error (invalid prompt/arguments) |
| `53` | Turn limit exceeded |

---

## CI/CD Integration

### GitHub Actions

```yaml
name: AI Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Gemini CLI
        run: npm install -g @google/gemini-cli

      - name: Review PR Changes
        env:
          GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
        run: |
          git diff origin/main...HEAD > /tmp/changes.diff
          gemini -o json -p "Review these code changes and provide feedback: $(cat /tmp/changes.diff)" > review.json

      - name: Post Review Comment
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = JSON.parse(fs.readFileSync('review.json', 'utf8'));
            github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: review.response
            });
```

### GitLab CI

```yaml
ai-review:
  stage: review
  image: node:20
  script:
    - npm install -g @google/gemini-cli
    - git diff origin/main...HEAD > changes.diff
    - gemini -o json -p "Review these changes: $(cat changes.diff)" > review.json
    - cat review.json | jq -r '.response'
  variables:
    GEMINI_API_KEY: $GEMINI_API_KEY
```

---

## Automation Scripts

### Bash Script

```bash
#!/bin/bash
# ai-review.sh — Automated code review

set -e

DIFF=$(git diff --cached)
if [ -z "$DIFF" ]; then
  echo "No changes to review"
  exit 0
fi

REVIEW=$(gemini -o json -p "Review this code change and suggest improvements:

$DIFF")

echo "$REVIEW" | jq -r '.response'
EXIT_CODE=$(echo "$REVIEW" | jq -r '.error // empty')

if [ -n "$EXIT_CODE" ]; then
  echo "Review completed with warnings"
fi
```

### Python Script

```python
import subprocess
import json

def ai_review(prompt: str) -> dict:
    """Run Gemini CLI in headless mode and return structured result."""
    result = subprocess.run(
        ["gemini", "-o", "json", "-p", prompt],
        capture_output=True,
        text=True
    )

    if result.returncode == 0:
        return json.loads(result.stdout)
    else:
        return {"error": result.stderr, "exit_code": result.returncode}

# Usage
response = ai_review("Summarize the README.md file")
print(response["response"])
```

### Node.js Script

```javascript
const { execSync } = require('child_process');

function geminiQuery(prompt) {
  const result = execSync(
    `gemini -o json -p "${prompt.replace(/"/g, '\\"')}"`,
    { encoding: 'utf-8' }
  );
  return JSON.parse(result);
}

// Usage
const review = geminiQuery('Review the code in src/');
console.log(review.response);
```

---

## Streaming JSON Processing

```bash
gemini -o stream-json -p "analyze the project" | while IFS= read -r line; do
  event=$(echo "$line" | jq -r '.type // empty')
  case "$event" in
    "message")
      echo "$line" | jq -r '.content // empty'
      ;;
    "tool_use")
      echo "Tool: $(echo "$line" | jq -r '.tool')"
      ;;
    "result")
      echo "--- Final Result ---"
      echo "$line" | jq -r '.response'
      ;;
    "error")
      echo "Error: $(echo "$line" | jq -r '.message')" >&2
      ;;
  esac
done
```

---

## Pipeline Patterns

### Pattern 1: Automated Documentation

```
[Git Push] → [CI: Install Gemini CLI]
    → [gemini -p "Generate API docs for src/routes/"]
    → [Commit docs to gh-pages branch]
```

### Pattern 2: Security Scan

```
[Schedule: Weekly]
    → [gemini -p "Scan for security vulnerabilities"]
    → [Parse JSON output]
    → [Create GitHub Issue if issues found]
```

### Pattern 3: Code Migration

```
[Manual Trigger]
    → [gemini -p "Convert all CommonJS to ES modules in src/"]
    → [Run tests]
    → [Create PR if tests pass]
```

---

## Policy Engine

Gemini CLI တွင် fine-grained execution control အတွက် **Policy Engine** ပါဝင်ပါသည်။

- Tool execution ကို rule-based control
- Auto-approve / deny specific tools
- Environment-specific policy

အသေးစိတ်ကို [Policy Engine docs](https://geminicli.com/docs/reference/policy-engine) တွင် ကြည့်ပါ။

---

## 🎓 Learning Path Complete!

Congratulations! သင်သည် Gemini CLI learning path ကို ပြီးမြောက်ပြီ ဖြစ်ပါသည်။

### ဆက်လက်လေ့လာရန်

- **Documentation:** https://geminicli.com/docs/
- **Extension Gallery:** https://geminicli.com/extensions/browse/
- **Release Notes:** https://geminicli.com/docs/changelogs
- **Contribution Guide:** https://geminicli.com/docs/contributing
- **FAQ:** https://geminicli.com/docs/resources/faq

---

*ဤ Learning Path ကို Gemini CLI documentation (https://geminicli.com/docs/) ၏ အချက်အလက်များအပေါ် အခြေခံ၍ ရေးသားထားပါသည်။*
