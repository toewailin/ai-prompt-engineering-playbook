# Master Prompt Template (R-C-T-C-F)

Chat အသစ်ဖွင့်တိုင်း သို့မဟုတ် Task အကြီးတစ်ခု စတင်တိုင်း Copy-Paste လုပ်ပြီး ကွက်လပ်ဖြည့်သုံးနိုင်မယ့် Universal Prompt Template ဖြစ်ပါတယ်။

---

## Reusable Template

```markdown
# Role
Act as a [Seniority + Domain Expert, e.g., Principal Laravel & React Architect].

# Context
- **Project / Domain:** [Project နာမည်နှင့် လုပ်ငန်းနယ်ပယ်]
- **Tech Stack / Environment:** [သုံးနေတဲ့ Framework, DB, Tools နှင့် Version များ]
- **Current State / Problem:** [လက်ရှိပြီးစီးနေတဲ့ အခြေအနေ သို့မဟုတ် ကြုံနေရတဲ့ ပြဿနာ]
- **Target Audience / Goal:** [အသုံးပြုမည့်သူနှင့် ရချင်တဲ့ ရလဒ်]

# Task
[Action Verb: Audit / Refactor / Design / Implement / Draft] the [Target: Code / Schema / Document] to achieve [Specific Measurable Goal].

# Constraints
- [Technical / Dependency constraint: e.g., Do NOT install new packages]
- [Performance / Security constraint: e.g., Avoid N+1 queries, enforce RBAC]
- [Tone / Length / Language constraint: e.g., Code in English, explanations in concise Burmese]
- If any critical detail is missing or ambiguous, ask 2–3 concise clarifying questions before generating the final output.

# Output Format
Structure the response as:
1. [Section 1, e.g., Root Cause / Architecture Overview]
2. [Section 2, e.g., Complete Production-Ready Code]
3. [Section 3, e.g., Edge Cases & Verification Steps]
```

---

## Quick Usage Checklist
- [ ] **Role** မှာ Seniority + Domain တိတိကျကျ ထည့်ပြီးပြီလား။
- [ ] **Context** မှာ Stack version နဲ့ လက်ရှိအခြေအနေ ပြည့်စုံရဲ့လား။
- [ ] **Task** မှာ ယေဘုယျစကားလုံးအစား တိကျတဲ့ Action Verb သုံးထားလား။
- [ ] **Constraints** မှာ မလုပ်စေချင်တာတွေကို ကန့်သတ်ပြီးပြီလား။
- [ ] **Output Format** မှာ ကိုယ်လိုချင်တဲ့ ပုံစံ (Table / Code / Diff / Checklist) သတ်မှတ်ပြီးပြီလား။

---

[← Previous: Plan-First Agent Workflow](../02-agent-workflow/01-plan-first-workflow.md) | [Next: Context Block Template →](./context-block-template.md)