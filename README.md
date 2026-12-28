# Inertia Skills for Native

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/yashanand167/inertia-skills-/pulls)

Open-source agent skills for building [Inertia.js](https://inertiajs.com) apps that run natively on iOS and Android with [Inertia Native](https://github.com/inertia-native/inertia-native) and [Hotwire Native](https://native.hotwired.dev).

These skills give AI coding agents — Claude Code, Codex, Cursor, OpenCode, and other Agent Skills-compatible tools — accurate, practical guidance for working with `inertia-native`, so they can set up native navigation, bridge components, and framework bindings without guessing.

> **Status:** early development. The first skills are being written, and contributions are welcome.

## What the skills cover

- **Setup** — installing `inertia-native`, detecting the native app, and calling `initInertiaNative()` before `createInertiaApp`.
- **Native navigation** — push, pop, replace, and restore, plus modals, form redirects, error screens, and pull-to-refresh.
- **Bridge components** — `useBridgeComponent()` in React, Vue, and Svelte, including capability checks, callbacks, and reconnecting after `native:restore`.
- **Path configuration and lifecycle** — routing rules, handshakes, and common integration pitfalls.
- **Troubleshooting** — diagnosing browser-versus-native behavior and bridge issues.

## Repository structure

Skills follow the [Agent Skills](https://github.com/vercel-labs/skills) layout:

```text
inertia-skills/
├── skills/
│   └── <skill-name>/
│       └── SKILL.md
├── LICENSE
└── README.md
```

Each skill is self-contained, with YAML frontmatter (`name` and `description`) and focused instructions, examples, and references.

## Installation

Once skills are published in this repository, install them with the Agent Skills CLI:

```bash
npx skills add yashanand167/inertia-skills-
```

Or copy a skill folder into your agent's skills directory. For example, for Claude Code:

```bash
cp -r skills/<skill-name> .claude/skills/
```

No skills have been published yet. Watch this repository or open an issue to suggest what should come first.

## Contributing

Contributions are welcome — new skills, fixes, and clearer examples alike.

1. Fork the repository and create a branch.
2. Add a skill at `skills/<skill-name>/SKILL.md`.
3. Keep the skill focused and practical: use real `inertia-native` APIs, include runnable examples where useful, and verify behavior against the [Inertia Native docs](https://inertia-native.dev).
4. Open a pull request describing what the skill covers and who it helps.

If you are proposing a larger change or a new skill, opening an issue first is a good way to get feedback.

## License

Released under the [MIT License](LICENSE).

## Disclaimer

This is a community project and is not affiliated with the Inertia.js, Hotwire Native, or Inertia Native teams.
