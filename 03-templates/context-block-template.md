# Context Block Templates

Chat အသစ်ဖွင့်တိုင်း သို့မဟုတ် AI Agent ကို Task အသစ်ခိုင်းတိုင်း အမြန် Copy-Paste လုပ်ပြီး ဖြည့်သုံးနိုင်မယ့် Context Block Template များ ဖြစ်ပါတယ်။

---

## 1. Universal Context Block (အထွေထွေသုံး)

Prompt တိုင်းရဲ့ အစမှာ ဒီ ၄ ကြောင်းကို ဖြည့်ပေးရုံနဲ့ Context ၉၀% ပြည့်စုံပါတယ်။

```markdown
# Context
- **Project/Domain:** [ဘာ Project / ဘာလုပ်ငန်းလဲ]
- **Stack/Environment:** [သုံးနေတဲ့ Tech stack / Tools / Versions]
- **Current State:** [လက်ရှိဘာရှိပြီးပြီလဲ / ဘာပြဿနာတက်နေလဲ]
- **Target Audience/Goal:** [ဘယ်သူ့အတွက်လဲ / ဘာရလဒ်လိုချင်တာလဲ]
```

---

## 2. Debugging & Error Fixing Context (Bug ရှင်းရန်)

Error တက်တဲ့အခါ "အလုပ်မလုပ်ဘူး" လို့ မမေးဘဲ ဒီပုံစံနဲ့ ထည့်မေးပါ။

```markdown
# Context (Debugging)
- **Environment:** [e.g., Laravel 13, PHP 8.4, MySQL 8, Windows Laravel Herd]
- **Affected Files:** [e.g., @OrderController.php, @CheckoutModal.tsx]
- **Expected Behavior:** [ဖြစ်စေချင်တဲ့ ရလဒ်]
- **Actual Behavior / Exact Error:**
  [Error log သို့မဟုတ် Stack trace အပြည့်အစုံ]
- **Already Tried:** [ကိုယ်စမ်းကြည့်ပြီး မအောင်မြင်ခဲ့တဲ့ နည်းလမ်းများ]
```

---

## 3. Feature Development Context (Feature အသစ်ရေးရန်)

Feature အသစ်တစ်ခု တည်ဆောက်ဖို့ AI Agent ကို Plan ဆွဲခိုင်းတဲ့အခါ သုံးပါ။

```markdown
# Context (New Feature)
- **Project:** [Project နာမည်]
- **Existing Schema / Models:** [သက်ဆိုင်ရာ Table / Model များ]
- **Related Components / Routes:** [ချိတ်ဆက်ရမယ့် ရှိပြီးသား ဖိုင်များ]
- **User Role & Device:** [ဘယ် Role က ဘယ် Device (PC/Tablet/Mobile) မှာ သုံးမှာလဲ]
- **Business Rules:** [လိုက်နာရမယ့် လုပ်ငန်းစည်းမျဉ်းများ (ဥပမာ- Permission, License tier)]
```

---

## 4. Business & Copywriting Context (Proposal / Sales / Marketing)

Proposal, Pricing page သို့မဟုတ် Client outreach စာသားတွေ ရေးခိုင်းတဲ့အခါ သုံးပါ။

```markdown
# Context (Business)
- **Product / Service:** [ရောင်းမယ့် ဆော့ဖ်ဝဲ သို့မဟုတ် ဝန်ဆောင်မှု]
- **Target Market:** [ဒေသ / လုပ်ငန်းအမျိုးအစား (ဥပမာ- မြန်မာနိုင်ငံတွင်း စားသောက်ဆိုင်ပိုင်ရှင်များ)]
- **Customer Pain Points:** [Client တွေ လက်ရှိကြုံနေရတဲ့ အခက်အခဲများ]
- **Key Differentiators:** [ကိုယ့် Product ရဲ့ အားသာချက်များ]
- **Desired Action (CTA):** [ဖတ်ပြီးရင် Client ကို ဘာလုပ်စေချင်တာလဲ (ဥပမာ- Demo ချိန်းဖို့၊ Pro Plan ရွေးဖို့)]
```

---

[← Previous: Master Prompt Template](./master-prompt-template.md) | [Next: Senior Laravel & React System Prompt →](./system-prompt-laravel-react.md)