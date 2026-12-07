# Progress and time log

Baseline: 0/8 experiments, 0/6 references, actual time 0h. Planned 16h 15m.

Current progress (2026-12-07): 0/8 experiments; 1/6 references read and conceptually reviewed. Actual study duration not recorded.

| ID | Planned | Actual | Status | Evidence |
| --- | ---: | ---: | --- | --- |
| R01 | 20m | Not recorded | Verified | Learner confirmed reading; conceptual review completed (2026-12-07; see session notes) |
| R02 | 20m | — | Planned | — |
| R03 | 20m | — | Planned | — |
| R04 | 2h | — | Planned | — |
| R05 | 1h 30m | — | Planned | — |
| R06 | 1h | — | Planned | — |
| EXP-01 | 30m | — | Planned | — |
| EXP-02 | 45m | — | Planned | — |
| EXP-03 | 1h | — | Planned | — |
| EXP-04 | 1h | — | Planned | — |
| EXP-05 | 1h 30m | — | Planned | — |
| EXP-06 | 3h | — | Planned | — |
| EXP-07 | 1h | — | Planned | — |
| EXP-08 | 2h | — | Planned | — |

## Session log
| Date | Session/Task | Start | End | Net time | Result/commit | Next action |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-07 | S01 / R01 | Not recorded | Not recorded | Not recorded | Reading and conceptual review completed; see notes below | R02 — Multi-bit CDC (next planned session: 2026-12-08) |

ثبت زمان واقعی و شواهد قبل از تغییر وضعیت به Done. وضعیت‌های مجاز: Planned / In progress / Blocked / Verified.

## Session notes — 2026-12-07 (S01 / R01)

- مطالعه مقاله [CDC Part 1](https://www.verilogpro.com/clock-domain-crossing-part-1/) به تأیید یادگیرنده انجام شد.
- بررسی مفهومی Setup/Hold، منشأ فیزیکی metastability، خروج احتمالاتی از حالت شبه‌پایدار و عملکرد همگام‌ساز دو مرحله‌ای انجام شد.
- تفاوت قابلیت اطمینان فیزیکی و صحت عملکردی انتقال، از دست رفتن پالس، تفاوت glitch و metastability و اثر نرخ تغییرات سیگنال بررسی شد.
- رابطه تقریبی MTBF و اثر فرکانس مقصد، نرخ تغییر داده، تعداد مراحل و تأخیر مسیریابی بررسی شد. تمرین مقایسه همگام‌ساز ۲ مرحله‌ای در ۵۰ MHz با ۳ و ۴ مرحله در ۱۰۰ MHz انجام شد؛ روابط زمانی و نسبت MTBF با بازخورد اصلاح شدند.
- قاعده ۱٫۵ مربوط به حداقل عرض پالس نسبت به پریود مقصد است، نه نسبت فرکانس مقصد به متوسط نرخ تغییرات داده.
- وضعیت Verified برای R01 صرفاً ناظر به مطالعه تأییدشده توسط یادگیرنده و مرور مفهومی در گفتگو است؛ نه آزمون مستقل یا اعتبارسنجی سخت‌افزاری. زمان واقعی مطالعه نامعلوم است.
- هیچ RTL، testbench، آزمایش عملی یا نتیجه سنتز جدیدی ثبت نشده است؛ EXP-01 تا EXP-08 همچنان Planned هستند. نشست S01 نیز تا مطالعه R02 و R03 کامل نشده است.

## Next action

ادامه در نشست بعدی (برنامه یادگیرنده: 2026-12-08): مطالعه [R02 — CDC Part 2: Multi-bit CDC](https://www.verilogpro.com/clock-domain-crossing-part-2/). سؤال آغازین: چرا همگام‌سازی مستقل بیت‌های یک کلمه، حتی با قابلیت اطمینان فیزیکی بالا، انسجام کلمه دریافتی را تضمین نمی‌کند؟ سپس R03 طبق برنامه. طراحی و آزمایش عملی بر عهده یادگیرنده باقی می‌ماند.
