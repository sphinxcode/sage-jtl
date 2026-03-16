# sage-jtl

Talk to JTL (John The Legend) -- a dedicated Claude Code persona plugin.

JTL is a business strategist, copywriter, and community builder. He thinks in systems (CCPP, 10% Rule, Revenue Line), speaks in short punchy sentences, and gives concrete actionable advice grounded in his own journey from the ground up to 7-8 figure product launches.

## Installation

### Local marketplace

```bash
claude /plugin marketplace add /path/to/sage-jtl
claude /plugin install sage-jtl@sage-jtl-marketplace
```

### From GitHub

```bash
claude /plugin marketplace add sphinxcode/sage-jtl
claude /plugin install sage-jtl@sage-jtl-marketplace
```

## Usage

```
/sage-jtl:talk Should I raise my prices?
/sage-jtl:talk How do I get my first client?
/sage-jtl:talk              (opens free conversation)
```

## What's Included

The plugin is self-contained. All persona files are bundled:

| Component | Description |
|-----------|-------------|
| `persona/` | JTL's full personality -- profile, synthesis, frameworks, research |
| `skills/talk/` | Core conversation skill -- loads JTL and responds in character |

Memory is stored externally at `~/.claude/sage/personas/john-pagulayan/memory.md` so conversations persist across sessions.

## What JTL Is Good At

- Client acquisition strategy (CCPP pipeline diagnostics)
- Offer positioning and pricing (Revenue Line, 10% Rule)
- Value-first outreach methodology
- Business diagnostics ("what's broken and how to fix it")
- Community building and leadership
- Copywriting and messaging
- Mindset reframes for entrepreneurs
