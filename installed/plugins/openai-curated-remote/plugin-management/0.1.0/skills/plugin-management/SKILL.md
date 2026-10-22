---
name: plugin-management
description: Discover available plugin capabilities or inspect and change plugin settings
  when the user requests it.
---

# Plugin Management
Inspect currently available tools and installed capabilities before proposing an installation. Use the tool search or metadata discovery provided in this environment; do not assume search_plugins or suggest_plugins exists.
Distinguish installed, connected, authorized and callable. Use actual permission and dependency tools when provided. Installation, removal and permission changes require the corresponding user request and supported tool contract; do not infer authorization from mere usefulness.
Preserve unrelated plugins and settings. Report the actual operation result rather than treating a suggestion or pending setup as completed installation.
