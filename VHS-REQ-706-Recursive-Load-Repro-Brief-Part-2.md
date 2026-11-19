# [[VHS-REQ-706]] — Linux-headless recursive-load: failure-signature & reproduction brief (part 2 of 2)

## Ranked hypotheses (as of the baseline — now largely resolved by the Empirical result above)

> These were the pre-reproduction rankings. The **Empirical result** section above has
> since PROVEN the root cause via a single-variable staging experiment (plus the host-native
> retest and the Windows both-bitness cross-check): the render path is sound (H1's
> suppress-GSW-at-launch is not the lever), **H2 (launch mechanism / version-flag) is REFUTED
> as the cure** (a version-aware `-Headless` host-native compare still recurses), and **H4
> (packed-lib integrity) is REFUTED** (the same compare greens on Windows host-native both
> bitnesses AND on Linux host-native when deps are commit-correct). The actual root cause is a
> **shipped-staging dependency-fidelity bug** — the single-tree staging drops each revision's
> deps from their commit-correct paths, and Linux host-native LabVIEW is uniquely intolerant of
> the resulting broken load. Retained as the record of how the reproduction was scoped.

### H1 — Suppress the GSW (Getting Started Window) load at headless launch (TOP, highest-leverage)
The recursion is GSW loading itself; if headless launch can start LabVIEW **without**
loading `GSW_MainPanel`, the recursion never happens.
- **Confirm:** find a GSW-suppression control — a LabVIEW `.ini` token (e.g. a
  `showWelcomeOnLaunch=False` / "skip Getting Started" style key), a launch arg, or
  an env — set it for the headless launch, rerun; comparison proceeds.
- **Refute:** GSW load cannot be suppressed, or suppressing it still trips the
  recursion.
- **Why top:** it targets the proven proximate cause (GSW self-load) and is the most
  likely durable fix.

### H2 — Launch mechanism / version-flag mismatch (HIGH, cheapest check)
[[ADR-0004]] + CHANGELOG #565 show the exact "recursive GSW LEIF load" is what a
wrong-version `-Headless` produces; the native run may be engaging the GSW load path
the wrong way.
- **Confirm:** from the captured invocation, verify the run uses `labviewprofull
  -Headless` for 2026 x64 (not plain `labview`, not a 2025 path with `-Headless`).
  A mismatch that engages the interactive GSW path is the cause.
- **Refute:** the invocation is already correct version-aware **and** it still
  recurses. **CONFIRMED REFUTED (2026-07-27 retest):** the shipped runtime issued
  `labview … -Headless -LabVIEWPath …/LabVIEW-2026-64/labview -PortNumber 3363` and it
  STILL recursive-loaded GSW — so a version-aware launch is not the cure; weight moves to H4.
- **Cheapest:** the baseline already captured the invocation; this is an inspection.

### H3 — Linux-headless / no-display artifact
GSW is a GUI dialog; with no display it may recurse where a real/virtual display lets
it load once.
- **Confirm:** rerun under `xvfb` / a display (per `docs/maintainer-operations.md`);
  it proceeds.
- **Refute:** it recurses identically with a display present.

### H4 — Packed `GSW.lvlibp` integrity / build mismatch — REFUTED
The packed-lib self-recursion was hypothesized to be a corrupt or version-mismatched
`GSW.lvlibp`. **Refuted:** the same packed lib loads and compares cleanly on Windows
host-native LabVIEW 2026 Q3 (both bitnesses) **and** on Linux host-native itself when each
revision's dependencies are at their commit-correct paths (the single-variable GREEN). The
GSW recursion is the **surface of a failed dependency load**, not corruption — see the proven
root cause (staging dependency-fidelity) in the conclusion.

### Refuted by the on-box baseline (do NOT spend cycles here)
- **Fixture-specific GSW dependency** — the recursion is a dependency-load failure surfaced
  as GSW, not a fixture-graph cycle: the RED/GREEN flip reproduces on the SerialPortNuggets
  golden fixture (and the signature also appears on `lv_icon.vi`), with staging fidelity the
  only variable.
- **Intrinsic empty→rich asymmetry as the proximate cause** — the failure is at launch
  (`durationMs 623`–`1583`), before comparison content is enumerated, so empty→rich content
  is not the trigger. (The SRS environment-vs-intrinsic question resolves to a **staging
  dependency-fidelity** bug — neither an environment-intrinsic nor a content-intrinsic
  failure.)


## Scoped reproduction checklist (for the native-runtime plane)

