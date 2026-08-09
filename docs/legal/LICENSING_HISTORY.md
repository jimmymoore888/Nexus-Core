# Nexus Core Licensing History (Verified Facts)

## Verified commit history

1. **2026-07-29 05:01:43 -0400**  
   Commit: `cd4c71b9e1334cefd6c37ff65da431aea4b35c62`  
   Subject: `Create MUSIC-EXPRESSION.md for Nexus Core`  
   Clarification: this initial repository commit added many files beyond the
   subject wording.
   Verified facts:
   - Added root `LICENSE` file.
   - Added `package.json` with `"license": "Apache-2.0"`.
   - Added documentation containing Apache-2.0 licensing statements.

2. **2026-08-08 14:33:36 -0500**  
   Commit: `873ef4ead5b0e408cc2c59f971fe933c24bc82a0`  
   Subject: `Remove Apache license (#17)`  
   Verified facts:
   - Deleted root `LICENSE` file.
   - Repository history remained intact (deletion did not remove earlier commits).

3. **Current PR branch state (copilot/fixlicense-consistency)**  
   Verified facts:
   - `package.json` metadata is set to `"license": "UNLICENSED"` and
     `"private": true`.
   - Root `package-lock.json` package metadata is set to `"license": "UNLICENSED"`.
   - Root `LICENSE` now records current proprietary, agreement-gated terms for
     the current repository materials, with a GitHub Terms of Service exception.

## Repository-history and grant continuity statement

Deleting the former root license file did not rewrite repository history and
did not revoke rights that were validly granted to historical versions when
Apache-2.0 notices were present.

Current proprietary notices are prospective in scope and preserve continuity of
valid historical grants.
