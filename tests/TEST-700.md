# TEST-700: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `0b1b7c1b1bf9d15f6e3a8e355b56f997e50b7509`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/fileLinuxValidationGapScript.test.ts tests/unit/issueStandardsTriageScript.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-700.

- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap parseArgs (VHS-REQ-700.1) › parses a full argument set
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap parseArgs (VHS-REQ-700.1) › defaults the repo and requires a run dir
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap parseArgs (VHS-REQ-700.1) › rejects an invalid repo slug and unknown arguments
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap parseArgs (VHS-REQ-700.1) › returns help without requiring a run dir
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap guards › validates repo slugs
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap guards › only allow-lists gh
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap readRunEvidence › reads provider, runtime state, and manifest entries
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap readRunEvidence › flags missing metadata without throwing
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap detectGap › treats an unexpected failure as a hard gap
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap detectGap › treats a matched expected-block failure as no gap
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap detectGap › treats success without a report as a hard gap
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap detectGap › files an observational gap when a note is supplied on a clean run
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap detectGap › reports no gap for a clean run with no note
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap composeIssueContent › embeds the run facts and references the validation issue
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap composeIssueContent › uses the operator note for an observational gap
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap composeIssueContent › frames an observational record as an observation, not a bug
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap composeIssueContent › keeps gap framing and the bug label for a hard gap
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap composeIssueContent › labels a win32 windows-container run as a Windows validation issue
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap composeIssueContent › labels a win32 host-native run as Windows (platform-driven, not provider-driven)
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap composeIssueContent › keeps the Linux label for a linux-container run
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap derivePlatformLabel › maps win32 to Windows and linux to Linux
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap derivePlatformLabel › falls back to the provider when platform is absent
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap derivePlatformLabel › defaults to Linux when platform and provider are unknown
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap fileIssue › builds gh issue create args with repo, title, labels, and body file
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap fileIssue › writes the body file and spawns gh on a real file
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap fileIssue › does not spawn on a dry run
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap fileIssue › throws when gh exits nonzero
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap main › files nothing for a clean run
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap main › files a hard gap end to end
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › accepts falsy input on the allow-list / repo-slug guards
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › assertAllowedExecutableCommand throws for a non-allow-listed command
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › parseArgs rejects a flag that is missing its value
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › marks metadata unreadable when report-metadata.json is malformed JSON
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › treats a lone failure-classification artifact as a hard gap
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › falls back to "unexpected outcome" and unknown manifest fields for sparse evidence
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › prints usage on --help without filing anything
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › composes but does not file on a dry run
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › fileIssue refuses an invalid repo slug on a non-dry run
- `tests/unit/fileLinuxValidationGapScript.test.ts` › fileLinuxValidationGap additional branch coverage (#2331) › fileIssue rethrows the spawn error when gh cannot be launched
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › parses defaults and accepts the issue as a positional argument
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › parses every value flag plus help and boolean toggles
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › rejects malformed argument combinations
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › returns usage text for --help without spawning or fetching
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › publishes the triage-summary JSON Schema via --schema without fetching or spawning (VHS-REQ-601)
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › builds issue and Docker standards commands with explicit profile and scope
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › captures issue metadata and standards artifacts from a tracked snapshot
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › pulls the default standards image after an inspect miss
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › fails fast when an explicit standards Docker image override is unavailable
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › tolerates non-JSON gh output and retains the issue-view stderr
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › reports pull-failed when the default standards image pull fails
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › reports pull-unverified when the post-pull inspect still fails
- `tests/unit/issueStandardsTriageScript.test.ts` › issue standards triage script (VHS-REQ-700.2) › retains the snapshot and marks success false when a standards step fails
- `tests/unit/issueStandardsTriageScript.test.ts` › runIssueStandardsTriage main CLI (VHS-REQ-700.2) › writes the rendered markdown to stdout and returns the exit code
- `tests/unit/issueStandardsTriageScript.test.ts` › runIssueStandardsTriage main CLI (VHS-REQ-700.2) › returns 1 and writes the error plus usage to stderr when triage throws
- `tests/unit/issueStandardsTriageScript.test.ts` › runIssueStandardsTriage main CLI (VHS-REQ-700.2) › falls back to process.stdout / process.stderr when no stream deps are supplied
- `tests/unit/issueStandardsTriageScript.test.ts` › runIssueStandardsTriage residual branch coverage (#2333) › renderMarkdown covers the title-less issue, absent image access, and image-inspect fallback arms
- `tests/unit/issueStandardsTriageScript.test.ts` › runIssueStandardsTriage residual branch coverage (#2333) › main stringifies a non-Error thrown during triage and still appends usage
