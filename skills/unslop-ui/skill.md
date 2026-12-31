---
name: unslop-ui
description: UI design judgement for existing React Native and Expo codebases, covering spacing and typography. Use when reviewing or refining screens or components in an existing app, or when the user says its UI looks off, messy, inconsistent or AI-generated, or asks to polish a screen. Do not use for creating a new app or codebase from scratch. Not for web React, Swift or Kotlin.
---

# unslop-ui

Make screens look deliberate rather than generic. This skill applies only to an existing app/codebase: inspect and build on its established UI, conventions and components. Do not use it to create a new app or codebase from scratch. If there is no existing app code to inspect, this skill does not apply. Do not redesign, add features or change behaviour unless asked.

## Project compatibility

For React Native projects, with or without Expo.

Before making changes, read the app's `package.json` (in a monorepo, the one inside the app's folder):

- `expo` and `react-native`: Expo project.
- `react-native` only: bare project. Don't use Expo APIs.
- No `react-native`: stop, this skill doesn't apply.

If the project type is unclear, inspect further before changing anything. Check `app.json` or `app.config.js`, when present, for the target platforms (iOS, Android, web). If the app is web-only, this skill doesn't apply.

Use React Native components and styles, not HTML elements, DOM APIs or web-only CSS.

## Workflow

1. **Inspect.** Find theme files, tokens and shared components. Read several screens to learn the current conventions.
2. **Diagnose.** List the concrete problems, each with its file and why it hurts. For a new screen within the existing app, use its established conventions and decide the hierarchy and grouping first.
3. **Change.** Make the smallest change that solves each problem. If the cause is in a shared component or token, fix it there and check where else it is used.
4. **Verify.** Check long text, large system font size, a small screen, and each target platform. If you cannot run the app, say what is still untested.

## Common tells

| Tell | Fix |
|---|---|
| Same gap between everything | Tighter within a group, wider between groups |
| Every section wrapped in a card | Separate with space and headings first |
| Padding stacked across nested views | Give each inset a single owner |
| Many near-identical font sizes | Merge into a few clear roles |
| Bold everywhere | Reserve weight for what matters most |
| Fixed heights around text | Use padding and `minHeight` |

## Rules

- Reuse the app's tokens and components. Never introduce a second system.
- Keep font scaling enabled.
- Do not add platform-specific styles without an observed difference.
- Never claim something was visually verified if you did not see it.

## References

Read only what the task needs.

- `references/spacing.md`: padding, margin, gap, screen insets, modals and bottom sheets.
- `references/typography.md`: hierarchy, line height, truncation, font scaling, iOS and Android differences.