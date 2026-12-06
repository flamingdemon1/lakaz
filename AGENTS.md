# Instructions for every coding assistant

Read README.md, docs/handoff.md and docs/decision-log.md first. Use the latest card requirement once recorded. Respect the assigned branch and file ownership. Coordinate changes to shared interfaces and UI components before editing them.

Fixed stack: Expo + React Native + TypeScript; Supabase + PostgreSQL; ESP32 + Arduino IDE (C++). Ask Shihad before changing the stack or adding a dependency. All implementation, design and assets must start after kick-off; do not copy prebuilt competition work.

Prioritise ESP32 event → Supabase → carer app → persisted acknowledgement. Use sample events for parallel work only and label simulated fallback in the demo. A real Mauritian dataset must power a visible feature. Use the app's shared theme and reusable components.

Preserve teammates' work and history. Keep secrets out of public Git, the mobile bundle and logs; use placeholder-only env examples. Verify the smallest actual flow and commit a reviewed checkpoint on your assigned branch. Stop after two similar failures or about two minutes without meaningful progress; report the exact error and what you need. Add each actual AI tool and its use to the README.

## New-thread continuity

Read root HANDOFF.md before continuing an earlier thread. It records the verified revision, known documentation differences, demo assets and unresolved APK investigation. Check current Git and deployment state before treating historical reports as fresh verification. Update HANDOFF.md when a material decision, blocker or verified outcome changes. Keep credentials and private wearer data out of the handoff.

For documentation-only continuity work, use a dedicated branch and PR, preserve local/staged implementation edits and leave the PR for Shihad to review before merging.
