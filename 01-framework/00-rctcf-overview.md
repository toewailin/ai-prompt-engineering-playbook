# 00. R-C-T-C-F Framework Overview

AI ကို Professional ဆန်ဆန်နဲ့ အတိကျဆုံး အဖြေရအောင် မေးဖို့ဆိုရင် **Prompt Engineering** ရဲ့ အခြေခံမူ ၅ ချက် (**R-C-T-C-F Framework**) ကို စနစ်တကျ အသုံးပြုတာ အထိရောက်ဆုံး ဖြစ်ပါတယ်။

---

## အခြေခံမူ ၅ ချက်

### 1. Role (AI ကို နေရာပေးပါ)
AI ကို ဘယ်လို ပညာရှင်တစ်ယောက်အနေနဲ့ စဉ်းစားစေချင်တာလဲဆိုတာ အရင်သတ်မှတ်ပေးပါ။
* *ဥပမာ-* `"Act as a Senior Laravel & React Architect..."` သို့မဟုတ် `"You are a B2B SaaS Copywriter..."`

### 2. Context (နောက်ခံအခြေအနေ ပြောပြပါ)
ကိုယ်လုပ်နေတဲ့ Project၊ Tech stack၊ ရည်ရွယ်တဲ့ Audience နဲ့ လက်ရှိကြုံနေရတဲ့ ပြဿနာကို တိုတိုနဲ့ ရှင်းရှင်းလင်းလင်း ထည့်ပေးပါ။ AI က မှန်းပြီးဖြေရတာမျိုး မဖြစ်အောင် ကာကွယ်ပေးပါတယ်။

### 3. Task (ဘာလုပ်ပေးရမလဲ အတိအကျ ခိုင်းပါ)
"ကူညီပါဦး" လို့ ယေဘုယျမမေးဘဲ **Analyze, Refactor, Compare, Draft, Audit** စတဲ့ တိကျတဲ့ ကြိယာ (Action Verbs) တွေ သုံးပါ။

### 4. Constraints (ကန့်သတ်ချက်တွေ ထည့်ပါ)
ဘာတွေ မပါစေချင်ဘူး၊ ဘယ် Standard အတိုင်း ဖြစ်ရမယ်ဆိုတာကို ကြိုကန့်သတ်ထားပါ။
* *ဥပမာ-* "Third-party package အသစ်တွေ မသုံးဘဲ native code နဲ့ပဲ ရေးပေးပါ"၊ "စကားလုံး ၃၀၀ ထက် မကျော်ပါနဲ့"၊ "Tone က formal ဖြစ်ပြီး တိုက်ရိုက်ဆန်ပါစေ"။

### 5. Output Format (အဖြေထုတ်ပေးရမယ့် ပုံစံ)
အဖြေကို Table နဲ့ လိုချင်တာလား၊ Bullet points လား၊ JSON လား၊ Step-by-step code block လားဆိုတာ တိတိကျကျ တောင်းဆိုပါ။

---

## သာမန်မေးခွန်း vs Professional မေးခွန်း (ဥပမာ)

### ❌ သာမန်မေးခွန်း
> "Laravel မှာ database query နှေးနေလို့ ဘယ်လိုမြန်အောင်လုပ်ရမလဲ"

### ✅ Professional မေးခွန်း (R-C-T-C-F)
> **Role:** Act as a Senior Laravel & MySQL Performance Engineer.  
> **Context:** ကျွန်တော် Laravel 13 + MySQL နဲ့ Multi-branch POS system တစ်ခု ရေးနေပါတယ်။ `orders` table မှာ row ၂ သန်းကျော်ရှိပြီး daily sales report ထုတ်တဲ့အခါ 5 seconds လောက် ကြာနေပါတယ်။  
> **Task:** ဒီ query ကို 500ms အောက်ရောက်အောင် optimize လုပ်ပေးပါ။  
> **Constraints:** Caching မသုံးခင် DB indexing နဲ့ Eloquent query optimization ကို အရင်ဦးစားပေးပါ။  
> **Format:** ဖြစ်နိုင်ခြေရှိတဲ့ bottleneck တွေကို bullet points နဲ့ ပြပြီး၊ ပြင်ရမယ့် migration index code နဲ့ optimized query ကို ထုတ်ပေးပါ။

---

## ပိုကောင်းတဲ့ အဖြေရဖို့ Pro Tips ၃ ခု

1. **မေးခွန်းပြန်မေးခိုင်းပါ (Clarify First):**  
   Prompt ရဲ့ အဆုံးမှာ *"မဖြေခင် လိုအပ်တဲ့ အချက်အလက်တွေရှိရင် ငါ့ကို မေးခွန်း ၃ ခုလောက် အရင်ပြန်မေးပါ"* လို့ ထည့်ပေးရင် AI က ပိုတိကျတဲ့ အဖြေထုတ်ပေးနိုင်ပါတယ်။
2. **Step-by-step တွေးခိုင်းပါ (Chain of Thought):**  
   ရှုပ်ထွေးတဲ့ architecture သို့မဟုတ် logic တွေအတွက် *"အဖြေတန်းမထုတ်ဘဲ အဆင့်ဆင့် စဉ်းစားပြီး (Think step-by-step) ရှင်းပြပါ"* လို့ ထည့်မေးပါ။
3. **တစ်ခါတည်းနဲ့ အပြီးမတောင်းပါနဲ့ (Iterate):**  
   အဖြေထွက်လာရင် *"ဒီအပိုင်းက edge case တွေ ကျန်နေသေးတယ်၊ ပြန်စစ်ပြီး refactor လုပ်ပေးပါ"* ဆိုပြီး ပြန်ညှိ (iterate) တာက အကောင်းဆုံးရလဒ်ကို ပေးပါတယ်။

---

[← Back to README](../README.md) | [Next: 01. Roles Directory →](./01-roles.md)