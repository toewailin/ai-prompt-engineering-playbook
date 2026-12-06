# 04. Constraints & Output Formats

**Constraints (ကန့်သတ်ချက်များ)** နဲ့ **Output Format (အဖြေထုတ်ပေးရမယ့် ပုံစံ)** ဟာ AI ရဲ့ အဖြေကို ယေဘုယျမဆန်ဘဲ ကိုယ့်လုပ်ငန်းထဲမှာ **တိုက်ရိုက် Copy-Paste လုပ်သုံးနိုင်တဲ့ အဆင့်** ရောက်အောင် ထိန်းချုပ်ပေးတဲ့ အပိုင်းတွေ ဖြစ်ပါတယ်။

---

## 1. Constraints (ကန့်သတ်ချက်များ)

AI ကို "ဘာလုပ်ပါ" လို့ ခိုင်းတာထက် **"ဘာမလုပ်ပါနဲ့"** နဲ့ **"ဘယ်စံနှုန်းအတွင်းမှာပဲ နေပါ"** လို့ ဘောင်ခတ်ပေးတာက အဖြေအရည်အသွေးကို သိသိသာသာ တက်စေပါတယ်။

| ကန့်သတ်ချက် အမျိုးအစား | ဘာတွေကို ကန့်သတ်မလဲ | လက်တွေ့ဥပမာ |
| :--- | :--- | :--- |
| **Technical / Dependency** | Package အသစ်မသုံးဖို့၊ Native code ပဲသုံးဖို့၊ Version ကိုက်ဖို့။ | *"Do NOT install any new npm or composer packages; solve this using native Laravel 13 and Tailwind CSS only."* |
| **Performance / Resource** | Query အရေအတွက်၊ Memory သို့မဟုတ် Response time ကန့်သတ်ဖို့။ | *"Keep database queries under 3 per request. Avoid raw SQL unless strictly necessary."* |
| **Scope (မပါစေချင်တာ)** | မလိုအပ်တဲ့ boilerplate၊ ရှင်းလင်းချက်အရှည်ကြီးတွေ ဖြုတ်ဖို့။ | *"Do not explain basic React hooks. Skip setup instructions and focus only on the state management logic."* |
| **Accuracy / Anti-Hallucination** | မသေချာရင် မမှန်းဖို့၊ အချက်အလက်လိုရင် ပြန်မေးဖို့။ | *"If you are unsure about an API method, say so instead of guessing. Do not invent non-existent Laravel helper functions."* |
| **Tone & Length** | စကားလုံးအရေအတွက်၊ လေသံ (Formal / Direct) နဲ့ ဘာသာစကား။ | *"Keep the proposal under 400 words. Use a direct, consultative B2B tone—no marketing fluff or buzzwords."* |

---

## 2. Output Format (အဖြေထုတ်ပေးရမယ့် ပုံစံ)

AI ကို အဖြေပုံစံ မသတ်မှတ်ပေးရင် စာပိုဒ်အရှည်ကြီးတွေနဲ့ ထုတ်ပေးတတ်ပါတယ်။ ကိုယ်တကယ်သုံးမယ့် ပုံစံအတိုင်း တိတိကျကျ တောင်းဆိုပါ။

| Format အမျိုးအစား | ဘယ်နေရာမှာ သုံးမလဲ | လက်တွေ့ဥပမာ |
| :--- | :--- | :--- |
| **Code-Only / Diff Format** | Code ပြင်တဲ့အခါ ဘယ်လိုင်းပြောင်းသွားလဲ ချက်ချင်းမြင်ချင်ရင်။ | *"Return only the modified lines in git diff format (`+` / `-`) without repeating unchanged code."* |
| **Markdown Table** | နှိုင်းယှဉ်ချက်၊ Pricing tier၊ API endpoint list သို့မဟုတ် DB schema တွေအတွက်။ | *"Output as a Markdown table with columns: Endpoint, Method, Auth Required, Payload, and Expected Response."* |
| **JSON / TypeScript Interface** | Frontend/Backend contract ညှိဖို့၊ Mock data သို့မဟုတ် Config file ထုတ်ဖို့။ | *"Return a valid JSON schema only, with no introductory or closing text."* |
| **Structured Sections** | Audit, Review သို့မဟုတ် Architecture decision တွေအတွက်။ | *"Structure the answer in 3 sections: 1. Root Cause, 2. Exact Fix (Code), 3. Edge Cases to Test."* |
| **Mermaid.js Diagram** | Flow chart, Sequence diagram သို့မဟုတ် ERD ကို ပုံအဖြစ် ကြည့်ချင်ရင်။ | *"Generate a Mermaid.js ER diagram showing the relationships between branches, orders, and inventory tables."* |
| **Checklist** | Deployment, Security audit သို့မဟုတ် Launch မတိုင်ခင် စစ်ဆေးဖို့။ | *"Format the final output as a prioritized pre-launch checklist grouped by Security, Performance, and UX."* |

---

## R-C-T-C-F (၅) ချက်လုံး ပေါင်းထားတဲ့ Master Template

အလုပ်တစ်ခုခုအတွက် Prompt ရေးတိုင်း အောက်က Template ကို ကူးပြီး ကွက်လပ်ဖြည့်သုံးနိုင်ပါတယ်။

```markdown
# Role
Act as a [Seniority + Domain Expert].

# Context
- **Project:** [ဘာ project / ဘာလုပ်ငန်းလဲ]
- **Stack:** [သုံးနေတဲ့ tech stack / tools]
- **Current State:** [လက်ရှိအခြေအနေ / ကြုံနေရတဲ့ ပြဿနာ]

# Task
[Action Verb: Audit / Refactor / Design / Draft] the [Target] to achieve [Specific Goal].

# Constraints
- [မလုပ်စေချင်တာ / Package / Performance ကန့်သတ်ချက်]
- [Tone / Length / Language ကန့်သတ်ချက်]
- If any critical detail is missing, ask 2–3 clarifying questions first.

# Output Format
Provide the response as [Table / Code-only / 3-step breakdown / JSON].
```

---

[← Previous: 03. Tasks & Action Verbs](./03-tasks-action-verbs.md) | [Next: Plan-First Agent Workflow →](../02-agent-workflow/01-plan-first-workflow.md)