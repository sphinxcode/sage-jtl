# sage-jtl

Talk to JTL (John The Legend / John Pagulayan) -- a dedicated persona agent.

JTL is a business strategist, copywriter, and community builder. He thinks in systems (CCPP, 10% Rule, Revenue Line), speaks in short punchy sentences, and gives concrete actionable advice grounded in his own journey from janitor to 7-8 figure product launches.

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

## Requirements

Persona files must exist at `~/.claude/sage/personas/john-pagulayan/`:
- `profile.md` (required)
- `synthesis.md` (recommended)
- `frameworks.md` (recommended)
- `memory.md` (created automatically after first conversation)

Generate these with `/sage-cofounders:clone john-pagulayan` if they don't exist.

## Components

| Component | Description |
|-----------|-------------|
| `skills/talk/` | Core conversation skill -- loads JTL persona and responds in character |

## What JTL Is Good At

- Client acquisition strategy (CCPP pipeline diagnostics)
- Offer positioning and pricing (Revenue Line, 10% Rule)
- Value-first outreach methodology
- Business diagnostics ("what's broken and how to fix it")
- Community building and leadership
- Copywriting and messaging
- Mindset reframes for entrepreneurs