> Historical scoping record — the root cause is now **proven** (staging dependency-fidelity;
> see the Outcome). Items retained for provenance; H1/H3/H4 steps are moot now that the
> single-variable experiment isolated the cause.

1. **Confirm the invocation** (H2): from the captured baseline, record the exact
   LabVIEWCLI executable / `-Headless` flag / `EnableCICDFeaturesForLabVIEW` /
   version / bitness. Cheapest signal first.
2. **GSW-suppression attempt** (H1): locate + set a GSW/Getting-Started skip
   (`.ini` token / launch arg / env), rerun; proceeding ⇒ the fix.
3. **`xvfb` / displayed rerun** (H3): proceeding ⇒ headless-no-display artifact.
4. **Windows host-native headless cross-check** — **DONE, GREEN (both bitnesses).**
   `CreateComparisonReport` on `lv_icon.vi` (5376833→fc09736) succeeded on Windows
   host-native LabVIEW 2026 Q3 x64 and x86 (real 1.24 MB reports, no GSW recursion) ⇒ the
   packed lib is sound and the failure is not OS-independent; combined with the Linux
   deps-correct GREEN, the cause is **staging dependency-fidelity**, not a packed-lib issue.
5. **`GSW.lvlibp` integrity** (H4): compare/repair the packed lib if H1–H3 do not
   resolve it.
6. Record each result as honest ledger evidence (present-but-blocked, per the
   decoupled producer pattern) so the spike's conclusion is reproducible.


## Outcome (root cause proven 2026-07-27)

See **Empirical result** above. Net: 706 is a **shipped-staging dependency-fidelity bug**. A
single-variable experiment (same VI, same cross-revision, same Community `labview`, same
`-Headless`, Linux host-native) flipped RED→GREEN on the one variable of whether each
revision's dependencies sit at their commit-correct paths: the shipped single-tree staging
(deps displaced) recursive-loads GSW (exit 157); each revision in its own full git worktree
(deps commit-correct) exits 0 with a real 740 KB / 94-diff report and no GSW. The host-native
retest reproduced the recursion with a fully version-aware `-Headless` launch (**H2 refuted as
the cure**), and the Windows host-native 2026 Q3 cross-check ran the same compare GREEN on both
bitnesses while Linux host-native also greens deps-correct (**H4 refuted** — the packed
`GSW.lvlibp` is sound). Edition is not the cause (`labviewprofull` == `labviewcommunity`), nor
the fixture, nor is Linux host-native intrinsically incapable. `CreateComparisonReport` spawns
a headless LabVIEW that loads each staged VI; when deps are displaced the load fails and Linux
host-native LabVIEW is uniquely intolerant of it (surfacing GSW recursion), while Windows
host-native and the Linux container tolerate the same broken load. Forward paths:
- **Unblock #2315 now** — build the decoupled Linux diff from per-revision
  `PrintToSingleFileHtml` renders + a structural diff (rendered-output surrogate; ships a
  present-and-capable per-actor diff signal without the blocker). [Done: #2490.] This mirrors
  NI's **blessed render-then-diff mechanism** — `PrintToSingleFileHtml` + `vidiff`
  (`resources/labview-cli-operations/vidiff/`, vendored byte-for-byte via #2488 from
  `ni/labview-for-containers`) — which renders each VI then diffs the outputs, side-stepping
  `CreateComparisonReport` (and GSW) entirely.
- **Root fix (runtime owner)** — the comparison staging (`materializeSelectedRevisionTreeWithGit`
  → one tree at the selected rev + both renamed VIs, `comparisonReportRuntimeExecution.ts`
  ~L1088) must instead materialize **two trees, one per revision**, writing each renamed target
  VI into its own revision tree (base VI into a base-rev tree, selected VI into a selected-rev
  tree) so each side loads its commit-correct dependency closure — exactly what render-diff
  (#2490) already does per revision, and why it works host-native on Linux. Proven green on
  **both** the golden fixture (SerialPortNuggets, 740 KB / 94 diffs) and the dep-heavy field
  case (`lv_icon.vi`, 965 KB / 14 diffs). This also updates
  the [[VHS-REQ-624]] single-selected-tree assumption to per-revision-tree materialization (a
  requirements-steward touch). Routing GSW-bearing Linux comparisons through the container
  provider remains a valid **workaround**, but the staging fix makes Linux host-native itself
  green.

---

Generated from [docs/vhs-req-706-recursive-load-repro-brief.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/vhs-req-706-recursive-load-repro-brief.md) on `develop`. Edit the source in the repository, not this page.

