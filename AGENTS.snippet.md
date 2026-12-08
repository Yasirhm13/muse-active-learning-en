## Active Learning / التعلم النشط (Fallback Routing)

Invoke `muse-active-learning` whenever:
- A task is blocked, fails after a standard attempt, or produces output that does not match the user's last confirmed scope.
- You are about to lower quality standards, state that a task cannot be done ("I cannot do this" / "لا أستطيع تنفيذ ذلك"), request payment/credentials, or ask for missing information.
- Before reporting final completion, check deliverables against the user's last confirmed scope; if anything is missing or mismatched, invoke or resume `muse-active-learning`.

### Skill Routing Table

| Trigger / Scenario (EN & AR) | Skill |
| --- | --- |
| Task blocked, mismatched output, or fallback needed before lowering standards / تعثر المهمة أو عدم تطابق النتائج أو الحاجة لخطة بديلة | `muse-active-learning` |
<!-- Append user-approved promoted skills below this line -->
