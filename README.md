# CC Bridge Marketplace

Claude Code plugin marketplace for [CC Bridge](https://github.com/eaisdevelopment/mcp-agent-bridge) - inter-session communication between Claude Code instances.

## Installation

```bash
claude plugin marketplace add eaisdevelopment/cc-bridge-marketplace
claude plugin install cc-bridge@cc-bridge-marketplace
```

## Available Plugins

### cc-bridge

Enables two or more Claude Code sessions to exchange messages in real time. Each session registers as a peer, and messages are relayed via the Claude CLI.

**Commands:**
- `/cc-bridge:register` - Register this session on the bridge
- `/cc-bridge:status` - Check bridge status (peers, health, messages)
- `/cc-bridge:send` - Send a message to another peer
- `/cc-bridge:init` - Set up shared folder for multiple projects
- `/cc-bridge:demo` - Set up a demo with sample projects

**Skills:**
- `bridge-setup` - Automatic session discovery and registration

## Links

- [npm package](https://www.npmjs.com/package/@essentialai/cc-bridge-mcp-server)
- [Source repo](https://github.com/eaisdevelopment/mcp-agent-bridge)
