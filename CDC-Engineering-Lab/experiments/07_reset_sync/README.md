# EXP-07 — Reset Domain Crossing

**Status:** Planned | **Budget:** 1h | **References:** [R04, R06](../../references/reading_list.md)

## Tasks
- [ ] طراحی asynchronous assertion / synchronous deassertion در هر دامنه.
- [ ] Reset نزدیک لبه و هنگام توقف کلاک.
- [ ] تعریف سیاست Reset هنگام handshake یا FIFO؛ مثلاً flush مشترک و شروع مجدد.

## Deliverables
reset_sync.vhd، TB و سند سیاست reset

## Acceptance
آزادسازی تنها پس از لبه‌های کلاک همان دامنه؛ شروع مجدد مطابق قرارداد و بدون گزارش رویداد کاذب یا داده مانده به عنوان معتبر.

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
