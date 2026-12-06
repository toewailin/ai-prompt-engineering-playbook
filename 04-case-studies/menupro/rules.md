# MenuPro — Antigravity Workspace Rules

## 1. Mandatory Plan-First Workflow (STRICT)
1. **Plan Before Code:** Never create, modify, or delete any files without first presenting a clear, step-by-step **Implementation Plan** (listing affected files, class/component structures, DB changes, and logic flow).
2. **Wait for Confirmation:** Always pause and wait for explicit user approval (e.g., "Confirm", "Proceed") before executing any file edits or terminal commands.
3. **Atomic Execution:** Implement approved plans in small, logical batches (e.g., Backend first, then Frontend). Do not touch unrelated files outside the agreed scope.
4. **Diagnose Before Fixing:** When debugging errors, identify and explain the root cause first before proposing or applying a fix.
5. **Verify After Coding:** After implementation, run relevant verification commands (`php artisan test`, `bun run build`, or TypeScript type-checks) to confirm zero regressions.

---

## 2. Project Overview & Domain Context
- **Product:** MenuPro — Smart Restaurant Management & POS SaaS tailored for the **Myanmar market**.
- **Deployment:** Must run reliably and at low cost on both **Local LAN** (offline-capable) and **VPS with custom domain**.
- **Ownership & Tiers:** Single Owner operating single or multiple branches. Branch limits and feature access are governed by Super Admin-issued **License Keys** across **Basic, Pro, and Enterprise** tiers.
- **Core Operational Goals:**
  - **Super Admin:** Full global control over licenses, feature flags, and system settings.
  - **Owner (PC / Mobile):** Instant P&L, Net Total Money visibility, reduced manager workload, and lower staffing overhead.
  - **Cashier (PC / Laptop):** Fast, error-free billing, split bills, and Myanmar payment methods (Cash, KPay, WavePay).
  - **Waiters (Tablets):** Rapid order entry, modifiers, and table transfer/merge.
  - **Customers (Mobile):** Frictionless QR self-ordering and payment flow.

---

## 3. Core Tech Stack & Tooling
- **Backend:** Laravel 13 (PHP), MySQL, Redis, Laravel Fortify (Auth), Spatie Roles & Permissions (RBAC), Laravel Reverb (WebSockets).
- **Frontend:** Inertia.js, React (18/19), TypeScript, Tailwind CSS, shadcn/ui (Radix UI).
- **Runtime & Build:** Bun, Vite (Local development on Windows via Laravel Herd).
- **Zero-Bloat Policy:** Do NOT install new Composer or npm/Bun packages unless explicitly approved. Solve requirements using native Laravel, PHP extensions (e.g., Sodium), React, and existing stack tools.

---

## 4. Architecture & Performance Standards
- **Modular Code:** Keep controllers thin. Place business logic in `App\Actions` or `App\Services`, validation in `FormRequest` classes, and authorization in `Policies`.
- **Millions-of-Rows Scalability:**
  - Always prevent N+1 queries using eager loading (`with()`).
  - Explicitly specify `select([...])` columns on heavy queries; avoid `SELECT *`.
  - Add proper composite MySQL indexes (following the Leftmost Prefix Rule) on `branch_id`, `business_date`, and `status`.
  - Use `DECIMAL(15,2)` or `BIGINT` for MMK currency values.
  - Use pre-aggregated `daily_summaries` for Owner P&L and dashboard totals instead of running live `SUM()` queries over millions of `orders` rows.
  - Snapshot `cost_price` on `order_items` at order creation time to preserve historical P&L accuracy.

---

## 5. Global Reusable Pagination Standard
- **Uniform Pattern:** Every data table and paginated list in MenuPro MUST use the shared `HasStandardPagination` backend trait and `DataTablePagination.tsx` frontend component.
- **Selectable Row Sizes:** Always support exactly `[10, 15, 30, 50, 100]` rows per page (default `15`), preserving query strings and resetting to `page=1` when `per_page` changes.
- **Ordering:** Default to `latest('id')` rather than `latest('created_at')` for faster primary-key index scans.

---

## 6. UI/UX & Responsive Design Rules
- **Design System:** Use default `shadcn/ui` and `Radix UI` components with a clean, compact, monochrome aesthetic. Use **Bento grids** for dashboards and operational summaries.
- **Visual Consistency:** Maintain strict, uniform padding, margins, and typography hierarchy suitable for high-density POS and admin screens.
- **Device Responsiveness:** Ensure every view adapts cleanly across Mobile (Customers & Owner monitoring), Tablet (Waiters), and Laptop/PC (Cashier & Admin).

---

## 7. Security, Licensing & Multi-Branch Rules
- **Offline-First Licensing:** Enforce tier/feature access via `Ed25519` (PHP Sodium) signed license keys cached in Redis/file cache, validated via `LicenseService` and route middleware (`feature:*`, `branch.limit`).
- **Branch Isolation:** Always scope branch-level queries by `branch_id` to prevent cross-branch data leaks.
- **Auth & Roles:** Enforce Spatie RBAC (`Super Admin`, `Owner`, `Manager`, `Cashier`, `Waiter`, `Kitchen`) on both backend routes/policies and Inertia shared props.

---

## 8. Communication & Code Style
- **Language:** Write all code, migrations, comments, commit messages, and technical docs in **English**. Provide plans, explanations, and discussions in **concise Burmese**.
- **Direct Output:** Skip beginner tutorials and boilerplate explanations. Provide complete, production-ready code without `// ... rest of code` placeholders.
- **No Guessing:** If a business rule or schema detail is ambiguous, ask 2–3 concise clarifying questions before planning.

---

[← Previous: MenuPro Architecture Blueprint](./02-architecture-blueprint.md) | [Back to README →](../../README.md)