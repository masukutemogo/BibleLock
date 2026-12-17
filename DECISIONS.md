# Decision Log

Each entry records a decision, the alternatives considered, and the reason.

## 001: Project setup
- **Date:** 2026-12
- **Decision:** Native Android app in Kotlin with Jetpack Compose. Package
  name `com.pishongroup.biblelock`. Minimum SDK 26. Kotlin DSL for Gradle.
- **Alternatives:** Flutter or React Native (cross-platform); older Views UI.
- **Reason:** The core features (app blocking, scheduling, Do Not Disturb)
  need deep Android system access, so native is the safest choice. Compose is
  the current recommended UI toolkit. Minimum SDK 26 covers about 99% of
  devices. May change after the Stage 0 feasibility research.

Decision log, Stage 0
Decision	Alternatives	Reason
Block via UsageStats + own gate activity (A)	Accessibility, screen pinning, Device Owner	Only option that is Play-compliant, automatic, and consistent with the never-trap rule
Fail-open after crash or reboot	Resume blocking automatically	A user trapped after a crash is worse than a missed session
Exact alarm start, WorkManager as safety net	WorkManager only	WorkManager timing is deferrable on aggressive OEMs
One translation and no widgets in V1	Full reader feature set	Controls scope; blocker is the risky core

Decision log, Stage 1 (DECISIONS.md-ready)
Decision	Alternatives	Reason
Block via UsageStats + gate Activity under SAW exemption, with tiered fallback	Pure overlay; notification-only; Accessibility Service	Automatic, revocable, honest, avoids screen-reading permission
DND via explicit AutomaticZenRule behind an interface, spike first	setInterruptionFilter; skip DND	Android 15+ no longer allows global DND changes; a rule has a clean undo
Exact alarm with degrade path	WorkManager-only; USE_EXACT_ALARM	User-granted permission fits a non-alarm app; WorkManager is deferrable
Treat UI localisation and scripture licensing as separate problems	Machine-translate everything	Scripture is copyrighted; translation can't fix a licence
V1 text is KJV only, behind a pluggable translation interface	Import SA translations now	No licence yet; reduces risk and scope
Propose minSdk 29 (pending your answer)	Keep 26	Untestable below 29 on your hardware; removes two legacy code paths

Decision log, Stages 1 to 2
Decision	Alternatives	Reason
minSdk 29 (approved)	26	Can't test below 29 on your hardware; background-launch rules start at 29; removes a legacy DND path
UI languages: en, plus af and zu as drafts; scripture KJV only	Import SA translations; machine-translate scripture	Avoids copyright; scripture can't be fixed by translation
D1 UsageStats + gate Activity under SAW, tiered fallback (approved)	Accessibility, pinning, pure overlay	Automatic, revocable, honest, no screen-reading permission
D2 AutomaticZenRule behind an interface, spike first (approved)	setInterruptionFilter only	Android 15+ forbids global DND changes
D3 Exact alarm with degrade path (approved)	WorkManager only, USE_EXACT_ALARM	User-granted permission fits a non-alarm app
D4 (proposed) :domain + :app	Single module; full multi-module	Compiler-enforced boundary, fast tests, low overhead
D5 (proposed) Separate read-only Bible DB, user DB, DataStore settings	One database	Isolates licences, simplifies backup, avoids content migrations
D6 (proposed) Boot-marker + elapsed-time check, fail-open on mismatch	Resume sessions after restart	A trapped user is worse than a missed session
D7 (proposed) No INTERNET, backups off in V1	Default manifest	Verifiable privacy claim for faith-linked data