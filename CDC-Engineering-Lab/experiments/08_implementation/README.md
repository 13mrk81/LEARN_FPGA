# EXP-08 — Synthesis, Constraints & CDC Review

**Status:** Planned | **Budget:** 2h | **References:** [R06](../../references/reading_list.md)

## Tasks
- [ ] تعریف کلاک‌ها و رابطه آن‌ها در constraint.
- [ ] ثبت همه crossingها در CDC register.
- [ ] بررسی attributeهای معتبر ابزار (ASYNC_REG در Vivado؛ پشتیبانی معادل Gowin احراز شود).
- [ ] بررسی netlist، مراحل synchronizer، placement و timing.
- [ ] Vivado: report_cdc و report_timing_summary؛ Gowin: امکانات نسخه واقعی.
- [ ] اعمال timing exception پس از احراز معماری؛ قیود Gray/bundled-data با استثناهای کلی بی‌اثر نشوند.

## Deliverables
XDC/SDC، گزارش synthesis/timing/CDC، رجیستر crossing و گزارش نهایی

## Acceptance
همه crossingها طبقه‌بندی شوند؛ هشدارهای حل‌نشده تعیین تکلیف شوند؛ false path خطای معماری را پنهان نکند. اگر ابزار CDC report ندارد، بررسی دستی و محدودیت آن ثبت شود.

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
