# 02. Context Engineering

**Context (နောက်ခံအခြေအနေ)** ဆိုတာ AI ကို မှန်းပြီးမဖြေစေဘဲ ကိုယ့်ရဲ့ လက်တွေ့အခြေအနေနဲ့ ကွက်တိကိုက်ညီတဲ့ အဖြေထွက်အောင် ပေးရတဲ့ အချက်အလက်တွေပါ။ Context ပြည့်စုံလေ၊ AI ရဲ့ အဖြေက Generic မဖြစ်ဘဲ လက်တွေ့တန်းသုံးလို့ရလေ ဖြစ်ပါတယ်။

---

## 1. Technical & Environment Context (နည်းပညာနှင့် စနစ်နောက်ခံ)

| Context အမျိုးအစား | ဘာတွေထည့်ပြောရမလဲ | ဘယ်နေရာမှာ သုံးမလဲ |
| :--- | :--- | :--- |
| **Tech Stack & Versions** | သုံးနေတဲ့ Language, Framework, DB နဲ့ Version အတိအကျ (ဥပမာ- Laravel 13, React 19, MySQL 8)။ | Deprecated ဖြစ်နေတဲ့ code တွေ မထွက်အောင် ကာကွယ်ဖို့။ |
| **System Architecture** | Monolith လား၊ Microservices လား၊ Multi-tenant လား၊ Queue/WebSocket သုံးထားလား။ | Architecture နဲ့ ကိုက်ညီတဲ့ pattern တွေ ရွေးပေးနိုင်ဖို့။ |
| **Scale & Traffic** | User ဘယ်လောက်သုံးမလဲ၊ Database row ဘယ်နှသန်းရှိလဲ၊ Concurrent request ဘယ်လောက်လဲ။ | Over-engineering မဖြစ်အောင် (သို့) Performance ခံနိုင်ရည်ရှိအောင် တွက်ချက်ဖို့။ |

---

## 2. Problem & Current State Context (လက်ရှိအခြေအနေနှင့် ပြဿနာ)

| Context အမျိုးအစား | ဘာတွေထည့်ပြောရမလဲ | ဘယ်နေရာမှာ သုံးမလဲ |
| :--- | :--- | :--- |
| **What's Already Built** | လက်ရှိ ဘာတွေရေးပြီးပြီလဲ၊ ဘယ် table/component တွေ ရှိနေပြီးသားလဲ။ | ရှိပြီးသား code နဲ့ ချိတ်ဆက်လို့ရမယ့် အဖြေထွက်ဖို့။ |
| **Exact Error / Symptom** | Error log အပြည့်အစုံ၊ ဘယ်အချိန်မှာ ဖြစ်တာလဲ၊ မျှော်မှန်းထားတဲ့ ရလဒ် vs လက်တွေ့ရလဒ်။ | Debugging လုပ်တဲ့အခါ အဖြေတန်းမိဖို့။ |
| **What You Already Tried** | ကိုယ်ဘာတွေ စမ်းကြည့်ပြီးပြီလဲ၊ ဘာကြောင့် အဆင်မပြေတာလဲ။ | AI က ကိုယ်စမ်းပြီးသား အဖြေတွေကို ထပ်မပြောမိအောင်။ |

---

## 3. Business & Domain Context (လုပ်ငန်းနယ်ပယ်နှင့် ရည်မှန်းချက်)

| Context အမျိုးအစား | ဘာတွေထည့်ပြောရမလဲ | ဘယ်နေရာမှာ သုံးမလဲ |
| :--- | :--- | :--- |
| **Industry & Workflow** | ဘာလုပ်ငန်းလဲ (ဥပမာ- စားသောက်ဆိုင် POS၊ စက်ရုံ ERP၊ သယ်ယူပို့ဆောင်ရေး) နဲ့ လုပ်ငန်းလည်ပတ်ပုံ။ | Domain logic (ဥပမာ- Accounting, Inventory, Payroll) မှန်ကန်ဖို့။ |
| **Business Goal (Why)** | ဒီအလုပ်/Feature ကို ဘာရည်ရွယ်ချက်နဲ့ လုပ်တာလဲ (ဥပမာ- အရောင်းတက်ဖို့၊ အချိန်ကုန်သက်သာဖို့)။ | Feature ဒီဇိုင်းဆွဲတဲ့အခါနဲ့ Proposal ရေးတဲ့အခါ ဦးတည်ချက်မလွဲဖို့။ |
| **Market & Location** | ဘယ်ဒေသ/ဈေးကွက်အတွက်လဲ (ဥပမာ- မြန်မာနိုင်ငံတွင်း SME များ၊ ငွေကြေးစနစ်၊ အင်တာနက်အခြေအနေ)။ | Pricing, UX နဲ့ Marketing copy တွေ လက်တွေ့ကျဖို့။ |

