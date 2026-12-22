# Soxoa product plugins for Claude

Thirteen Claude plugins, one folder each. Eleven connect Claude to one of Soxoa LLC's live remote MCP servers and add skills that teach Claude how to use it well. The other two, Soxoa Ops and Soxoa Growth, are skills only. Every tool name in every skill is checked against the live server by `scripts/check-plugins.mjs`.

| Plugin | Product | MCP server | Sign-in | Skills |
| --- | --- | --- | --- | --- |
| [`mentionedon`](mentionedon/) | MentionedOn: how AI assistants mention a local business | `https://mentioned-on.com/mcp` | None for 8 public tools; OAuth for 10 business tools | 10 |
| [`intakra`](intakra/) | Intakra: dated leads on a B2B team's tracked accounts | `https://intakra.com/mcp` | None for 5 public tools; OAuth for 13 workspace tools | 13 |
| [`soxoa`](soxoa/) | Soxoa: owner bottlenecks, decision rules and team comparison | `https://soxoa.com/mcp` | None for 4 tools; OAuth to save one company rule | 9 |
| [`postedly`](postedly/) | Postedly: fax and physical mail | `https://postedly.com/mcp/correspondence` | None for 1 drafting tool; OAuth for 26; you approve and pay per send | 12 |
| [`portravo`](portravo/) | Portravo: construction takeoffs and estimates | `https://portravo.com/mcp` | None for 6 tools; OAuth for 16 project tools | 11 |
| [`ocolta`](ocolta/) | Ocolta: document-review signals and summaries | `https://app.ocolta.com/mcp` | None for 2 tools; OAuth, bound to one existing purchase, for 3 | 6 |
| [`regsentry`](regsentry/) | RegSentry: website tracker and consent evidence | `https://regsentry.com/mcp` | None (8 public tools) | 6 |
| [`dokyumi`](dokyumi/) | Dokyumi: typed rows from documents | `https://dokyumi.com/mcp` | None for 2 tools; OAuth for 9 workspace tools | 4 |
| [`dibatto`](dibatto/) | Dibatto: episode planning and transcript review | `https://dibatto.com/mcp` | None for 3 tools; OAuth for 9 account tools | 3 |
| [`afterglow`](afterglow/) | Afterglow: practical organizing after a separation | `https://api.withafterglow.com/mcp` | None for 2 tools; OAuth for 3 checklist tools | 3 |
| [`vitalhound`](vitalhound/) | VitalHound: AI-agent readiness audits for public websites | `https://vitalhound.com/mcp` | None (2 public tools) | 4 |
| [`soxoa-ops`](soxoa-ops/) | Soxoa Ops: seventeen operating skills | None (skills only) | None | 17 |
| [`soxoa-growth`](soxoa-growth/) | Soxoa Growth: SEO, GEO and AEO checks and competitor teardowns | None (skills only) | None | 22 |

## Which address each plugin uses

Each plugin declares one server address, the same one its directory connector uses. Where a product has tools that work without an account, anyone gets those right away and customers sign in the first time an account tool is used. Postedly uses `/mcp/correspondence`, its address for listed connectors, which leaves out paper checks. Intakra also runs `https://intakra.com/api/mcp`, which demands sign-in when added; the plugin does not use it. Each plugin's README explains what it sends, what it gets back and what needs your approval.

## Install in Claude Code

```
/plugin marketplace add johnarndt/soxoa-claude-plugins
/plugin install mentionedon@soxoa-plugins
```

Swap `mentionedon` for any plugin name above. For a plugin with sign-in, run `/mcp`, pick the server and authenticate. To add only a connector without the skills, run `claude mcp add --transport http <name> <address>` with the name and address from the table above, or add the address under Customize > Connectors in Claude apps. Each plugin's README lists its tools, skills, what data it sends, and its privacy, terms and support links.

## Checking the plugins against the live servers

```
node scripts/check-plugins.mjs
```

The script needs Node 18 or newer and no dependencies. It parses every manifest and `.mcp.json`, confirms each server answers `initialize` (200, or 401 with a `WWW-Authenticate` challenge), fails if a skill names a tool the live server does not list (Postedly's list comes from its public server card), reports live tools that no skill mentions, and fails on any linked URL that does not return 200. It sends only `initialize` and `tools/list`, never `tools/call`.

Published by Soxoa LLC. MIT licensed.
