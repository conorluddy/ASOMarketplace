# ASO Marketplace

A Claude Code plugin marketplace for App Store Optimisation (ASO) tooling.

## Install

```bash
/plugin marketplace add https://github.com/conorluddy/ASOMarketplace
```

## Plugins

| Plugin | Description |
|--------|-------------|
| **ios-aso-plugin** | Generate paste-ready English (U.S.) ASO.md for an iOS app by scanning its Swift/SwiftUI codebase — App Name, Subtitle, Keywords, Promotional Text, Description, category, screenshot captions, IAP names, and research notes |

## Usage

```bash
/plugin marketplace add https://github.com/conorluddy/ASOMarketplace

/plugin install ios-aso-plugin
```

Then in any iOS project, activate the skill:

```
/ios-aso
```

## Adding a plugin

```
plugins/<name>-plugin/
├── .claude-plugin/
│   └── plugin.json       # name, description, version
└── skills/
    └── <skill-name>/
        ├── SKILL.md       # Skill definition (frontmatter + instructions)
        └── references/    # On-demand reference files
```

Add an entry to `.claude-plugin/marketplace.json`, then validate with `claude plugin validate .`.
