# CHANGELOG

All notable changes to FlareCreditX are documented here. I try to keep this updated but honestly sometimes I'm just pushing fixes and forget to write things down.

---

## [2.4.1] - 2026-04-22

- Fixed a regression introduced in 2.4.0 where the Subpart W XML builder was occasionally dropping the `FacilityID` node on multi-site operators with more than 12 registered flare stacks (#1337). First-submission pass rate was taking a hit and I only caught it because a user emailed me a rejection PDF.
- Patched the baseline burn-off rate recalculation that was running on stale 30-day windows instead of rolling 90-day when operators switched monitoring intervals mid-quarter. Numbers were still defensible but not technically correct (#1341).
- Minor fixes.

---

## [2.4.0] - 2026-03-05

- Rewrote the continuous emissions monitor ingestion layer to handle firmware version mismatches on the older Thermo Fisher CEMS units that a bunch of landfill operators are still running. Was silently dropping malformed timestamp packets before — now it normalizes and logs a warning instead of eating the data (#892).
- Added certificate preview mode so operators can sanity-check the credit tonnage math before actually minting anything to the registry. Seems obvious in hindsight that people would want this.
- Subpart HH compliance packet generation now bundles the supplemental gas composition annexes automatically. Used to require a manual upload step that everyone kept forgetting (#901).
- Performance improvements.

---

## [2.3.2] - 2025-11-18

- Emergency patch for the spot-market export formatter — the price feed integration was writing CO₂e values as short tons instead of metric tons in the outbound JSON, which is the kind of mistake that makes buyers very unhappy (#441). Caught within about 36 hours of the 2.3.1 deploy. Sorry about that.
- Hardened the EPA XML schema validator against the November 2025 schema revision that EPA dropped with about two weeks notice. The `MonitoringPlanID` attribute format changed and I had to scramble a bit.

---

## [2.3.0] - 2025-09-29

- Launched the auditable credit certificate pipeline end-to-end. Operators can now go from verified flare event data all the way to a registry-ready certificate without touching a spreadsheet. This was the bulk of the summer work and I'm pretty happy with how the PDF attestation blocks turned out.
- Coal mine methane site profiles now support split-ownership configurations where two operators share a single capture system. Required some non-trivial changes to how I model baseline attribution (#388).
- Added a dashboard widget that tracks first-submission review pass rates over time by site. Mostly built it for my own debugging but operators seem to actually like seeing it.
- Miscellaneous refactoring of the reporting queue internals. Nothing user-facing but the code was getting messy.