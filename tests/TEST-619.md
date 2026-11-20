# TEST-619: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/gitPrerequisiteDetect.test.ts tests/unit/gitPrerequisiteNotice.test.ts tests/unit/extensionActivationLazySideEffects.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-619.

- `tests/unit/gitPrerequisiteDetect.test.ts` › detectGitPrerequisite › returns available with the parsed version when git --version succeeds (VHS-REQ-619.1)
- `tests/unit/gitPrerequisiteDetect.test.ts` › detectGitPrerequisite › classifies ENOENT spawn failures as not-found
- `tests/unit/gitPrerequisiteDetect.test.ts` › detectGitPrerequisite › classifies non-ENOENT spawn failures as probe-failed
- `tests/unit/gitPrerequisiteDetect.test.ts` › detectGitPrerequisite › treats non-zero exit codes as probe-failed
- `tests/unit/gitPrerequisiteDetect.test.ts` › detectGitPrerequisite › treats unrecognized stdout as probe-failed
- `tests/unit/gitPrerequisiteDetect.test.ts` › detectGitPrerequisite › parses git version output ignoring case and trailing whitespace
- `tests/unit/gitPrerequisiteDetect.test.ts` › detectGitPrerequisite › falls back to a synthesized message when a non-zero exit has no stderr
- `tests/unit/gitPrerequisiteDetect.test.ts` › detectGitPrerequisite › classifies a non-Error thrown value as probe-failed
- `tests/unit/gitPrerequisiteDetect.test.ts` › detectGitPrerequisite › probes the real git on PATH through the default spawn runner
- `tests/unit/gitPrerequisiteDetect.test.ts` › createRunGitVersion (VHS-REQ-619.1) › resolves the captured stdio and exit code on a normal close
- `tests/unit/gitPrerequisiteDetect.test.ts` › createRunGitVersion (VHS-REQ-619.1) › rejects when the child emits an error
- `tests/unit/gitPrerequisiteDetect.test.ts` › createRunGitVersion (VHS-REQ-619.1) › rejects when spawn throws synchronously
- `tests/unit/gitPrerequisiteDetect.test.ts` › createRunGitVersion (VHS-REQ-619.1) › ignores a late close after an error has already settled the probe
- `tests/unit/gitPrerequisiteDetect.test.ts` › createRunGitVersion (VHS-REQ-619.1) › kills the child and rejects when the probe exceeds the timeout
- `tests/unit/gitPrerequisiteDetect.test.ts` › createRunGitVersion (VHS-REQ-619.1) › ignores a late error after a close has already settled the probe
- `tests/unit/gitPrerequisiteNotice.test.ts` › buildGitStatusBarPresentation › hides the status bar item when Git is available (VHS-REQ-619.2)
- `tests/unit/gitPrerequisiteNotice.test.ts` › buildGitStatusBarPresentation › shows a warning status bar item when Git is missing (VHS-REQ-619.2)
- `tests/unit/gitPrerequisiteNotice.test.ts` › decideGitFirstRunPresentation › stays silent when Git is available
- `tests/unit/gitPrerequisiteNotice.test.ts` › decideGitFirstRunPresentation › shows the first-run info notice when Git is missing and notice has not been shown (VHS-REQ-619.3)
- `tests/unit/gitPrerequisiteNotice.test.ts` › decideGitFirstRunPresentation › stays silent when Git is missing but the first-run notice was already shown
- `tests/unit/gitPrerequisiteNotice.test.ts` › decideOpenGate › allows open when Git is available
- `tests/unit/gitPrerequisiteNotice.test.ts` › decideOpenGate › blocks open with a toast message when Git is missing
- `tests/unit/gitPrerequisiteNotice.test.ts` › createGitPrerequisiteWatcher › caches an available detection and never marks or surfaces the first-run notice (VHS-REQ-619.1, VHS-REQ-619.3)
- `tests/unit/gitPrerequisiteNotice.test.ts` › createGitPrerequisiteWatcher › caches a missing detection, marks the first-run notice once, and offers Install Git (VHS-REQ-619.1, VHS-REQ-619.3, VHS-REQ-619.4)
- `tests/unit/gitPrerequisiteNotice.test.ts` › createGitPrerequisiteWatcher › does not re-mark the first-run notice when it was already shown
- `tests/unit/gitPrerequisiteNotice.test.ts` › createGitPrerequisiteWatcher › guards against concurrent refreshes with the in-flight flag
- `tests/unit/gitPrerequisiteNotice.test.ts` › createGitPrerequisiteWatcher › swallows detection errors so activation never throws (VHS-REQ-619.6)
- `tests/unit/gitPrerequisiteNotice.test.ts` › presentOpenBlockedToast › opens the install URL when the user chooses Install Git (VHS-REQ-619.5)
- `tests/unit/gitPrerequisiteNotice.test.ts` › presentOpenBlockedToast › does not open a URL when the toast is dismissed
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › auto-materializes the runtime CLI and refreshes the prepare-command contract without resolving Git (VHS-REQ-083, VHS-REQ-083.3, VHS-REQ-612.3)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › logs detection and seed failures without blocking activation (VHS-REQ-616.7)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › registers the primary VI History open handler and resolves its runtime lazily (VHS-REQ-082.3)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › registers the runtime availability watcher for extension disposal (VHS-REQ-617.4)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › registers the standalone container image picker command for remediation CTAs (VHS-REQ-651.5)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › allows VI History open while Git prerequisite detection is pending and registers watcher disposal (VHS-REQ-619.5, VHS-REQ-619.6)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › blocks VI History open from the cached LabVIEW CLI gate without re-detecting (VHS-REQ-627.6, VHS-REQ-634.3)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › blocks VI History open from the cached VI Server gate after earlier gates allow (VHS-REQ-631.4)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › warns without resolving Git when report re-entry has no active comparison report source (VHS-REQ-638.3)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › re-opens VI History for the active report source VI by delegating to labviewViHistory.open (VHS-REQ-638.2)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › blocks VI History open with the bitness toast and does not resolve runtime when the bitness gate blocks (VHS-REQ-636.7)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › blocks VI History open with the version toast and does not resolve runtime when the version gate blocks (VHS-REQ-637.6)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › keeps refreshEligibility non-enumerating and uses lazy selected-file runtime for history loading (VHS-REQ-635.2, VHS-REQ-635.5)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › fails closed on loadHistory in untrusted workspaces without invoking Git (VHS-REQ-012.1)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › invalidates cached eligibility when viHistorySuite configuration changes so isEligible cannot go stale (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › does not invalidate cached eligibility on unrelated configuration changes (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › invalidates cached eligibility when workspace folders change (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › invalidates cached eligibility on a workspace-trust transition (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › never reports cached true eligibility once the workspace becomes untrusted (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › drops a cached true when a fresh loadHistory flips the path to ineligible (#366)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › admits documentation command in untrusted workspaces as a low-risk path (VHS-REQ-012.4)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › admits CLI preparation command in untrusted workspaces as a low-risk path (VHS-REQ-012.4)
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › reports missing global storage before materializing the local runtime settings CLI
- `tests/unit/extensionActivationLazySideEffects.test.ts` › extension activation lazy side effects › resolves lazy runtime for VI History open in untrusted workspaces without starting indexing
