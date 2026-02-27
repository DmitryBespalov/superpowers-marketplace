# Superpowers Marketplace (DmitryBespalov)

Personal fork of [obra/superpowers](https://github.com/obra/superpowers) with customized workflow preferences.

## Changes from upstream

- **brainstorming**: Fast-track mode when established patterns exist — batches questions, presents full design in one pass
- **writing-plans**: Auto-decides execution strategy (parallel agents vs subagent-driven) based on task dependencies — no user prompt
- **subagent-driven-development**: Strict review enforcement — every finding must be fixed completely

## Installation

```bash
/plugin marketplace add DmitryBespalov/superpowers-marketplace
/plugin install superpowers@dnb-superpowers-marketplace
```

## Updating

To pull upstream changes, update the fork, then:
```bash
/plugin update superpowers
```
