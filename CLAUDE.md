# ASOMarketplace

A Claude Code plugin marketplace for App Store Optimisation (ASO) tooling.

## Purpose

Distributes reusable ASO skills as installable Claude Code plugins. Add the marketplace, then install individual plugins.

## Structure

```
.claude-plugin/
  marketplace.json          # Marketplace catalog
plugins/
  <plugin-name>/
    .claude-plugin/
      plugin.json           # name, description, version
    skills/
      <skill-name>/
        SKILL.md            # Skill definition (frontmatter + instructions)
        references/         # On-demand reference files
```

## Adding a plugin

1. Create `plugins/<name>-plugin/` following the structure above
2. Add an entry to `.claude-plugin/marketplace.json`
3. Validate: `claude plugin validate .`

## Plugins

| Plugin | Description |
|--------|-------------|
| **ios-aso-plugin** | Generate paste-ready ASO.md for iOS apps from Swift/SwiftUI codebase analysis |
