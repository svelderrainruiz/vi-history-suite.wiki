# TEST-600: evidence granularity: file

## Stimulus

Member commit: vi-history-suite `ffc3ebf4892d4d6b302e560b6f5aac63be26e2cd`. Run these steps in a clean checkout of it, on linux-x64:

1. `npm ci`
2. `npx vitest run tests/unit/publicDocSourceLinks.test.ts`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: VHS-REQ-600.

- `tests/unit/publicDocSourceLinks.test.ts` › public docs source and support link confidence › identifies the organization repository as the active public source home in README
- `tests/unit/publicDocSourceLinks.test.ts` › public docs source and support link confidence › identifies the organization repository in INSTALL without old personal repo as active source
- `tests/unit/publicDocSourceLinks.test.ts` › public docs source and support link confidence › points support issues to the organization repository in SUPPORT
- `tests/unit/publicDocSourceLinks.test.ts` › public docs source and support link confidence › references GitHub private vulnerability reporting without old personal repo in SECURITY
- `tests/unit/publicDocSourceLinks.test.ts` › public docs source and support link confidence › documents external Marketplace verification in maintainer operations
- `tests/unit/publicDocSourceLinks.test.ts` › public docs source and support link confidence › provides a post-publish reconciliation checklist for Marketplace verification
- `tests/unit/publicDocSourceLinks.test.ts` › public docs source and support link confidence › keeps first-time onboarding feedback structured around Marketplace/source/support link reports (VHS-REQ-600.6)
- `tests/unit/publicDocSourceLinks.test.ts` › public docs source and support link confidence › does not present old personal repo as active source or issue tracker in public docs
