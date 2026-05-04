# Module 03: File Management & Code Tasks 🟢 Beginner

---

## File Management

Gemini CLI သည် local file များကို read/write/edit လုပ်နိုင်ပါသည်။

### File Read

```
> Read the contents of package.json
```

Gemini CLI သည် file ကို ဖတ်ပြီး content ကို ပြပေးပါမည်။

### File Analysis

```
> Analyze the code in src/utils.js and explain what each function does
```

### Multiple File Comparison

```
> Compare the differences between config.dev.json and config.prod.json
```

### Directory Exploration

```
> List all TypeScript files in the src directory and describe the project structure
```

---

## Code Generation

### Function Generation

```
> Write a Python function that validates email addresses using regex
```

### Test Generation

```
> Write unit tests for the UserService class in src/services/user.ts
```

### Boilerplate Generation

```
> Create a REST API endpoint for user CRUD operations using Express.js
```

### Code Conversion

```
> Convert the JavaScript utility functions in utils.js to TypeScript
```

---

## Code Refactoring

### Style Improvement

```
> Refactor the code in src/auth.js to use async/await instead of callbacks
```

### Performance Optimization

```
> Optimize the database query in src/queries/users.sql for better performance
```

### Code Cleanup

```
> Remove unused imports and dead code from src/components/
```

---

## Image-Based Tasks

Gemini CLI သည် image file များကိုလည်း process လုပ်နိုင်ပါသည်။

### Image Renaming

```
> Rename the photos in my "photos" directory based on their contents
```

Gemini CLI သည် image တစ်ခုချင်းစီ၏ content ကို ခွဲခြမ်းပြီး အမည်ပြောင်းပေးပါမည်:

```
photos/photo1.png    → photos/yellow_flowers.png
photos/photo2.png    → photos/antique_dresser.png
photos/photo3.png    → photos/green_android_robot.png
```

---

## Data Processing

### CSV Merge

```
> Combine Revenue-2023.csv and Revenue-2024.csv into a single file with each year as a different column
```

### Data Transformation

```
> Convert the JSON data in users.json to a CSV format
```

### Report Generation

```
> Read sales-data.csv and create a summary report with monthly totals
```

---

## Remote Code Analysis

### Clone & Analyze

```
> Clone the 'chalk' repository from https://github.com/chalk/chalk, read its key source files, and explain how it works
```

Gemini CLI သည်:
1. `git clone` run ပြီး repo ကို download လုပ်ပါမည်
2. Important source file များကို ရှာပါမည်
3. Code ကို analyze လုပ်ပြီး explanation ပေးပါမည်

---

## Documentation Generation

### README Generation

```
> Generate a comprehensive README.md for this project based on the source code
```

### API Documentation

```
> Create API documentation for the REST endpoints in src/routes/
```

### Code Comments

```
> Add JSDoc comments to all functions in src/utils.js
```

---

## 💡 Best Practice — File & Code Tasks

1. **ရှင်းလင်းသော prompt ရေးပါ** — ဘာလုပ်ချင်တယ်ဆိုတာ တိတိကျကျ ပြောပါ
2. **File path ကို တိတိကျကျ ပြောပါ** — `src/components/Button.tsx` ဟု specific ပြောပါ
3. **Context ပေးပါ** — ဘယ် language, framework, style ကို သုံးချင်တယ် ပြောပါ
4. **Permission ကို ဂရုစိုက်ပါ** — File write permission ကို review လုပ်ပါ
5. **Test ပါ** — Generated code ကို test run ပါ

---

**နောက် module:** [04 - Context & Memory (GEMINI.md) →](./04-context-memory.md)
