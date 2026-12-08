# Muse Active Learning (English & Arabic Edition)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Languages: English & Arabic](https://img.shields.io/badge/Languages-English%20%7C%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-blue.svg)](#)
[![Pure Markdown](https://img.shields.io/badge/Security-Pure%20Markdown-brightgreen.svg)](#security-and-trust)

An active-learning and blocker-recovery skill for **Muse AI** agents, written for English and Arabic workflows.

When a task hits a wall, the agent should not give up, lower its quality, or retry endlessly. This skill gives it a fixed recovery protocol instead.

> Inspired by [`shuo4476-ship-it/muse-active-learning`](https://github.com/shuo4476-ship-it/muse-active-learning). This version is redesigned in English, with Arabic support, loop circuit breakers, supply-chain vetting, and human-in-the-loop controls.

## How It Works

1. **Classify the blocker.** Is it a general question, a login/authorization issue, or a technical fault?
2. **Check local memory.** Reuse a verified solution from `memory/methods.md` if one exists.
3. **Search safely, up to 2 cycles.** Remove secrets and personal data first. Check the source's licence, permissions and risk.
4. **Ask for approval, then execute.** Verify the result against the scope you confirmed.
5. **Save the verified method.** Only methods you have tested and accepted are stored.

```text
Task blocked / wrong output / about to say "I can't"
        ↓
 Classify the blocker
        ↓
 Check memory/methods.md
        ↓
 Safe external lookup (max 2 cycles)
        ↓
 Ask approval, execute, verify
        ↓
 Save verified method
```

## Features

| Feature | What it solves |
| :--- | :--- |
| Bilingual EN/AR | Triggers in both languages and replies in the user's language. Technical logs stay clean. |
| 2-cycle circuit breaker | Stops endless retries and wasted tokens, then reports the exact blocker. |
| Secret and PII redaction | Strips API keys, tokens, passwords, local paths and internal repo names before any external search. |
| Approval gates | Asks before running external tools, installing dependencies, incurring costs, or editing global configs. |
| Verified method memory | Logs only solutions you have confirmed. Unverified guesses are never saved. |
| Safe skill graduation | After `Usage >= 5` and `Improvements >= 2`, suggests promoting a method to a standalone skill. It needs your approval and a diff preview. |

## Security and Trust

This repository contains readable Markdown only:
- No executable scripts, binaries or hidden hooks.
- No telemetry, tracking or external data collection.
- No silent edits to your global `AGENTS.md` or system files. The exact change is shown first.

Please read `SKILL.md` and `AGENTS.snippet.md` before installing. Agent skills work by instructions, so review them as you would code.

## Installation

### Option A: One-line install

Paste this into your Muse AI chat:

```text
Please install this skill: [https://github.com/Yasirhm13/muse-active-learning-en](https://github.com/Yasirhm13/muse-active-learning-en) and add the AGENTS.snippet.md rules to global AGENTS.md
```

### Option B: Manual install (recommended if you want full control)

1. Copy the skill files:

   ```text
   ~/.muse/skills/muse-active-learning/
   ├── SKILL.md
   └── templates/
       └── method.md
   ```

2. Create `memory/methods.md` in your Muse workspace, using the header from `templates/method.md`.
3. Append the contents of `AGENTS.snippet.md` to your global Muse `AGENTS.md`.

## Contributing and License

Pull requests are welcome for translations, safety improvements and fixes.

Released under the [MIT License](LICENSE).

---

# نظرة عامة بالعربية

**مهارة التعلّم النشط لوكلاء Muse AI (النسخة الإنجليزية والعربية)** هي بروتوكول عملي وآمن يساعد الوكيل على تجاوز العقبات بدلاً من التوقف أو خفض جودة المخرجات أو تكرار المحاولات بلا نهاية.

## كيف تعمل

1. **تصنيف العقبة:** سؤال عام، أو تسجيل دخول/صلاحيات، أو مشكلة تقنية.
2. **مراجعة الذاكرة المحلية:** إعادة استخدام حل موثّق من `memory/methods.md` إن وُجد.
3. **بحث آمن بحدّ أقصى دورتين:** إزالة الأسرار والبيانات الشخصية أولاً، ثم فحص الترخيص والصلاحيات والمخاطر.
4. **طلب الموافقة ثم التنفيذ:** والتحقق من النتيجة وفق النطاق الذي وافقت عليه.
5. **حفظ الطريقة الموثّقة:** تُحفظ فقط الحلول التي جرّبتها وأكّدت صلاحيتها.

## أبرز المزايا

- **دعم ثنائي اللغة:** تستجيب بلغة المستخدم وتبقي السجلات التقنية نظيفة.
- **منع التكرار اللانهائي:** حدّ أقصى دورتان من البحث وإعادة المحاولة لكل مشكلة.
- **حماية البيانات الحساسة:** إزالة مفاتيح API وكلمات المرور والمسارات المحلية والبيانات الشخصية قبل أي بحث خارجي.
- **رقابة بشرية:** لا تثبيت حزم ولا أوامر خارجية ولا تعديل لملفات الإعدادات العامة دون موافقتك الصريحة.
- **شفافية كاملة:** المستودع يحتوي على ملفات Markdown نصية فقط، بلا سكربتات مخفية.

## التثبيت

**الخيار الأول: أمر واحد.** الصق الأمر التالي في محادثة Muse AI:

```text
Please install this skill: [https://github.com/Yasirhm13/muse-active-learning-en](https://github.com/Yasirhm13/muse-active-learning-en) and add the AGENTS.snippet.md rules to global AGENTS.md
```

**الخيار الثاني: يدوياً.**
1. انسخ `SKILL.md` ومجلد `templates/method.md` إلى `~/.muse/skills/muse-active-learning/`.
2. أنشئ `memory/methods.md` اعتماداً على القالب في `templates/method.md`.
3. أضف محتوى `AGENTS.snippet.md` إلى ملف `AGENTS.md` العام.

## المساهمة والترخيص

المساهمات مرحّب بها عبر Pull Requests (ترجمات، تحسينات أمان، تصحيحات). المشروع مرخّص بموجب [رخصة MIT](LICENSE).
