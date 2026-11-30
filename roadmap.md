# Shared PhotoElectricEffect website

## Current state
- [x] PR [#93](https://github.com/ilg-physics-ucsb/remoteLabs/pull/93) is merged into `justLabs` at `d019b8b`. Its per-website power marker left photo2 controls disabled; photo1's later tested website was not merged.
- [x] Build a clean candidate from `d019b8b`: selectively inspect photo1-source CSS/JS/SVG from `b47484c` and retain its matching live HTML/video/other assets, without the dirty source checkout's unrelated deletions. Add fail-closed frontend capability handling with red-first regressions, including instrument power SVG hotspots. Full 61-test browser/frontend suite passed; no host runs this candidate yet.

## Prioritized next steps
- [ ] **P0:** Run full repo frontend tests and review a minimal PR diff against `justLabs`. Validate source/live photo1 asset hashes and no secrets or host-name checks. Fix any ownership/capability display regression before merge.
- [ ] **P0:** Pair this site with ReMLA's new `lab.capabilities` backend event; photo1's 0.4.6 test runtime and photo2's 0.5.0 currently lack it. Fail closed until compatible runtimes are installed; preserve photo1 snapshot broker/ledger and both hosts' rollback.
- [ ] **P0:** The operator confirmed photo2's original pre-0.5.0 YAML PDU mapping remains correct; read-only comparison found the installed map unchanged (Electrometer=1, Multimeter=2, HgNeLamp=3, Ambient=4). Before any power actuation, stop if physical wiring has changed. Add YAML `PowerConsumer` routes sharing provider locks without copying credentials or installing checked-in example YAML. Stage exactly the same pinned site archive on photo1/photo2 and verify HTML/CSS/JS/static/helper hashes, snapshot availability and routed power with browser/hardware checks.
- [ ] **P1:** Keep Franck-Hertz video-only and Diffraction's separate ambient behavior; test both pages for regressions. Complete unknown-power/fault feedback and separately plan wider rollout. Cross-repository checklist: ReMLA `docs/temporary-photoelectric-parity-plan.md`.
