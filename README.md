# Infrastructure Preferences Plugin

A Claude Code plugin that documents preferred tools and best practices for infrastructure work.

## What This Plugin Provides

This plugin serves as a **single source of truth** for tool choices and infrastructure patterns. Instead of repeating the same tool preferences in every skill or workflow, reference this plugin's documentation.

### Tool Preferences

This plugin documents preferred tools for:

- **Container Runtime**: Podman (rootless, daemonless, secure)
- **Service Discovery**: CoreDNS (Kubernetes-native, plugin architecture)
- **Reverse Proxy**: Caddy (automatic HTTPS, simple config)
- **Network Isolation**: wireguard (modern crypto, minimal attack surface)
- **Monitoring**: eBPF-based tools (kernel-level visibility, low overhead)

### Documentation Included

- **`references/commanders-intent.md`**: Organizational philosophy and development standards
  - Outcome-oriented, mission-type orders, continuous improvement
  - Language selection criteria (LISP, BASIC, Prolog, TCL, Erlang/Elixir)
  - Development practices (Literate Programming, DDD, BDD, TDD)
  - Software object database and reuse strategy
  - Coding standards (NASA Power of 10, Core Prohibitions)
  - Quality through waste elimination

- **`references/tool-preferences.md`**: Comprehensive guide to all preferred tools
  - Rationale for each tool choice
  - Common commands and workflows
  - Standard configuration examples
  - Integration patterns
  - Quick reference tables

- **`references/docker-to-podman.md`**: Complete Docker→Podman migration guide
  - Command equivalents
  - Key architectural differences
  - Migration strategies
  - Troubleshooting common issues
  - Podman-specific features

## How to Use This Plugin

### Installation

1. **Copy plugin to Claude Code plugins directory:**
   ```bash
   mkdir -p ~/.claude/plugins/
   cp -r infra-preferences ~/.claude/plugins/
   ```

2. **Restart Claude Code:**
   ```bash
   exit  # Exit current session
   cc    # Start new session
   ```

3. **Verify installation:**
   ```bash
   # Ask Claude: "What plugins do I have installed?"
   # Or check the plugins directory:
   ls ~/.claude/plugins/
   ```

### Using the Plugin

#### From Skills

When creating skills that involve infrastructure work, reference this plugin's documentation:

**Example skill (SKILL.md):**
```markdown
---
name: container-deployment
description: Deploy containerized services with standard tooling
---

# Container Deployment Skill

## Tool Preferences

**IMPORTANT:** All tool choices follow the standards defined in:
- **`${CLAUDE_PLUGIN_ROOT}/references/tool-preferences.md`** (infra-preferences plugin)

Read this file first to understand the required tools and patterns.

## Workflow

1. Build container with Podman (see tool-preferences.md)
2. Add DNS record to CoreDNS (see tool-preferences.md)
3. Configure Caddy reverse proxy (see tool-preferences.md)
...
```

#### From Commands

Commands can read the tool preferences to guide their behavior:

```markdown
---
description: Deploy a new service
allowed-tools: ["Read", "Bash"]
---

# Deploy Service

Steps:
1. Read tool preferences: `${CLAUDE_PLUGIN_ROOT}/references/tool-preferences.md`
2. Use Podman to build and run container
3. Configure CoreDNS for service discovery
4. Set up Caddy reverse proxy
...
```

#### Directly Ask Claude

Just ask Claude to reference the plugin:

- "What are my infrastructure tool preferences?"
- "How do I migrate from Docker to Podman?"
- "Show me the standard Caddyfile configuration"
- "What's the standard container labeling scheme?"

Claude will load the relevant reference files and answer based on your documented preferences.

## Why Use This Plugin?

### DRY Principle (Don't Repeat Yourself)

**Without this plugin:**
```
skill-1/SKILL.md: "Always use Podman, never Docker because..."
skill-2/SKILL.md: "Always use Podman, never Docker because..."
skill-3/SKILL.md: "Always use Podman, never Docker because..."
```

