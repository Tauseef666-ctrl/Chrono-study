# Good First Issues

Starter tasks grounded in the current repository. Each one is small, self-contained and
verifiable from files in this repo — no new product features required.

Suggested labels: `good first issue`, plus the category label noted per item.

---

## 1. Fix release workflow manual-dispatch tag handling

**Category:** CI / GitHub Actions (`ci`)

**Where:** [`.github/workflows/release.yml`](../.github/workflows/release.yml)

**Why:** The workflow declares a manual `workflow_dispatch` input named `tag` ("Release tag
(for example v1.0.0)"), but:

- The **Collect APK** step names the artifact with
  `VERSION="${GITHUB_REF_NAME:-v${{ github.event.inputs.tag }}}"`. On a manual run from
  `main`, `GITHUB_REF_NAME` is `main` (not the input), so the APK is named
  `chrono-study-main.apk`.
- The **Publish GitHub Release** step is guarded by
  `if: startsWith(github.ref, 'refs/tags/v')`. A manual dispatch from a branch never
  satisfies that condition, so the release step is always skipped.

**Acceptance criteria:**

- Decide and document the intended behaviour: either manual dispatch is artifact-only (and
  the input/description is corrected or removed), or the workflow uses the supplied tag to
  build and name the APK and publish the release.
- Keep tag-push releases (`v*`) working, including `generate_release_notes` and APK upload.
- No secrets or keystores are committed; debug-key fallback behaviour is preserved.

---

## 2. Align app version metadata with the latest release

**Category:** Build / release hygiene (`good first issue`, `build`)

**Where:** [`app/build.gradle.kts`](../app/build.gradle.kts) (`versionCode = 1`,
`versionName = "0.1.4"`)

**Why:** The repo already has tags and GitHub releases through `v0.1.7` (latest release
published 2026-10-18), while the Gradle module still reports `versionName = "0.1.4"` and
`versionCode = 1`. Installing a `v0.1.7` build reports the older version, and Android uses
`versionCode` for upgrades.

**Acceptance criteria:**

- Update `versionName`/`versionCode` to match the current release track, or add a short
  release checklist in [`CONTRIBUTING.md`](../CONTRIBUTING.md) / [`README.md`](../README.md)
  explaining how version metadata is bumped before tagging.
- If the version is bumped, ensure `./gradlew testDebugUnitTest` and
  `./gradlew assembleDebug` still pass (or state that CI will verify if run locally is not
  possible).
- Do not fabricate release notes or metrics.

---

## 3. Add real app screenshots to `docs/assets` and the README

**Category:** Documentation (`good first issue`, `documentation`)

**Where:** [`docs/assets/`](assets), [`README.md`](../README.md)

**Why:** The README now includes one real dashboard screenshot (`docs/assets/screenshot.png`),
but it still describes the landscape clock, focus timer, planner, analytics and themes without
showing those screens.

**Acceptance criteria:**

- Capture screenshots from a real debug build on a device or emulator (not mockups or edited
  UI), e.g. landscape clock, focus timer, planner and analytics.
- Store them under `docs/assets/` with descriptive filenames and reference them from the
  README with meaningful alt text.
- Keep file sizes reasonable and avoid showing personal study data if any exists on the
  device.

---

## 4. Add unit tests for backup/restore validation

**Category:** Testing (`good first issue`, `tests`)

**Where:** [`app/src/main/java/com/chronostudy/app/data/backup/BackupRepository.kt`](../app/src/main/java/com/chronostudy/app/data/backup/BackupRepository.kt)

**Why:** Backup import/export is a user data safety boundary, but the existing unit test
suite covers only domain logic (`domain/timer`, `domain/stats`, `domain/util`). In
`BackupRepository.importJson`, the following behaviours have no tests:

- malformed JSON returns `ImportResult(success = false, ...)` instead of throwing;
- a `formatVersion` newer than `BackupData.CURRENT_FORMAT_VERSION` is rejected;
- validation rejects blank subject/chapter names and negative session durations;
- `MERGE` vs `REPLACE` import strategies and settings application.

**Acceptance criteria:**

- Add focused tests covering the validation/error paths above (extract pure validation or
  serialization helpers if that makes them testable without Android; the project already
  includes Robolectric and coroutine test dependencies).
- Tests are deterministic and pass via `./gradlew testDebugUnitTest` (note in the PR if you
  could not run them locally).
- No production behaviour changes beyond making validation testable.

---

## 5. Refresh README roadmap and CHANGELOG to match shipped code and releases

**Category:** Documentation (`good first issue`, `documentation`)

**Where:** [`README.md`](../README.md), [`CHANGELOG.md`](../CHANGELOG.md)

**Why:** Both documents lag behind the repository:

- `CHANGELOG.md` contains only `[Unreleased]` and `[0.1.0]` (2026-10-12), while tags and
  releases exist for `v0.1.1` through `v0.1.7`.
- The README Roadmap still leaves every feature unchecked, although implementation files
  exist for the data layer (`data/local/`), timer engine (`domain/timer/SessionTimer.kt`),
  landscape clock/auto-dim (`ui/clock/ClockScreen.kt`), focus/break timers and alerts
  (`ui/focus/`, `alert/`, `notification/`), planner/history/analytics/library
  (`ui/planner`, `ui/history`, `ui/analytics`, `ui/library`), backup/restore
  (`data/backup/BackupRepository.kt`) and the clock widget (`widget/ClockWidgetProvider.kt`).

**Acceptance criteria:**

- Add changelog entries for the released versions using the actual git tags/commits and
  release notes for source material — no invented features, numbers or dates.
- Check off roadmap items in the README only when the corresponding code is present and
  tested; keep partial or unverified items (e.g. accessibility pass) open with a short note.
- Keep links valid and preserve the existing Keep a Changelog / SemVer headings.

---

_Maintainers: add the `good first issue` label when creating these as GitHub issues, and
link the relevant files/lines in the issue body so contributors can start without guessing._
