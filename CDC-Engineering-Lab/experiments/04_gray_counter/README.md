# EXP-04 — Binary vs Gray Counter CDC

**Status:** Planned | **Budget:** 1h | **References:** [R04, R05](../../references/reading_list.md)

## Tasks
- [ ] طراحی شمارنده باینری و مبدل رفت و برگشت Gray.
- [ ] مقایسه انتقال چندبیتی باینری با Gray.
- [ ] مدل آزمایشی skew یا تزریق خطای نمونه‌برداری برای نمایش ناسازگاری.
- [ ] توضیح تغییر تک‌بیتی در مبدأ و نیاز به قید skew.

## Deliverables
gray_counter_cdc.vhd، TB و waveform

## Acceptance
تبدیل برای همه مقادیر شمارنده صحیح؛ هر افزایش واحد در مبدأ یک بیت Gray را تغییر دهد. مقصد کند ممکن است نمونه‌ها را رد کند؛ تغییر تک‌بیتی میان هر دو نمونه مقصد الزامی نیست.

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