**With this plugin:**
```
skill-1/SKILL.md: "See ${CLAUDE_PLUGIN_ROOT}/references/tool-preferences.md"
skill-2/SKILL.md: "See ${CLAUDE_PLUGIN_ROOT}/references/tool-preferences.md"
skill-3/SKILL.md: "See ${CLAUDE_PLUGIN_ROOT}/references/tool-preferences.md"
```

### Single Source of Truth

Update your tool preferences once, all skills and commands automatically use the new preferences.

**Example:** Switching from Caddy to a different reverse proxy:
- **Without plugin**: Update every skill that mentions Caddy
- **With plugin**: Update `tool-preferences.md` once, all skills reference it

### Onboarding and Documentation

New team members (or AI assistants) can read `tool-preferences.md` to understand your infrastructure philosophy without asking you to repeat yourself.

## Plugin Structure

```
infra-preferences/
├── .claude-plugin/
│   └── plugin.json              # Plugin metadata
├── references/
│   ├── tool-preferences.md      # Main tool preferences doc
│   └── docker-to-podman.md      # Migration guide
├── scripts/                     # (Future: automation scripts)
└── README.md                    # This file
```

## Customization

### Adding More Documentation

To add new reference documentation:

1. Create new file in `references/`:
   ```bash
   touch ~/.claude/plugins/infra-preferences/references/kubernetes-patterns.md
   ```

2. Reference it in your skills:
   ```markdown
   See ${CLAUDE_PLUGIN_ROOT}/references/kubernetes-patterns.md
   ```

### Adding Scripts

To add automation scripts:

1. Create script in `scripts/`:
   ```bash
   touch ~/.claude/plugins/infra-preferences/scripts/setup-coredns.sh
   chmod +x ~/.claude/plugins/infra-preferences/scripts/setup-coredns.sh
   ```

2. Reference in skills or commands:
   ```markdown
   Run ${CLAUDE_PLUGIN_ROOT}/scripts/setup-coredns.sh
   ```

### Modifying Tool Preferences

To change tool preferences, edit the main reference file:

```bash
# Edit tool preferences
nano ~/.claude/plugins/infra-preferences/references/tool-preferences.md

# Restart Claude Code to pick up changes
exit
cc
```

**Note:** Claude Code loads plugin content when starting a session. Changes to reference files require a restart to take effect.

## Examples

### Example 1: Creating a Deployment Skill

```markdown
---
name: api-deployment
description: Deploy API services with standard infrastructure
---

# API Deployment Skill

## Prerequisites

Read infrastructure tool preferences:
- **`${CLAUDE_PLUGIN_ROOT}/references/tool-preferences.md`** (infra-preferences plugin)

## Workflow

1. **Build container** (Podman):
   \`\`\`bash
   podman build -t api-server:latest .
   \`\`\`

2. **Add DNS record** (CoreDNS):
   Edit `/etc/coredns/services.db`:
   \`\`\`
   api  IN  A  10.88.0.10
   \`\`\`

3. **Configure reverse proxy** (Caddy):
   Add to `Caddyfile`:
   \`\`\`
   api.example.com {
       reverse_proxy api.services.local:8080
   }
   \`\`\`

4. **Deploy container** with proper labels (see tool-preferences.md for standard labels)

5. **Monitor** with eBPF tools (see tool-preferences.md for commands)
```

### Example 2: Docker Migration Command

```markdown
---
description: Migrate existing Docker setup to Podman
allowed-tools: ["Read", "Bash"]
---

# Migrate to Podman

Steps:
1. Read migration guide: `${CLAUDE_PLUGIN_ROOT}/references/docker-to-podman.md`
2. Document existing Docker containers: `docker ps --format '{{.Names}}: {{.Image}}'`
3. Install Podman: `sudo apt-get install podman podman-compose`
4. Set up alias: `alias docker=podman`
5. Test with one service: `podman-compose up`
6. Migrate remaining services following the migration guide
```

## Reference Material Summaries

### tool-preferences.md

Comprehensive documentation covering:
- Container runtime (Podman): commands, configuration, best practices
- Service discovery (CoreDNS): Corefile examples, DNS records
- Reverse proxy (Caddy): Caddyfile examples, automatic HTTPS
- Network isolation (wireguard): configuration, best practices
- Monitoring (eBPF): bpftrace scripts, BCC tools
- Standard labels: required labels for all containers
- Standard compose template: base docker-compose.yml
- Common workflows: deploy, debug, update services

