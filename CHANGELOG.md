# CHANGELOG

All notable changes to TollHarvest are documented here.

---

## [2.4.1] - 2026-04-30

- Hotfix for multi-jurisdiction tax apportionment blowing up on the TX/NM/OK tri-state corridor edge case — turns out the concession agreement parser was silently dropping the third jurisdiction if the road segment was under 0.8 miles (#1337)
- Fixed audit trail timestamp drift when ingesting Kapsch feeds with sub-second transaction gaps
- Minor fixes

---

## [2.4.0] - 2026-03-11

- Overhauled the compliance engine's state return generator for Florida and Illinois, which had subtly wrong rate tables after both states updated their tolling statutes in Q1 — this was annoying to track down (#892)
- Added support for four additional international toll frameworks: Portugal's Via Verde, Australia's Linkt, Chile's Autopista Central, and one Canadian provincial system I'd rather not name
- Revenue reconciliation now handles backdated adjustments across concession agreement boundaries without requiring a manual re-run; this has been on the list for a while
- Performance improvements

---

## [2.3.2] - 2025-12-03

- Patched the TransCore feed ingestor to handle malformed plaza IDs that some older transponder hardware emits — operators on legacy Etan systems were seeing phantom revenue mismatches on every nightly close (#441)
- Immutable audit log entries now include the originating vendor protocol version, which apparently is something auditors want and I did not know that until a customer forwarded me a 40-page discovery request
- Minor fixes

---

## [2.3.0] - 2025-09-18

- Major refactor of the multi-vendor ingestion layer; unified the transaction normalization pipeline so Kapsch, TransCore, and Neology feeds all go through the same reconciliation path instead of three slightly different ones that had been diverging since 2.1.x (#308)
- Compliance coverage expanded to 37 US states — added Montana, Wyoming, and South Dakota which technically don't have statewide tolling but do have specific reporting obligations that came up enough times to justify it
- Reworked the PE operator dashboard to surface concession-level margin breakdowns without requiring a custom report export; this was the most-requested thing by basically every operator I talked to this year