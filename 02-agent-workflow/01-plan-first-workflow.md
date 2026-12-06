# Plan-First Development Guide (AI Agent IDE Workflow)

**Antigravity** လို AI Agent IDE တွေနဲ့ တွဲသုံးတဲ့အခါ သာမန် Chat AI တွေနဲ့ မတူဘဲ Agent က ကိုယ့် Project ထဲက ဖိုင်တွေကို ကိုယ်တိုင်ဖတ်၊ Plan ဆွဲ၊ ဖိုင်တွေပြင်ပြီး Terminal command တွေပါ Run ပေးနိုင်ပါတယ်။

ဒါကြောင့် **R-C-T-C-F Framework** ကို Agent Workflow နဲ့ ပေါင်းစပ်တဲ့အခါ **အဆင့် ၁ ခုချင်းစီကို ခွဲပြီး ထိန်းချုပ် (Human-in-the-Loop)** ဖို့ လိုအပ်ပါတယ်။

---

## အဆင့် ၀။ Workspace Rules ကြိုတင်သတ်မှတ်ခြင်း (တစ်ခါပဲ လုပ်ရမယ်)

Prompt ရေးတိုင်း Role, Stack နဲ့ Constraints တွေကို ထပ်ခါတလဲလဲ မရိုက်ရအောင် Agent IDE ရဲ့ **Workspace Rules** (သို့မဟုတ် Project root ထဲက `rules.md`) မှာ **Role + Context + Constraints** တွေကို အသေထည့်ထားလိုက်ပါ။

* **ထည့်ထားရမယ့် အဓိက Rule:**
  > *"Always create a step-by-step Implementation Plan and wait for my explicit confirmation before creating or modifying any files."*

*(ဒီတစ်ကြောင်း ထည့်ထားရင် Agent က ကိုယ်မခိုင်းဘဲ ဖိုင်တွေကို လျှောက်မပြင်တော့ပါဘူး။)*

---

## အဆင့် ၁။ Feature တစ်ခုချင်းစီအတွက် Plan တောင်းခြင်း (Planning Mode)

Project တစ်ခုလုံးကို တစ်ခါတည်း မခိုင်းပါနဲ့။ **Feature သေးသေး ၁ ခုချင်းစီ** ကိုပဲ **Task + Constraints + Format** နဲ့ Plan အရင်ထုတ်ခိုင်းပါ။

* **Prompt ဥပမာ:**
  > **Task:** MenuPro ရဲ့ Phase 1 အတွက် `Ed25519 LicenseService` နဲ့ `FeatureMiddleware` ကို တည်ဆောက်ချင်ပါတယ်။  
  > **Constraints:** PHP native Sodium extension ကိုပဲ သုံးပါ။ Third-party package မထည့်ပါနဲ့။  
  > **Output:** Code မရေးသေးဘဲ ပြင်မယ့်/အသစ်ဆောက်မယ့် ဖိုင်စာရင်း၊ Class structure နဲ့ Logic flow ကို **Implementation Plan** အရင်ထုတ်ပြပါ။

---

## အဆင့် ၂။ Plan ကို စစ်ဆေးပြီး Confirm လုပ်ခြင်း (Review & Gatekeeping)

Agent က Plan ထုတ်ပေးလာတဲ့အခါ Senior Developer တစ်ယောက်အနေနဲ့ အောက်ပါ ၄ ချက်ကို အရင်စစ်ပါ-

1. **Architecture:** ကိုယ်လိုချင်တဲ့ Action/Service pattern နဲ့ ကိုက်ရဲ့လား။
2. **Performance:** DB Index တွေ၊ Eager loading တွေ ပါရဲ့လား။
3. **UI/UX:** `shadcn/ui` default monochrome style နဲ့ 10/15/30/50/100 pagination rule ကို လိုက်နာထားလား။
4. **Scope:** မလိုအပ်တဲ့ ဖိုင်တွေကို သွားထိထားသေးလား။

* **ပြင်စရာရှိရင်:**
  > *"Plan ထဲက `LicenseService` မှာ Cache TTL ကို 12 hours ထားပေးပါ၊ ပြီးရင် Local LAN အတွက် `machine_id` စစ်တဲ့ logic ပါ ထည့်ပြီး Plan ကို update လုပ်ပေးပါ။"*
