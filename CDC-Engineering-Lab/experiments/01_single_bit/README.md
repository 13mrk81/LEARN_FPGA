# EXP-01 — Single-bit Level Synchronizer

**Status:** Planned | **Budget:** 30m | **References:** [R01, R04](../../references/reading_list.md)

## Tasks
- [ ] انتقال مستقیم سطح تک‌بیتی به عنوان نمونه نامطمئن.
- [ ] طراحی همگام‌ساز دو مرحله‌ای با کلاک مقصد.
- [ ] بررسی فاز، latency و شرط پایداری ورودی.

## Deliverables
level_sync.vhd، tb_level_sync.vhd، شکل موج و تحلیل MTBF

## Acceptance
در مدل RTL هر سطح با پایداری کافی به ترتیب برسد؛ فقط خروجی آخرین مرحله مصرف شود. RTL اثبات حذف metastability نیست.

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
