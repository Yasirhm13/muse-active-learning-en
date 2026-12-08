# Muse Active Learning (English & Arabic Edition)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Languages: English & Arabic](https://img.shields.io/badge/Languages-English%20%7C%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-blue.svg)](#)
[![Zero Hidden Scripts](https://img.shields.io/badge/Security-Pure%20Markdown%20%7C%20Zero%20Hidden%20Code-brightgreen.svg)](#security--trust-guarantees)

A transparent, safety-hardened **Active Learning & Blocker Recovery Skill** for **Muse AI** agents, built for **English and Arabic** workflows.

Instead of giving up, lowering quality standards, or looping endlessly when a task hits a wall, this skill gives Muse a disciplined recovery protocol: **diagnose the blocker -> check verified local memory -> search safely (with automatic secret redaction) -> ask explicit user approval -> verify the result -> save proven solutions for reuse.**

> **Attribution:** Inspired by the original Chinese workflow [`shuo4476-ship-it/muse-active-learning`](https://github.com/shuo4476-ship-it/muse-active-learning), redesigned from the ground up in English with native English/Arabic support, loop circuit breakers, supply-chain vetting, and strict human-in-the-loop safety controls.

---

## Why Use This Skill?

| Feature | What It Solves |
| :--- | :--- |
| **Bilingual EN / AR Support** | Triggers naturally in both English and Arabic and responds in the user's active language while keeping technical logs clean. |
| **2-Cycle Circuit Breaker** | Stops infinite retry loops and token burn after at most 2 search-and-retry cycles, reporting exact blockers clearly. |
| **Automatic Secret & PII Redaction** | Strips API keys, tokens, passwords, local paths, and internal repo names before any external search. |
| **Human-in-the-Loop Approval Gates** | Requires explicit confirmation before running external tools, installing dependencies, incurring costs, or editing global configs. |
| **Verified Method Memory** | Logs only solutions the user has tested and confirmed satisfactory—never unverified guesses. |
| **Safe Skill Graduation** | Suggests promoting proven methods (`Usage >= 5` and `Improvements >= 2`) into standalone skills only with user approval and a diff preview. |

---

## Security & Trust Guarantees

This repository contains **readable Markdown templates and instructions only**:
- **No executable scripts, binaries, or hidden hooks.**
- **No telemetry, tracking, or external data collection.**
- **No silent modification** of your global `AGENTS.md` or system files without showing the exact change first.

---

## Quick Installation (60 Seconds)

### Step 1: Copy the Skill Files
Place `SKILL.md` and `templates/method.md` into your Muse skills directory:

```text
~/.muse/skills/muse-active-learning/
├── SKILL.md
└── templates/
    └── method.md
```

### Step 2: Initialize Your Local Memory File
Create `memory/methods.md` in your Muse workspace by copying the header from `templates/method.md`.

### Step 3: Enable Fallback Routing
Copy the contents of [`AGENTS.snippet.md`](AGENTS.snippet.md) and append it to your global Muse `AGENTS.md` file.

---

## How It Works (At a Glance)

```text
Task Blocked / Mismatched Output / About to Say "I Can't"
                       │
                       ▼
         [1] Classify the Blocker
         (General Q? User Login/Auth? Technical?)
                       │
                       ▼
         [2] Check memory/methods.md
         (Reuse verified solution if available)
                       │
                       ▼
         [3] Safe External Lookup (Max 2 Cycles)
         (Strip secrets/PII -> Vet license, permissions & risk)
                       │
                       ▼
         [4] Ask User Confirmation & Execute
         (Verify output against confirmed scope)
                       │
                       ▼
         [5] Save Verified Method to Memory
```

---

## نظرة عامة باللغة العربية (Arabic Overview)

**مهارة التعلم النشط لوكلاء Muse AI (النسخة الإنجليزية والعربية)**

تُعدّ هذه المهارة بروتوكولاً عملياً وآمناً لمساعدة وكيل **Muse AI** على تجاوز العقبات التقنية أو تعثّر المهام بدلاً من التوقف أو تقليل جودة المخرجات أو الدخول في حلقات تكرار غير منتهية.

### أبرز المزايا:
- **دعم ثنائي اللغة (العربية والإنجليزية):** تستجيب المهارة بلغة المستخدم وتطلب الموافقة بوضوح قبل تنفيذ أي خطوة جديدة.
- **حماية الخصوصية والبيانات الحساسة:** إزالة مفاتيح API، وكلمات المرور، والمسارات المحلية، والبيانات الشخصية تلقائياً قبل إجراء أي بحث خارجي.
- **منع التكرار اللانهائي (Circuit Breaker):** تحديد محاولات البحث وإعادة المحاولة بحد أقصى **دورتين فقط** لكل مشكلة.
- **رقابة بشرية كاملة (Human-in-the-Loop):** عدم تثبيت أي حزم أو تنفيذ أوامر خارجية أو تعديل ملفات الإعدادات العامة إلا بعد موافقتك الصريحة.
- **شفافية كاملة:** المستودع يحتوي على ملفات Markdown نصية واضحة فقط، بدون أي سكربتات مخفية أو برمجيات خبيثة.

### طريقة التثبيت السريعة:
1. انسخ ملف `SKILL.md` ومجلد `templates/method.md` إلى مجلد مهارات Muse لديك (`~/.muse/skills/muse-active-learning/`).
2. أنشئ ملف الذاكرة المحلي `memory/methods.md` بالاعتماد على القالب الموجود في `templates/method.md`.
3. أضف محتوى ملف `AGENTS.snippet.md` إلى ملف `AGENTS.md` العام الخاص بـ Muse.

---

## Contributing & License

Contributions, translations, and safety improvements are welcome via Pull Requests.  
Released under the [MIT License](LICENSE).
