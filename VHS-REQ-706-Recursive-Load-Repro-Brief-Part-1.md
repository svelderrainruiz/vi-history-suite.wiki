# [[VHS-REQ-706]] — Linux-headless recursive-load: failure-signature & reproduction brief (part 1 of 2)

> Read-only research brief (no runtime). Scopes the VHS-REQ-706 ([[Software-Requirements-Specification]])
> feasibility spike (governed by [[ADR-0027]])
> so the native-runtime reproduction is a targeted checklist, not open-ended research.
> Runtime reproduction is owned by the maintainer/Linux plane; this brief is the map.


## The question [[VHS-REQ-706]] exists to answer

Does the `linux-headless-recursive-load` comparison failure (first seen on the
Docker Linux container, issue #2295) come from the **Linux-headless environment**,
or is it an **intrinsic empty→rich comparison asymmetry** that would fail on any
runtime? The spike reruns the empty→rich comparison on a host-native runtime to
decide. Preview works on the same box; only comparison is blocked.


## Failure signature (what to match, and what NOT to confuse it with)

- **Observed:** `Recursive load during LEIF load` on the GSW (Getting Started
  Window) dialog; LabVIEW CLI `CreateComparisonReport operation failed`. The
  process **exit code is 157**; the CLI also surfaces `0xFFFAA89D` (an
  illegal-arguments hex that is **misleading** — the real cause is the recursive
  load, not bad arguments). Key on the recursive-load text, not the exit code (see
  the confirmed baseline below).
- **Detector (authoritative):** the recursive-load classifier lives in the runtime
  execution path — `src/reporting/comparisonReportRuntimeExecution.ts` (LEIF
  recursive-load detection + `GSW_MainPanel` context extraction), producing the
  `linux-headless-recursive-load` diagnostic reason. Precedence is enforced in
  `src/reporting/runtime/selectDiagnosticReason.ts` (a Linux-headless reason wins
  over generic stderr / CLI diagnostic-log reasons), and the recovery predicate is
  in `src/reporting/runtime/linuxHeadlessPredicates.ts`.
- **Do NOT confuse with two adjacent-but-distinct classes:**
  - `linux-headless-init-failed` — driven by the log text `Failed to initialize
    headless LabVIEW.` (a broken `HeadlessManager`), per VHS-REQ-156 ([[Software-Requirements-Specification]]).
    Different trigger text, different root cause.
  - Cold-launch connection race — `-350000` / `-350051` from the LabVIEW-CLI
    connect window (see `src/reporting/runtime/headlessLaunchScriptBuilders.ts` and
    `src/reporting/viPreview/viPreviewExecution.ts`, and TROUBLESHOOTING.md's
    cold-launch section). This recursive-load class exits **157** (not `-350051`;
    an earlier report mis-attributed `-350051`), so the exit code is not the tell —
    the `Recursive load during LEIF load` + GSW text is what confirms this class.


## Confirmed on-box baseline (native LabVIEW 2026 x64, Linux host — 2026-07-27)

A real host-native comparison run captured the current signature (raw artifacts:
`failure-classification.json`, `LVStatus.txt`, `runtime-diagnostic-log.txt`,
`runtime-stderr.txt`):

- `diagnosticReason: linux-headless-recursive-load`, `failureReason:
  command-exited-nonzero`, `exitCode: 157`, `durationMs: 1583` (fails fast, at
  launch — well before any comparison content is enumerated).
- `LVStatus.txt`: `Recursive load during LEIF load`, then
  `…/LabVIEW-2026-64/resource/dialog/GSW/GSW.lvlibp/…/GSW_MainPanel.vi` is loading
  `…/GSW_MainPanel.vi/<uuid>.vi` (two distinct UUIDs).

**Decisive implication (refined by the 2026-07-27 root-cause experiment):** the GSW
recursive LEIF load is the **surface** of a failed VI dependency load, not an intrinsic
`GSW.lvlibp` defect. `CreateComparisonReport` spawns a headless LabVIEW that **loads** each
staged revision; when the shipped staging drops a revision's dependencies from their
commit-correct paths, the load fails and Linux host-native LabVIEW surfaces it as the GSW
self-recursion. It reproduces with **any** staged compare (both `lv_icon.vi` and the
SerialPortNuggets golden fixture) and **greens** when each revision's dependencies are
present at their commit-correct paths — so the trigger is **staging dependency-fidelity**,
not the fixture graph and not the packed library. This reorients the hypotheses below.


## Empirical result (2026-07-27) — root cause proven

The Linux plane ran the checklist on native **Community** LabVIEW 2026-64, the WIN plane
cross-checked on Windows host-native LabVIEW 2026 Q3 (both bitnesses), and a decisive
**single-variable staging experiment** isolated the root cause. The runs **resolve** 706:
the render path is sound headless; a fully version-aware `-Headless` host-native compare
**still** recursive-loads GSW (the launch mechanism is not the cure, **H2 refuted**); the
same compare runs **GREEN** on Windows host-native both bitnesses (the packed lib is not
corrupt, **H4 refuted**); and the single-variable experiment proves the trigger is the
**shipped staging dropping each revision's dependencies from their commit-correct paths** —
a **staging dependency-fidelity bug** (fixable, with a proven green), not an OS/cell-intrinsic
limitation (see the conclusion):

| Run | Operation | Config | Result |
| --- | --- | --- | --- |
| A | `PrintToSingleFileHtml` (SerialPortNuggets `Verify Checksum.vi`) | no `-Headless`, no `EnableCICDFeaturesForLabVIEW` | **exit 0**, 7 PNGs, no GSW/LEIF recursion |
| C | `PrintToSingleFileHtml` (same VI) | **with `-Headless`** | **exit 0**, 7 PNGs, no GSW/LEIF recursion |
| #2480 | `PrintToSingleFileHtml` (`lv_icon.vi`) | host-native | **exit 0**, 638 PNGs |
| #2472 | **`CreateComparisonReport`** (`lv_icon.vi`) | same box / CLI / plain `labview` | **linux-headless-recursive-load** (GSW self-recursion), exit 157, ~1583 ms at launch |
| **Retest** | **`CreateComparisonReport`** (`lv_icon.vi`, HEAD~1→HEAD) | shipped runtime, build 1.36.1+0cc9a58, **version-aware `-Headless -LabVIEWPath …/LabVIEW-2026-64/labview -PortNumber 3363`** | **linux-headless-recursive-load** (SAME GSW self-recursion, identical uuids), exit 157, durationMs 623 |
| **Win x64** | **`CreateComparisonReport`** (`lv_icon.vi`, 5376833→fc09736) | **Windows host-native LabVIEW 2026 Q3 x64**, shipped runtime at develop HEAD | **exit 0**, `runtimeState=succeeded`, real 1,241,031-byte report, **NO GSW recursion** |
| **Win x86** | **`CreateComparisonReport`** (`lv_icon.vi`, 5376833→fc09736) | **Windows host-native LabVIEW 2026 Q3 x86**, shipped runtime at develop HEAD | **exit 0**, `runtimeState=succeeded`, identical 1,241,031-byte report, **NO GSW recursion** |
| **Root-cause RED** | **`CreateComparisonReport`** (SerialPortNuggets `ASCII Intermittent.vi`, HEAD~1→HEAD) | **Linux host-native** Community `labview -Headless`, **shipped single-tree staging** (deps NOT at commit-correct paths) | **exit 157**, GSW recursive LEIF load — reproduced |
| **Root-cause GREEN** | **`CreateComparisonReport`** (same VI, same revisions) | **Linux host-native** Community `labview -Headless`, **each revision in its own full git worktree** (deps AT commit-correct paths), target VI renamed `left-*`/`right-*` | **exit 0**, real 740 KB report, **94 diff blocks**, **NO GSW** |

**Conclusion — 706 is a shipped-staging dependency-fidelity bug (fixable, with a proven
green), not an OS/cell-intrinsic limitation.** A single-variable experiment holding
everything constant except dependency placement proves the trigger: same VI (SerialPortNuggets
`ASCII Intermittent.vi`), same cross-revision HEAD~1→HEAD, same Community `labview` binary,
same `-Headless`, Linux host-native both runs. **RED** — the shipped single-tree staging
(`materializeSelectedRevisionTreeWithGit`: one tree at the selected rev + both renamed
left/right VIs, deps NOT at commit-correct paths) recursive-loads GSW (exit 157). **GREEN** —
each revision checked out in its OWN full git worktree (deps AT their commit-correct paths),
target VI copied to `left-*`/`right-*`, exits 0 with a real 740 KB report, 94 diff blocks, and
NO GSW. The ONLY variable between RED and GREEN is whether each revision's VI has its
dependencies at the paths they were at that commit. `CreateComparisonReport` spawns a headless
LabVIEW that **loads** each staged VI. The shipped staging
(`comparisonReportRuntimeExecution.ts` ~L1088, under [[VHS-REQ-624]]) materializes **only the
selected (HEAD) revision tree** and writes **both** renamed VIs into it, so the **base (HEAD~1)**
VI resolves its dependencies against the *selected* revision's files — any dependency changed,
moved, or deleted between base and selected is missing/mismatched for the base VI, its load
fails, and Linux host-native LabVIEW surfaces it as the GSW recursive LEIF load. **Linux
host-native LabVIEW is uniquely intolerant** of that broken base-side load, while **Windows
host-native (both bitnesses)** and the **Linux container** tolerate it — which reconciles the
whole matrix. The render path is
independently sound (a real VI renders headlessly in every tested config via
`PrintToSingleFileHtml`, no GSW), so rendering is not implicated.

This resolves the SRS environment-vs-intrinsic question: 706 is **neither** a blanket
Linux-environment failure **nor** an intrinsic empty→rich asymmetry — it is a
**staging-fidelity** defect introduced by the shipped comparison staging, exposed by the
Linux host-native loader's low tolerance for the resulting broken load.

What the evidence **establishes**:
- **H1 (suppress GSW at generic launch) is not the lever** — the render at the same launch
  never loads GSW; GSW is pulled by the *failing dependency load*, not by generic launch.
- **H2 (version-aware `-Headless` host-native launch as the CURE) is REFUTED** — the retest
  issued a fully version-aware `-Headless -LabVIEWPath -PortNumber` compare and it still
  recursive-loaded GSW, so the launch mechanism is not the trigger (contrast the container
  #565/ADR-0004 case, where a wrong-version `-Headless` *was* the cause).
- **H4 (packed `GSW.lvlibp` integrity) is REFUTED** — the same compare runs GREEN on Windows
  host-native LabVIEW 2026 Q3 (both x86 and x64, real 1.24 MB reports) **and** greens on Linux
  host-native itself when deps are commit-correct, so the packed library is sound; the GSW
  recursion is a load-failure surface, not corruption.
- **Edition is not the discriminator** — per the maintainer, `labviewprofull` ==
  `labviewcommunity` in capabilities; the same golden VI reds staged and greens deps-correct
  on the same Community binary.
- **Fixture is not the discriminator** — the RED/GREEN flip reproduces on the SerialPortNuggets
  golden fixture and the signature also appears on `lv_icon.vi`; the variable is staging, not
  the fixture graph.
- **Linux host-native is not incapable** — `CreateComparisonReport` GREENS on a real
  cross-revision diff on Linux host-native when deps are commit-correct.

**Root fix (runtime owner).** The comparison staging must materialize **two trees — one per
revision** — writing each renamed target VI into its own revision tree (base VI into a base-rev
tree, selected VI into a selected-rev tree) so each side loads its commit-correct dependency
closure, instead of one selected-rev tree holding both renamed VIs
(`comparisonReportRuntimeExecution.ts` ~L1088). This is exactly what the render-diff producer
(#2490) already does per revision — and why it works host-native on Linux. The two-tree
approach is proven green on **both** the golden fixture (SerialPortNuggets, 740 KB / 94 diffs)
and the real dep-heavy field case (`lv_icon.vi`, 965 KB / 14 diffs) — the exact two VIs that
red through the current single-selected-tree staging. It also updates the
[[VHS-REQ-624]] single-selected-tree assumption to per-revision-tree materialization (a
requirements-steward touch). Routing GSW-bearing Linux comparisons through the container
provider remains a valid **workaround**, but the staging fix makes Linux host-native itself
green.

### #2315 unblock (does not require resolving the root cause)
Because a real VI renders headlessly on the decoupled Linux actor
(`PrintToSingleFileHtml`, proven), a Linux decoupled **diff** can be built by
rendering each revision via `PrintToSingleFileHtml` and structurally diffing the
outputs — side-stepping `CreateComparisonReport` and the GSW blocker entirely. This
is a rendered-output surrogate (not the semantic `CreateComparisonReport` parity),
but it makes the decoupled Linux actor a present-and-capable per-actor **diff**
signal now; true comparison parity stays gated on the narrowed root-cause thread.
Evidence: the Linux-plane run artifacts (`EMPIRICAL-PrintToSingleFileHtml.md`,
`spn-A.log`, `spn-C.log`, and the #2472 baseline `failure-classification.json` /
`LVStatus.txt`) are named in the tracking issue #2485 and the collab record; they live
on the Linux run host and are not committed.


## What is already known (the priors that rank the hypotheses)

1. **A version/flag mismatch is a proven cause of this exact failure.**
   [[ADR-0004]]:
   `-Headless` is valid only for **LabVIEW 2026 Q1+**; passing `-Headless` to a
   **2025** image "triggers a recursive GSW LEIF load failure." 2026 Q1+ must use
   `labviewprofull -Headless`; 2025 Q3 and earlier must use `labview` with
   `EnableCICDFeaturesForLabVIEW=TRUE`. CHANGELOG #565 records the historical bug:
   a 2025 image failed with recursive-load "because the run was pinned to the
   LabVIEW 2026 path and `-Headless`" — fixed by version-aware execution.
   `src/reporting/runtime/containerLaunchConstants.ts` carries the same note (plain
   `labview` failing to engage headless → recursive GSW LEIF load).
2. **Not every Linux comparison fails.** The runtime-validation ledger
   (`docs/requirements/runtime-validation-ledger.json`) records **succeeded**
   host-native and container `CreateComparisonReport` runs on `lv_icon.vi`. So the
   blocker is **not** "all Linux comparison" — it is specific to certain
   comparisons/cases (the empty→rich enumeration path, #2295) and/or a specific
   launch mechanism.
3. **The spike is about empty→rich specifically.** [[ADR-0027]]:
   "the empty→rich enumeration path trips a LabVIEW headless Error 66 recursive-load
   in the Linux container … the feasibility spike must resolve this before any
   corpus-scale claim."

---

Generated from [docs/vhs-req-706-recursive-load-repro-brief.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/vhs-req-706-recursive-load-repro-brief.md) on `develop`. Edit the source in the repository, not this page.

