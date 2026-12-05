# EXP-05 — Multi-bit Handshake CDC

**Status:** Planned | **Budget:** 1h 30m | **References:** [R02, R03, R04](../../references/reading_list.md)

## Tasks
- [ ] تعریف رابط 32-bit و request/acknowledge.
- [ ] نگه‌داشتن داده تا تأیید، همگام‌سازی کنترل‌ها.
- [ ] آزمون backpressure و تأخیر گیرنده.
- [ ] اندازه‌گیری latency/throughput و شرط زمان‌بندی داده نسبت به کنترل.

## Deliverables
handshake_cdc.vhd، TB خودآزما، scoreboard و timing diagram

## Acceptance
حداقل 1000 انتقال پذیرفته‌شده بدون حذف، تکرار، تغییر ترتیب یا خرابی؛ قرارداد reset و پذیرش درخواست روشن باشد.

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
