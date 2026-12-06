# 05. R-C-T-C-F Framework Visual Map

R-C-T-C-F Framework တစ်ခုလုံးမှာ ပါဝင်တဲ့ **Role, Context, Task, Constraints, Output Format** အခွဲအားလုံးကို တစ်နေရာတည်းမှာ ခြုံငုံကြည့်ရှုနိုင်မယ့် Visual Diagram များ ဖြစ်ပါတယ်။

> **GitHub Tip:** Diagram ညာဘက်အပေါ်ထောင့်က Zoom (`+` / `-`) နဲ့ Pan ခလုတ်တွေကို သုံးပြီး အသေးစိတ် ချဲ့ကြည့်နိုင်ပါတယ်။

---

## 1. Complete R-C-T-C-F Mindmap (အပြည့်အစုံ)

```mermaid
mindmap
  root((R-C-T-C-F Framework))
    1. Role
      Software Engineering & IT
        System Architect
        Senior Stack Developer
        Database & Performance Engineer
        QA & Test Automation Engineer
        Cybersecurity & AppSec Auditor
        DevOps & Cloud Engineer
        Strict Code Reviewer
      Business, Product & Operations
        Product Manager
        Business Analyst
        B2B SaaS Sales Strategist
        Financial Analyst & Accountant
        Operations Consultant
        Legal & Contract Reviewer
      UI/UX & Design
        UI/UX Designer
        Design System Specialist
        UX Writer
      Marketing & Content
        Direct-Response Copywriter
        Technical Writer
        Social Media Strategist
        SEO Specialist
        Executive Editor
      Education & Research
        Curriculum Designer
        Feynman & Socratic Tutor
        Research Analyst
      Critical Thinking
        Devil's Advocate
        Red Teamer
        First-Principles Thinker
    2. Context
      Technical & Environment
        Tech Stack & Versions
        System Architecture
        Scale & Traffic
      Problem & Current State
        What Is Already Built
        Exact Error & Symptom
        What You Already Tried
      Business & Domain
        Industry & Workflow
        Business Goal
        Market & Location
      Audience & User
        Target User & Reader
        Knowledge Level
      Reference & Data
        Existing Code & Schema
        Few-Shot Examples
    3. Task - Action Verbs
      Coding & Engineering
        Refactor
        Optimize
        Debug & Diagnose
        Scaffold & Boilerplate
        Migrate & Convert
        Implement
      Architecture & Review
        Audit
        Critique & Review
        Compare & Benchmark
        Stress-test
        Deconstruct & Break down
      Business & Planning
        Architect & Design
        Draft
        Prioritize
        Estimate & Forecast
      Writing & Learning
        Synthesize & Summarize
        Rewrite & Polish
        Extract
        Simulate & Roleplay
    4. Constraints
      Technical & Dependency
        Zero Unneeded Packages
        Native Stack Only
      Performance & Resource
        Query & Latency Limits
        Indexing & Scalability
      Scope Control
        Skip Basic Tutorials
        No Unrelated File Edits
      Accuracy & Safety
        No Guessing or Hallucination
        Ask Clarifying Questions First
      Tone & Length
        Word Count Limits
        Formal or Direct Tone
        Output Language Rules
    5. Output Format
      Code-Only & Git Diff
      Markdown Table
      JSON & TypeScript Interface
      Structured Sections
      Mermaid.js Diagram
      Prioritized Checklist
```

---

## 2. Structural Tree Overview (အကျဉ်းချုပ် Tree Graph)

Category အဆင့်ထိ မြန်မြန်ဆန်ဆန် ဖတ်ရှုနိုင်မယ့် Left-to-Right Tree Chart ဖြစ်ပါတယ်။

```mermaid
flowchart LR
    ROOT(("R-C-T-C-F<br/>Framework"))

    ROOT --> R["1. Role<br/>(Seniority + Domain + Experience)"]
    ROOT --> C["2. Context<br/>(Background & Grounding)"]
    ROOT --> T["3. Task<br/>(Action Verb + Target + Goal)"]
    ROOT --> K["4. Constraints<br/>(Boundaries & Standards)"]
    ROOT --> F["5. Output Format<br/>(Deliverable Shape)"]

    R --> R1["Software & IT (7)"]
    R --> R2["Business & Ops (6)"]
    R --> R3["UI/UX & Design (3)"]
    R --> R4["Marketing & Content (5)"]
    R --> R5["Education & Research (3)"]
    R --> R6["Critical Thinking (3)"]

    C --> C1["Technical & Environment"]
    C --> C2["Problem & Current State"]
    C --> C3["Business & Domain"]
    C --> C4["Audience & User"]
    C --> C5["Reference & Data"]

    T --> T1["Coding & Engineering"]
    T --> T2["Architecture & Review"]
    T --> T3["Business & Planning"]
    T --> T4["Writing & Learning"]

    K --> K1["Technical / Dependency"]
    K --> K2["Performance / Resource"]
    K --> K3["Scope"]
    K --> K4["Accuracy / Anti-Hallucination"]
    K --> K5["Tone & Length"]

    F --> F1["Code / Git Diff"]
    F --> F2["Markdown Table"]
    F --> F3["JSON / TS Interface"]
    F --> F4["Structured Sections"]
    F --> F5["Mermaid Diagram"]
    F --> F6["Checklist"]
```

---

## 3. R-C-T-C-F + Plan-First Agent Workflow (လက်တွေ့ Development Flow)

Prompt Framework ကို **Antigravity** လို AI Agent IDE နဲ့ ပေါင်းစပ်အသုံးပြုပုံ အဆင့်ဆင့် ဖြစ်ပါတယ်။

```mermaid
flowchart TD
    S0["Step 0: Workspace Rules (rules.md)<br/>Role + Permanent Context + Constraints"]
    S1["Step 1: Prompt for Single Feature<br/>Task + Specific Constraints + Plan Format"]
    S2{"Step 2: Review & Confirm<br/>Implementation Plan"}
    S2_FIX["Revise Plan<br/>(Architecture / DB Index / Scope)"]
    S3["Step 3: Atomic Implementation<br/>(Backend First, then Frontend)"]
    S4["Step 4: Automated Verification<br/>(artisan test / go test -race / bun run build)"]
    S4_FIX["Diagnose Root Cause<br/>& Fix Regression"]
    S5["Step 5: Git Commit & Fresh Thread<br/>(1 Feature = 1 Clean Context)"]

    S0 --> S1
    S1 --> S2
    S2 -- "Needs Changes" --> S2_FIX
    S2_FIX --> S2
    S2 -- "Confirmed" --> S3
    S3 --> S4
    S4 -- "Failed" --> S4_FIX
    S4_FIX --> S4
    S4 -- "Passed" --> S5
    S5 -. "Next Feature" .-> S1
```

---

[← Previous: 04. Constraints & Output Formats](./04-constraints-and-formats.md) | [Next: Plan-First Agent Workflow →](../02-agent-workflow/01-plan-first-workflow.md)