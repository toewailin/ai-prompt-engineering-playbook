# Case Study: MenuPro — Architecture Blueprint

**MenuPro** အတွက် ရေရှည်တည်ငြိမ်ပြီး Local LAN ရော VPS မှာပါ ကုန်ကျစရိတ်အနည်းဆုံးနဲ့ အမြန်ဆုံး Run နိုင်မယ့် Architecture ၄ ပိုင်းလုံးကို Production-ready ပုံစံနဲ့ စုစည်းထားပါတယ်။

---

## 1. License & Feature-Gating Architecture (Offline-First & Tamper-Proof)

Local LAN (အင်တာနက်မရှိတဲ့ဆိုင်) ရော VPS မှာပါ အလုပ်လုပ်ဖို့ **Asymmetric Cryptography (Ed25519 / Sodium)** သုံးတဲ့ Offline-First License စနစ်က အကောင်းဆုံးနဲ့ Server စရိတ်အသက်သာဆုံးပါ။

### How It Works
1. **Super Admin (Software Owner):** Private Key ကို ကိုယ့်ဆီမှာပဲ သိမ်းထားပြီး License Generator (CLI သို့မဟုတ် သီးသန့် Web Tool) ကနေ License Key ထုတ်ပေးမယ်။
2. **MenuPro App (Client):** App ထဲမှာ **Public Key** တစ်ခုတည်းပဲ ထည့်ထားမယ်။ Client ဘက်က License Key ကို ကိုယ်တိုင်ပြင်လို့မရသလို၊ အင်တာနက်မရှိလည်း Verify လုပ်နိုင်မယ်။
3. **Binding:** VPS ဆိုရင် `domain` နဲ့ ချိတ်မယ်၊ Local LAN ဆိုရင် Server ရဲ့ `machine_id` (Hardware UUID) နဲ့ ချိတ်မယ်။

### License Payload Structure (Signed & Base64 Encoded)
```json
{
  "license_id": "MP-2026-0042",
  "owner_name": "Shwe Padauk Restaurant Group",
  "tier": "pro",
  "deployment": "lan",
  "binding": "a3f5c8e9-machine-uuid-or-domain",
  "max_branches": 3,
  "features": ["pos", "qr_menu", "kds", "reverb_alerts", "inventory", "pnl"],
  "expires_at": "2027-12-31"
}
```

### Feature-Gating Enforcement (Backend + Frontend)
* **Backend (`LicenseService` + Middleware):** `LicenseService` က License ကို Verify လုပ်ပြီး Redis (သို့မဟုတ် File cache) မှာ ၁၂ နာရီ Cache ထားမယ်။ Route တွေမှာ `->middleware('feature:kds')` နဲ့ Branch အသစ်ဆောက်တဲ့အခါ `BranchLimitMiddleware` နဲ့ တားမယ်။
* **Frontend (Inertia Shared Props):** `HandleInertiaRequests.php` ကနေ `license: { tier, features, max_branches }` ကို share ပေးထားမယ်။ React ဘက်မှာ `useLicense().can('kds')` နဲ့ Pro/Enterprise menu တွေကို Lock Icon ပြထားမယ် (Upsell လုပ်ဖို့ပါ အဆင်ပြေတယ်)။

---

## 2. Core Database Schema & Indexing Strategy (Millions-of-Rows Ready)

Data သန်းချီများလာရင်တောင် Performance မကျဖို့ **Composite Indexes (Leftmost Prefix Rule)** နဲ့ **Pre-aggregated Summary Table (`daily_summaries`)** ကို အဓိကထား ဒီဇိုင်းဆွဲထားပါတယ်။ မြန်မာကျပ်ငွေ (MMK) ဂဏန်းကြီးတွေအတွက် `DECIMAL(15,2)` သို့မဟုတ် `BIGINT` ကိုပဲ သုံးပါ။

