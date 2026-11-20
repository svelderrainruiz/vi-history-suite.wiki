# TEST-632: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `790c6451eb27c086d7f3b92adf2392fc8827992b`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/labviewInstallCatalog.test.ts tests/unit/runtimeAutoDetect.test.ts tests/unit/comparisonRuntimeLocator.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-632.

- `tests/unit/labviewInstallCatalog.test.ts` › labviewInstallCatalog (VHS-REQ-632) › keeps the catalog free of VS Code, filesystem, and child-process dependencies (VHS-REQ-632.5)
- `tests/unit/labviewInstallCatalog.test.ts` › labviewInstallCatalog (VHS-REQ-632) › enumerates supported host LabVIEW years newest first within the bounded range (VHS-REQ-632.1)
- `tests/unit/labviewInstallCatalog.test.ts` › labviewInstallCatalog (VHS-REQ-632) › builds Linux install directory names with quarterly forms before the plain form (VHS-REQ-632.1)
- `tests/unit/labviewInstallCatalog.test.ts` › labviewInstallCatalog (VHS-REQ-632) › produces Linux install candidates including the quarterly directories the locator scans (VHS-REQ-632.1)
- `tests/unit/labviewInstallCatalog.test.ts` › labviewInstallCatalog (VHS-REQ-632) › exposes the shared, version-independent Linux LabVIEW CLI launchers and LVCompare path (VHS-REQ-632.1)
- `tests/unit/labviewInstallCatalog.test.ts` › labviewInstallCatalog (VHS-REQ-632) › builds Windows LabVIEW folder-name variants for a year (VHS-REQ-632.1)
- `tests/unit/labviewInstallCatalog.test.ts` › labviewInstallCatalog (VHS-REQ-632) › emits Windows executable candidates x64-before-x86 across both Program Files roots (VHS-REQ-632.1)
- `tests/unit/labviewInstallCatalog.test.ts` › labviewInstallCatalog (VHS-REQ-632) › resolves the canonical 32-bit shared Windows LabVIEW CLI path (VHS-REQ-632.1, VHS-REQ-632.4)
- `tests/unit/labviewInstallCatalog.test.ts` › labviewInstallCatalog (VHS-REQ-632) › honors custom Program Files roots for the shared CLI and LVCompare paths (VHS-REQ-632.1)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › detects Windows host installations through filesystem/PATH probing and prefers x64 within a year (VHS-REQ-616.1, VHS-REQ-616.6)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › falls back to docker when no host LabVIEW is installed but docker is on PATH (VHS-REQ-616.6)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › detects docker when its Windows PATH segment is quoted (VHS-REQ-616.6)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › reports no runtime when neither LabVIEW nor docker is present (VHS-REQ-616.6)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › detects Linux LabVIEW and the shared /usr/local/bin LabVIEWCLI launcher through filesystem/PATH probing (VHS-REQ-616.1, issue #346)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › detects the shared nilvcli launcher when the /usr/local/bin symlink is absent (issue #346)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › falls back to a per-version labviewcli sibling when no shared launcher exists
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › reports Linux LabVIEW without a CLI path when no LabVIEWCLI launcher is present
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › detects a Linux quarterly install directory (LabVIEW-<year>Q1-64) (VHS-REQ-632.2, issue #352)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › detects a Windows install at a year not in the legacy locator list (VHS-REQ-632.2)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › only checks docker on macOS through PATH probing because LabVIEW host comparison is unsupported (VHS-REQ-616.1)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › honors ProgramFiles environment overrides on Windows
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › pickPreferredHostInstallation returns undefined for empty input and prefers higher years (VHS-REQ-616.6)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › falls back to the process platform, fs, and env when no deps are injected (VHS-REQ-616)
- `tests/unit/runtimeAutoDetect.test.ts` › runtime auto-detect (VHS-REQ-616) › pickPreferredHostInstallation keeps the first of two same-year same-bitness installs (VHS-REQ-616.6)
- `tests/unit/comparisonRuntimeLocator.test.ts`