---

## 4. Audience & User Context (အသုံးပြုမည့်သူ / ဖတ်ရှုမည့်သူ)

| Context အမျိုးအစား | ဘာတွေထည့်ပြောရမလဲ | ဘယ်နေရာမှာ သုံးမလဲ |
| :--- | :--- | :--- |
| **Target User / Reader** | ဘယ်သူသုံးမှာလဲ (ဥပမာ- နည်းပညာမကျွမ်းတဲ့ စာရေးဝန်ထမ်း၊ စားသောက်ဆိုင်ပိုင်ရှင်၊ CTO)။ | UI/UX, Documentation နဲ့ Sales pitch တွေရဲ့ အသုံးအနှုန်းညှိဖို့။ |
| **Knowledge Level** | ဖတ်မယ့်သူက Beginner လား၊ Expert လား။ | ရှင်းပြချက်တွေ အရမ်းရှည်လွန်း/တိုလွန်း မဖြစ်အောင်။ |

---

## 5. Reference & Data Context (ကိုးကားရမည့် အချက်အလက်များ)

| Context အမျိုးအစား | ဘာတွေထည့်ပြောရမလဲ | ဘယ်နေရာမှာ သုံးမလဲ |
| :--- | :--- | :--- |
| **Existing Code / Schema** | သက်ဆိုင်ရာ Model, Migration, Controller သို့မဟုတ် JSON structure အစစ်။ | Column name နဲ့ Variable name တွေ မှားမရေးမိအောင်။ |
| **Few-Shot Examples** | ကိုယ်လိုချင်တဲ့ ပုံစံနမူနာ ၁ ခု သို့မဟုတ် ၂ ခု (Input -> Expected Output)။ | AI ကို ကိုယ့်စတိုင်နဲ့ Format အတိုင်း တိတိကျကျ လိုက်ရေးခိုင်းဖို့။ |

---

## Context အားနည်းတာ vs Context အားကောင်းတာ (ဥပမာ)

### ❌ Context အားနည်းတဲ့ မေးခွန်း
> "POS system အတွက် pricing page ရေးပေးပါ။"

### ✅ Context အားကောင်းတဲ့ မေးခွန်း
> **Business:** မြန်မာနိုင်ငံက စားသောက်ဆိုင်တွေအတွက် Cloud POS SaaS (Basic, Pro, Enterprise) ပါ။  
> **Audience:** နည်းပညာသိပ်မကျွမ်းပေမဲ့ ဝန်ထမ်းခိုးယူမှုနဲ့ စာရင်းပျောက်မှာကို စိုးရိမ်တဲ့ ဆိုင်ပိုင်ရှင်တွေပါ။  
> **Current State:** Basic မှာ QR menu နဲ့ POS ပါပြီး၊ Pro မှာ KDS နဲ့ Multi-branch ပါပါတယ်။  
> **Goal:** ဆိုင်ပိုင်ရှင်တွေ Basic ထက် Pro plan ကို ရွေးချယ်ချင်လာအောင် Pricing comparison copy ရေးပေးပါ။

---

## အသင့်ကူးသုံးနိုင်မယ့် Context Block Template

Prompt ရေးတိုင်း အောက်က ၄ ကြောင်းကို ဖြည့်ပြီး ထည့်ပေးရုံနဲ့ Context ၉၀% ပြည့်စုံပါတယ်။

```markdown
# Context
- **Project/Domain:** [ဘာ project / ဘာလုပ်ငန်းလဲ]
- **Stack/Environment:** [သုံးနေတဲ့ tech stack / tools]
- **Current State:** [လက်ရှိဘာရှိပြီးပြီလဲ / ဘာပြဿနာတက်နေလဲ]
- **Target Audience/Goal:** [ဘယ်သူ့အတွက်လဲ / ဘာရလဒ်လိုချင်တာလဲ]
```

---

[← Previous: 01. Roles Directory](./01-roles.md) | [Next: 03. Tasks & Action Verbs →](./03-tasks-action-verbs.md)