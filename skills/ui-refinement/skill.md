---
name: ui-refinement
description: UI design judgement for React Native and Expo apps (typography, spacing, color, design systems). Use when building or reviewing screens or components. Not for web React, Swift or Kotlin.
---

## Project Compatibility

This skill is exclusively for Expo and React Native projects.

Before applying this skill:

1. Inspect the root package.json.
2. Check for `expo` and `react-native` dependencies.
3. Inspect app.json or app.config.js when available.
4. Identify whether the project targets iOS and Android.

### Restrictions

- Do not apply Expo-specific APIs to bare React Native projects.
- Do not use browser DOM APIs.
- Do not use HTML elements.
- Do not assume CSS support.
- Do not apply web-only implementation patterns.

If the project is web-only, do not apply this skill.
If the project type is unclear, inspect further before proceeding.