| Table | Key Columns | Critical Composite Indexes | Purpose & Performance Note |
| :--- | :--- | :--- | :--- |
| `branches` | `id`, `name`, `code`, `is_active` | `(is_active)` | Multi-branch scope အားလုံးရဲ့ root table။ |
| `users` | `id`, `branch_id` (nullable for Owner), `email`, `pin_code` | `(branch_id, email)` | Cashier/Waiter တွေ Tablet/POS မှာ မြန်မြန် switch လုပ်ဖို့ `pin_code` ထည့်ထားမယ်။ |
| `dining_tables` | `id`, `branch_id`, `zone_id`, `name`, `qr_token`, `status` | `(branch_id, status)`, `UNIQUE(qr_token)` | Floor plan နဲ့ Customer QR ordering အတွက်။ |
| `orders` | `id`, `branch_id`, `table_id`, `order_no`, `status`, `business_date`, `subtotal`, `tax`, `discount`, `net_total` | `(branch_id, business_date, status)`, `(branch_id, created_at)` | Row အများဆုံးဖြစ်မယ့် table။ `business_date` ကို သီးသန့် column ထားမှ `DATE(created_at)` မသုံးဘဲ Index မိမယ်။ |
| `order_items` | `id`, `order_id`, `menu_item_id`, `qty`, `unit_price`, `cost_price`, `kds_status` | `(order_id, kds_status)` | `cost_price` ကို order မှာတဲ့အချိန်က ဈေးအတိုင်း snapshot သိမ်းထားမှ နောက်ပိုင်း P&L တွက်ရင် မမှားမှာ။ |
| `payments` | `id`, `branch_id`, `order_id`, `method` (cash, kpay, wave), `amount`, `paid_at` | `(branch_id, paid_at, method)` | Cashier shift closing နဲ့ ငွေကိုက်စစ်ဖို့။ |
| `expenses` | `id`, `branch_id`, `category_id`, `amount`, `expense_date` | `(branch_id, expense_date)` | ဆိုင်အသုံးစရိတ်များ (P&L အတွက်)။ |
| `daily_summaries` | `id`, `branch_id`, `business_date`, `total_sales`, `total_cogs`, `total_expenses`, `net_profit`, `order_count` | `UNIQUE(branch_id, business_date)` | **Key Performance Secret:** Owner က Mobile ကနေ P&L နဲ့ Net Total ကြည့်တဲ့အခါ `orders` row သန်းချီကို `SUM()` မလုပ်ဘဲ ဒီ table ကနေ 5ms အတွင်း တန်းဆွဲပြမယ်။ |

---

## 3. Reusable Pagination & Data Table Pattern (10, 15, 30, 50, 100)

System တစ်ခုလုံးမှာ Pagination က တစ်ပုံစံတည်းဖြစ်ပြီး Row အရေအတွက် ရွေးလို့ရဖို့ Backend Trait တစ်ခုနဲ့ Frontend Component တစ်ခုတည်းကို ဘုံသုံးပါမယ်။

### A. Laravel Backend (`App\Traits\HasStandardPagination`)
```php
<?php

namespace App\Traits;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Http\Request;
use Illuminate\Pagination\LengthAwarePaginator;

trait HasStandardPagination
{
    protected array $allowedPerPage = [10, 15, 30, 50, 100];

    public function paginateQuery(Builder $query, Request $request, int $default = 15): LengthAwarePaginator
    {
        $perPage = (int) $request->integer('per_page', $default);

        if (! in_array($perPage, $this->allowedPerPage, true)) {
            $perPage = $default;
        }

        return $query->paginate($perPage)->withQueryString();
    }
}
```
* **Controller Usage:** `$orders = $this->paginateQuery(Order::query()->select(['id', 'order_no', 'net_total', 'status', 'created_at'])->where('branch_id', $branchId)->latest('id'), $request);`
* *Performance Note:* Column အကုန်မဆွဲဘဲ `select([...])` နဲ့ လိုတာပဲဆွဲပါ။ `latest('id')` က `created_at` ထက် Primary Key Index မိလို့ ပိုမြန်ပါတယ်။

