# EXP-06 — Asynchronous FIFO 16 × 32-bit

**Status:** Planned | **Budget:** 3h | **References:** [R05, R06](../../references/reading_list.md)

## Tasks
- [ ] طراحی RAM 16 کلمه‌ای، اشاره‌گر باینری با بیت wrap و Gray.
- [ ] همگام‌سازی اشاره‌گرها در دامنه مقابل.
- [ ] طراحی full/empty و تعریف رفتار درخواست غیرمجاز.
- [ ] تست خواندن/نوشتن هم‌زمان، wrap، توقف کلاک و backpressure.
- [ ] بررسی قید Gray bus و RAM inference.

## Deliverables
async_fifo.vhd، tb_async_fifo.vhd، scoreboard، گزارش منابع و throughput/latency

## Acceptance
حداقل 10000 کلمه پذیرفته‌شده در چند نسبت کلاک، بدون حذف، تکرار یا تغییر ترتیب؛ عملیات غیرمجاز وضعیت را خراب نکند؛ اشغال مرجع بین صفر و عمق؛ تأخیر انتشار full/empty لحاظ شود.

## Design notes (to be completed by learner)
- Clock/reset contract:
- Failure hypothesis:
- Architecture:
- Timing/rate assumptions:
- Test scenarios:

## Evidence
- RTL: `rtl/`
- Testbench: `tb/`
- Results and measurements: `results/`
- Actual time:
- Engineering conclusion:

از [قالب گزارش](../../verification/experiment_template.md) برای ثبت شواهد استفاده کن. طراحی و تست هنوز انجام نشده است.
