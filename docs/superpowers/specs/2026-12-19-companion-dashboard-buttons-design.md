# Home Assistant Companion dashboard buttons

## Intent

Let Home Hub users open multiple Home Assistant dashboard views in the Android Companion app from the HA screen and the existing Home Assistant buttons widget.

## Goals and behavior

- Add configurable dashboard buttons with a name, emoji, group, and dashboard path or Home Assistant dashboard URL.
- Display and order these buttons alongside existing HA actions in the app and the existing buttons widget.
- Let each widget show all buttons or its manually selected buttons, as it already does for actions.
- Tapping a dashboard button launches the Companion app at that dashboard. Report a clear error when the app is unavailable.
- Preserve existing actions, settings, widget selections, grouping, and on/off behavior across an update.
- Exclude dashboard buttons from Home Assistant entity polling and service calls.

## Non-goals and constraints

- Do not add a separate dashboard widget, change Home Assistant server configuration, or modify unrelated integrations.
- Use the server selected in the Companion app. The Companion app must already be installed and configured.
- Support Android widget user-initiated launches without relying on a background activity start from a broadcast receiver.
- Preserve application ID and verify signing compatibility for updates. Do not uninstall the existing app or erase its data.

## Approaches

1. **Extend the existing HA action list with a dashboard button type (selected).** This reuses ordering, grouping, selection, and the existing widget.
2. Keep separate dashboard and action lists. This separates the models but complicates mixed ordering and widget selection.

## Verification

Check existing configuration decoding, dashboard path handling, action and dashboard dispatch, widget selection and grouped/ungrouped rendering. Build the debug APK in GitHub Actions and report any Android-device checks that cannot be run.
