# CDC Engineering Laboratory — LAB-01

**Version:** 1.0 | **Status:** Planned | **Language:** VHDL | **Budget:** 16h 15m

هدف: توانایی مستقل در تشخیص، انتخاب معماری، طراحی RTL، اعتبارسنجی و پیاده‌سازی CDC و Reset Domain Crossing. این آزمایشگاه مستقل از پروژه‌های جاری است. ابتدا خودم مسئله، قرارداد، معماری و RTL را طراحی می‌کنم؛ AI فقط مرجع‌یاب و بازبین است.

## Start here
- [برنامه مطالعه و زمان‌بندی](STUDY_PLAN.md)
- [منابع](references/reading_list.md)
- [ثبت پیشرفت و زمان واقعی](PROGRESS.md)
- [قالب گزارش آزمایش](verification/experiment_template.md)
- [رجیستر CDC](reports/cdc_register.md)
- [ارزیابی نهایی](reports/final_review.md)

## Experiments

| ID | آزمایش | زمان | وضعیت |
| --- | --- | --- | --- |
| EXP-01 | [Single-bit synchronizer](experiments/01_single_bit/) | 30m | Planned |
| EXP-02 | [Pulse loss](experiments/02_pulse_loss/) | 45m | Planned |
| EXP-03 | [Toggle synchronizer](experiments/03_toggle_sync/) | 1h | Planned |
| EXP-04 | [Binary vs Gray](experiments/04_gray_counter/) | 1h | Planned |
| EXP-05 | [Handshake](experiments/05_handshake/) | 1h 30m | Planned |
| EXP-06 | [Async FIFO](experiments/06_async_fifo/) | 3h | Planned |
| EXP-07 | [Reset crossing](experiments/07_reset_sync/) | 1h | Planned |
| EXP-08 | [Implementation and CDC review](experiments/08_implementation/) | 2h | Planned |

## Environment and contract

VHDL-2008; GHDL/GTKWave یا شبیه‌ساز در دسترس. برای شروع دو کلاک شبیه‌سازی مستقل 50 MHz و حدود 17 MHz با فاز اولیه متفاوت؛ سپس نسبت‌ها و فازهای متفاوت، توقف کلاک و Reset در میانه عملیات. داده ترتیبی، الگوهای بیتی و داده شبه‌تصادفی با seed ثبت‌شده. برای سنتز از Vivado/Zynq یا Gowin/Tang Nano 4K در صورت دسترسی استفاده شود. ابتدا بدون IP آماده طراحی شود.

```text
src_clk                         dst_clk
Generator -----> CDC DUT -----> Receiver
     |                            |
     +----- Testbench scoreboard -+
```

## Workflow

1. تعریف مسئله و فرضیات کلاک، reset، نرخ و تضمین تحویل.
2. پیش‌بینی شکست معماری نامطمئن و بازتولید آن.
3. طراحی معماری صحیح روی کاغذ.
4. نوشتن RTL و TB خودآزما.
5. تست‌های عادی، مرزی و منفی؛ ثبت seed و نتایج.
6. بررسی waveform و در موارد مرتبط synthesis/STA.
7. ثبت نتیجه، محدودیت‌ها و شواهد.

RTL simulation متاستبیلیتی آنالوگ یا MTBF واقعی را اثبات نمی‌کند؛ مدل تزریق خطا فقط آزمایش عملکردی است. تعداد تست‌ها نیز اثبات ریاضی نیست. هیچ تمرینی هنوز اجرا نشده است.
