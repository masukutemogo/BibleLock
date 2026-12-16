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