# VPN Rules

Domain suffix lists for routing Claude services through a VPN.

## Claude

The list covers Claude Code, Claude Desktop, Claude web sign-in, and Claude-owned service hosts. Optional telemetry and unrelated package registries/CDNs are left out.

- File: [rules/Claude.list](rules/Claude.list)
- Raw URL: https://raw.githubusercontent.com/Amanelb/vpn-rules/main/rules/Claude.list

Shadowrocket rule:

```text
RULE-SET,https://raw.githubusercontent.com/Amanelb/vpn-rules/main/rules/Claude.list,PROXY
```