### docker-to-podman.md

Complete migration guide covering:
- Command equivalents (docker → podman)
- Architectural differences (daemon vs daemonless)
- Migration strategies (alias, side-by-side, fresh start)
- Common issues and solutions (ports, DNS, networking)
- Dockerfile compatibility
- docker-compose migration
- Podman-specific features (pods, auto-update, systemd)
- Performance comparison

## Best Practices

### Reference, Don't Copy

**Good:**
```markdown
See ${CLAUDE_PLUGIN_ROOT}/references/tool-preferences.md for tool choices.
```

**Bad:**
```markdown
We use Podman because it's rootless and secure...
[500 lines of tool preferences copied into skill]
```

### Keep Skills Focused

Skills should focus on **workflows**, not tool documentation. Let this plugin handle tool documentation.

**Skill responsibility**: "Deploy a service using standard tools"
**Plugin responsibility**: "What are the standard tools and how to use them?"

### Update Centrally

When tool preferences change:
1. Update `references/tool-preferences.md`
2. Restart Claude Code
3. All skills automatically use updated preferences

## Extending This Plugin

### Adding More Tools

To document additional tools:

1. Edit `references/tool-preferences.md`
2. Add new section for the tool:
   ```markdown
   ## New Tool Name

   ### Always use ToolX for purpose

   **Rationale:**
   - Why this tool?

   **Common commands:**
   \`\`\`bash
   toolx command
   \`\`\`

   **Standard practices:**
   - Best practice 1
   - Best practice 2
   ```

3. Update "Quick Reference" table

### Adding New Reference Docs

For complex topics, create separate reference files:

```bash
# Create new reference doc
touch ~/.claude/plugins/infra-preferences/references/monitoring-patterns.md

# Edit the file
nano ~/.claude/plugins/infra-preferences/references/monitoring-patterns.md
```

Reference it from skills:
```markdown
See ${CLAUDE_PLUGIN_ROOT}/references/monitoring-patterns.md
```

### Adding Utility Scripts

For repeated automation tasks:

```bash
# Create utility script
cat > ~/.claude/plugins/infra-preferences/scripts/validate-container.sh <<'EOF'
#!/bin/bash
# Validate container has required labels
podman inspect "$1" --format '{{.Config.Labels}}' | grep -q "service.name"
EOF

chmod +x ~/.claude/plugins/infra-preferences/scripts/validate-container.sh
```

Use in commands:
```bash
${CLAUDE_PLUGIN_ROOT}/scripts/validate-container.sh myapp
```

## Troubleshooting

### Plugin Not Found

**Problem:** Claude says "I don't see the infra-preferences plugin"

**Solution:**
```bash
# Check plugin directory
ls ~/.claude/plugins/infra-preferences

# Verify plugin.json exists
cat ~/.claude/plugins/infra-preferences/.claude-plugin/plugin.json

# Restart Claude Code
exit
cc
```

### References Not Loading

**Problem:** Claude doesn't seem to know about tool preferences

**Solution:**
```bash
# Explicitly ask Claude to read the file
# "Please read ${CLAUDE_PLUGIN_ROOT}/references/tool-preferences.md"

# Verify file exists
cat ~/.claude/plugins/infra-preferences/references/tool-preferences.md
```

### Changes Not Taking Effect

**Problem:** Updated `tool-preferences.md` but Claude still uses old info

**Solution:**
- Restart Claude Code (plugin content loaded at session start)
- Clear conversation and start fresh

## Contributing

To improve this plugin:

1. Edit reference files in `references/`
2. Add new reference files for new topics
3. Add utility scripts in `scripts/`
4. Update README with new examples
5. Keep `plugin.json` version updated

## License

MIT

## Author

imsmith

---

**Summary:** This plugin documents infrastructure tool preferences once, enabling all skills and commands to reference it using `${CLAUDE_PLUGIN_ROOT}/references/`. Update preferences in one place, benefit everywhere.