* **အားလုံးအဆင်ပြေရင်:**
  > *"Plan ကို Confirm လုပ်ပါတယ်။ အခု Step 1 နဲ့ Step 2 ကိုပဲ အရင် Implement လုပ်ပါ။"*

---

## အဆင့် ၃။ အဆင့်လိုက် Implement လုပ်ခိုင်းခြင်း (Atomic Execution)

Plan တစ်ခုလုံးကို တစ်ခါတည်း အပြီးမခိုင်းဘဲ ၂ ပိုင်း သို့မဟုတ် ၃ ပိုင်း ခွဲခိုင်းတာက Bug အနည်းဆုံး ဖြစ်စေပါတယ်။

* **ဥပမာ:** Backend (Migration + Service + Middleware) ကို အရင်ရေးခိုင်း → စစ်ဆေး → ပြီးမှ Frontend (Inertia + React + shadcn/ui) ကို ဆက်ရေးခိုင်းပါ။

---

## အဆင့် ၄။ Verify & Test လုပ်ခိုင်းခြင်း (Verification)

Code ရေးပြီးတာနဲ့ ကိုယ်တိုင် Browser ဖွင့်မစစ်ခင် Agent ကို Terminal ကနေ အရင်စစ်ခိုင်းပါ။

* **Prompt ဥပမာ:**
  > *"အခုရေးလိုက်တဲ့ `LicenseService` အတွက် Feature Test ရေးပြီး `php artisan test` run ပြပါ။ TypeScript error ရှိမရှိ `bun run build` နဲ့ပါ စစ်ပေးပါ။"*

Agent က Test ကျရင် Error log ကို ကိုယ်တိုင်ဖတ်ပြီး ပြန်ပြင်ပေးပါလိမ့်မယ်။ ပြီးမှ ကိုယ်တိုင် Laravel Herd မှာ ဖွင့်စစ်ပါ။

---

## အဆင့် ၅။ Git Commit လုပ်ပြီး Context အသစ်စခြင်း (Checkpoint & Reset)

Feature တစ်ခု အောင်မြင်စွာ အလုပ်လုပ်ပြီဆိုတာနဲ့-

1. **Git Commit ချက်ချင်းလုပ်ပါ:** နောက် Feature မှာ Agent က မှားပြင်မိရင် အလွယ်တကူ `git checkout` ပြန်ခေါ်နိုင်ဖို့ပါ။
2. **Chat / Agent Thread အသစ်ဖွင့်ပါ:** Thread တစ်ခုတည်းမှာ Feature ၅ ခုလောက် ဆက်တိုက်ခိုင်းရင် Context ရှုပ်ပြီး Agent က ဉာဏ်ထိုင်းလာတတ်ပါတယ်။ **1 Feature = 1 Fresh Thread** ပုံစံနဲ့ သွားပါ။

---

## Agent နဲ့ တွဲသုံးတဲ့အခါ မှတ်ထားရမယ့် ရွှေစည်းမျဉ်း ၃ ခု

1. **Plan နဲ့ Code ကို အမြဲခွဲပါ:** Plan မကြည့်ဘဲ "ရေးလိုက်တော့" လို့ ဘယ်တော့မှ မခိုင်းပါနဲ့။
2. **File တွေကို တိတိကျကျ ညွှန်းပါ:** `@OrdersController.php`၊ `@DataTablePagination.tsx` စသဖြင့် သက်ဆိုင်ရာ ဖိုင်ကို Mention ခေါ်ပြီးခိုင်းရင် Agent က မှန်းစရာမလိုဘဲ တန်းမှန်ပါတယ်။
3. **Error တက်ရင် Log အပြည့်အစုံပေးပါ:** "အလုပ်မလုပ်ဘူး" လို့ မပြောဘဲ Laravel log သို့မဟုတ် Browser console error ကို ကူးထည့်ပြီး *"Diagnose the root cause first before fixing"* လို့ ခိုင်းပါ။

---

[← Previous: 04. Constraints & Output Formats](../01-framework/04-constraints-and-formats.md) | [Next: Master Prompt Template →](../03-templates/master-prompt-template.md)