### B. React + TypeScript + shadcn/ui (`DataTablePagination.tsx`)
```tsx
import { router } from '@inertiajs/react';
import { Button } from '@/components/ui/button';
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select';
import { ChevronLeft, ChevronRight } from 'lucide-react';

export interface PaginatedResponse<T> {
  data: T[];
  current_page: number;
  last_page: number;
  per_page: number;
  total: number;
  from: number | null;
  to: number | null;
  prev_page_url: string | null;
  next_page_url: string | null;
}

const PER_PAGE_OPTIONS = [10, 15, 30, 50, 100] as const;

export function DataTablePagination<T>({ meta }: { meta: PaginatedResponse<T> }) {
  const handlePerPageChange = (value: string) => {
    const url = new URL(window.location.href);
    url.searchParams.set('per_page', value);
    url.searchParams.set('page', '1'); // Reset to page 1 on size change

    router.get(url.toString(), {}, {
      preserveState: true,
      preserveScroll: true,
      replace: true,
    });
  };

  const navigate = (url: string | null) => {
    if (!url) return;
    router.get(url, {}, { preserveState: true, preserveScroll: true });
  };

  return (
    <div className="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between py-3 border-t text-sm text-muted-foreground">
      <div>
        Showing <span className="font-medium text-foreground">{meta.from ?? 0}</span> to{' '}
        <span className="font-medium text-foreground">{meta.to ?? 0}</span> of{' '}
        <span className="font-medium text-foreground">{meta.total}</span> entries
      </div>

      <div className="flex items-center gap-4">
        <div className="flex items-center gap-2">
          <span className="text-xs">Rows</span>
          <Select onValueChange="{handlePerPageChange}" value="{String(meta.per_page)}">
            <SelectTrigger className="h-8 w-[72px]">
              <SelectValue/>
            </SelectTrigger>
            <SelectContent>
              {PER_PAGE_OPTIONS.map((size) => (
                <SelectItem key="{size}" value="{String(size)}">
                  {size}
                </SelectItem>
              ))}
            </SelectContent>
          </Select>
        </div>

        <div className="flex items-center gap-1">
          <Button className="h-8 w-8" disabled="{!meta.prev_page_url}" onClick="{()" size="icon" variant="outline"> navigate(meta.prev_page_url)}
          >
            <ChevronLeft className="h-4 w-4"/>
          </Button>
          <span className="px-2 text-xs font-medium text-foreground">
            {meta.current_page} / {meta.last_page}
          </span>
          <Button className="h-8 w-8" disabled="{!meta.next_page_url}" onClick="{()" size="icon" variant="outline"> navigate(meta.next_page_url)}
          >
            <ChevronRight className="h-4 w-4"/>
          </Button>
        </div>
      </div>
    </div>
  );
}
```

---

## 4. Recommended Development Roadmap (Prioritized Build Order)

အချိန်တိုအတွင်း Basic Tier ကို စရောင်းနိုင်ပြီး Pro/Enterprise ကို အဆင့်လိုက် ချဲ့သွားနိုင်မယ့် အစီအစဉ်ပါ။

1. **Phase 1: Core Foundation & Security (Week 1–2)**
   * Laravel 13 + Inertia + React + shadcn/ui monochrome Bento layout setup.
   * Fortify Auth + Spatie RBAC (`Super Admin`, `Owner`, `Manager`, `Cashier`, `Waiter`, `Kitchen`).
   * **License Key Engine** (Ed25519 verification + Feature Middleware) & Multi-branch global scope.
   * Reusable `DataTable` + `DataTablePagination` (10, 15, 30, 50, 100).
2. **Phase 2: Basic Tier MVP — Sellable Product (Week 3–4)**
   * Menu & Category management (with cost price tracking).
   * Table & Floor Plan setup + Customer QR Self-Ordering (Mobile-first).
   * Waiter Tablet Order UI (fast tap, modifiers, Myanmar-style table transfer/merge).
   * Cashier POS Screen (split bill, Cash/KPay/WavePay, thermal receipt printing).
3. **Phase 3: Pro Tier — Smart Shop & Real-time (Week 5–6)**
   * Laravel Reverb WebSockets: Kitchen Display System (KDS) + Audio Alerts.
   * `daily_summaries` automated rollup job + Owner Mobile P&L / Net Total Dashboard.
   * Basic Stock/Inventory deduction & Low-stock alerts.
4. **Phase 4: Enterprise Tier & Scale (Week 7–8)**
   * Multi-branch Consolidated Owner Dashboard (Branch-by-Branch comparison).
   * Expense tracking, Staff Shifts, HR/Payroll, and Double-Entry Accounting module.
   * Automated Local LAN backup script & VPS zero-downtime deployment script.

---

[← Previous: MenuPro Master Prompt](./01-master-prompt.md) | [Next: Antigravity Workspace Rules (`rules.md`) →](./rules.md)