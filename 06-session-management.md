# Module 06: Session Management 🟡 Intermediate

---

## Session ဆိုတာ ဘာလဲ?

**Session** သည် Gemini CLI conversation တစ်ခု၏ history ဖြစ်ပါသည်။ Session ကို save/restore လုပ်နိုင်ပြီး နောက်ပိုင်းတွင် continue လုပ်နိုင်ပါသည်။

---

## Session Resume

### Latest Session Continue

```bash
gemini -r "latest"
```

နောက်ဆုံး session ကို ပြန်ဖွင့်ပြီး continue လုပ်ပါသည်။

### Latest Session + New Prompt

```bash
gemini -r "latest" "Check for type errors in the new code"
```

### Session ID ဖြင့် Resume

```bash
gemini -r "abc123" "Continue the refactoring"
```

---

## Session Listing

```bash
gemini --list-sessions
```

လက်ရှိ project အတွက် available session များကို list ပြပေးပါသည်။

---

## Session Deletion

```bash
gemini --delete-session 3
```

Session index number ဖြင့် session ဖျက်ခြင်း။

---

## Checkpointing

Gemini CLI သည် **automatic session snapshot** များ ယူပေးပါသည်။

### Checkpoint Feature များ

| Feature | ရှင်းလင်းချက် |
|---------|----------------|
| **Auto Snapshot** | Session state ကို automatically save |
| **Restore** | Previous state သို့ ပြန်သွားနိုင်ခြင်း |
| **Safety Net** | Destructive operation မတိုင်ခင် snapshot |

---

## Rewind

**Rewind** feature သည် conversation history ကို previous point သို့ ပြန်သွားနိုင်ပါသည်။

### Rewind အသုံးပြုပုံ

```
/rewind
```

ဤ command သည် session ကို previous state သို့ ပြန်ပို့ပေးပါသည်။

### Rewind Use Cases

- မတော်တဆ file modify မိသောအခါ
- Wrong direction သွားမိသောအခါ
- Previous decision ကို ပြန်ပြင်လိုသောအခါ

---

## Task Planning (Todos)

Gemini CLI တွင် complex workflow များအတွက် **todo system** ပါဝင်ပါသည်။

### Todo Feature

```
> Create a todo list for implementing user authentication
```

Gemini CLI သည် task များကို breakdown လုပ်ပြီး todo list ဖန်တီးပေးပါမည်:

```
☐ Set up JWT token generation
☐ Create login endpoint
☐ Create registration endpoint
☐ Add password hashing middleware
☐ Write unit tests for auth module
☐ Update API documentation
```

### Todo အသုံးပြုပုံ

- Complex feature implementation
- Multi-step refactoring
- Project setup workflow
- Bug investigation and fixing

---

## Token Usage & Quota

### Check Usage

```
/stats
```

ဤ command သည်:
- Current session token usage
- Overall quota information
- Per-model usage breakdown

ကို ပြပေးပါသည်။

### Token Caching

Gemini CLI သည် **token caching** feature ဖြင့် repeated context များအတွက် token ကို cache လုပ်ပေးပါသည်။

- ထပ်ခါတလဲလဲ context ပို့စရာ မလိုပါ
- API cost သက်သာပါသည်
- Response time ပိုမြန်ပါသည်

---

## Session Best Practice

1. **Session resume သုံးပါ** — Long-running task များအတွက် session ကို resume လုပ်ပါ
2. **Checkpoint အပေါ် မှီခိုပါ** — Destructive operation မတိုင်ခင် auto-checkpoint ကို ယုံကြည်ပါ
3. **Quota စောင့်ကြည့်ပါ** — `/stats` ဖြင့် token usage ကို ပုံမှန်စစ်ပါ
4. **Todo သုံးပါ** — Complex task များကို track လုပ်ပါ
5. **Rewind ကို သိထားပါ** — မှားသွားပါက ပြန်ပြင်နိုင်ပါသည်

---

**နောက် module:** [07 - Extensions & Agent Skills →](./07-extensions-skills.md)
