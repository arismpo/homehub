# Companion Dashboard Buttons Implementation Plan

> **For agentic workers:** Use the executing-plans skill. Track implementation and verification before publishing.

**Goal:** Open configurable Home Assistant dashboards in the Companion app from the HA screen and existing HA buttons widget.

**Architecture:** Extend existing HA actions with a backward-compatible dashboard type and path. Persist it in the existing configuration, show it in both existing action lists, and use Android activity pending intents for widget navigation while preserving entity actions.

**Tech Stack:** Kotlin, Android, Jetpack Compose, RemoteViews, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-12-19-companion-dashboard-buttons-design.md`

## Global Constraints

- Preserve the application ID, existing debug signing key, existing saved settings and widget selections.
- The dashboard opens in the Companion app; do not invoke HA services or poll entities for dashboard actions.
- Widget navigation must be initiated by an activity PendingIntent, not an activity launch from a background receiver.
- Do not uninstall the installed app.

## Review Focus

- Existing actions without new fields deserialize and execute unchanged.
- Missing Companion app reports a useful error without crashing.
- Full dashboard URL and relative path yield the intended dashboard deep link.
- Grouped and ungrouped widget selections handle both action types.
- An all-actions widget includes new dashboards; manual selections remain unchanged.

## Tasks

### 1. Models, configuration, and dashboard navigation

**Files:** `Models.kt`, `HaSettings.kt`, a small navigation helper, Android manifest, tests under `app/src/test`.

- [ ] Add tests for old JSON, dashboard JSON round-trip, accepted dashboard URL/path conversion, and malformed inputs.
- [ ] Extend HA actions with an optional dashboard path; treat missing path as an existing entity action.
- [ ] Add dashboard creation, editing, validation, emoji, grouping and ordering in HA settings.
- [ ] Implement Companion deep link creation and a clear missing-app error.

### 2. App and widget dispatch

**Files:** `HaScreen.kt`, `HaWidgets.kt`, `HubWidgets.kt`, `HubListService.kt`, `WidgetConfigActivity.kt`, manifest and any needed activity.

- [ ] Ensure dashboard actions are excluded from entity polling and entity state coloring.
- [ ] Show and open dashboards in the HA screen while preserving normal actions.
- [ ] Preserve widget grouping and selection; use an activity PendingIntent for user-initiated dashboard launches and preserve switch action dispatch.
- [ ] Verify grouped and ungrouped mixed widgets, missing Companion app, existing widget selection, and dashboard-only configurations.

### 3. Build and publish

**Files:** `project.zip`, GitHub workflow as needed.

- [ ] Run available automated checks and build the Android APK; if local SDK is unavailable, use GitHub Actions and disclose device-test limits.
- [ ] Repack the project ZIP without changing the application ID or signing key; increment the version as appropriate.
- [ ] Review changes, commit, push with user authorization, inspect the workflow and published release, and report the APK URL.
