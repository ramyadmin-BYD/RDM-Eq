# RDM Eq project status

## 2026-12-20 (Africa/Cairo) · Distribution bridge preparation

**OWNER:** Approved local preparation and testing in a separate worktree, then approved committing and opening a draft PR for review. Merge, signing, release publication and visibility changes require separate approval.

- Branch `codex/eq-distribution-bridge` at `c2dc231` (verified remote `main`). The draft PR scope is `app/build.gradle.kts`, `CLAUDE.md` and this handoff. The original checkout remained clean at `d0473c4`.
- The bridge updater uses `ramyadmin-BYD/RDM-Eq-releases`. The application ID and signing configuration are unchanged. The published version baseline stays in `version.properties`; the release tooling bumps it during an approved release.
- Local Gradle tests passed (47/47). An unsigned release APK built with the test overrides `1.3.1` and version code `6`. The release BuildConfig and APK metadata confirmed the feed and application identity respectively.
- Pending: draft PR review, merge approval, approved signing and publication to the two channels, and on-device verification of the upgrade from v1.3.0 and a subsequent update through the new feed. The distribution repository has zero releases.
