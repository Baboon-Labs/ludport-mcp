# Ludport MCP server: online multiplayer for games

<img src="assets/icon.png" alt="Ludport logo" width="96" height="96">

Add online multiplayer to your game by asking your AI agent. [Ludport](https://ludport.com) gives Claude, Codex, VS Code,
Grok Build and other MCP clients the tools to set up real-time multiplayer, and runs the game servers for you.

- **Server address:** `https://mcp.ludport.com/mcp`
- **Transport:** streamable HTTP
- **Sign-in:** OAuth, in your browser, the first time your agent connects
- **Name in the official MCP Registry:** `com.ludport/ludport`
- **Price:** free plan with limits, no card needed ([pricing](https://ludport.com/pricing/))

This is a hosted server: there is nothing to install or run. This repository holds its description and connection
settings only. The Ludport service itself is not open source.

## Connect

**Claude:** open [Ludport in Claude's directory](https://claude.ai/directory/connectors/ludport) and choose Connect.

**Claude Code:**

```
claude mcp add --transport http ludport https://mcp.ludport.com/mcp
```

**Any other MCP client:** add a remote server with the address above, or use this configuration:

```json
{
  "mcpServers": {
    "ludport": {
      "type": "http",
      "url": "https://mcp.ludport.com/mcp"
    }
  }
}
```

Step-by-step guides for each agent: [docs.ludport.com](https://docs.ludport.com).

Then ask your agent:

> Make my game multiplayer.

## What your agent can do with it

- Create a multiplayer game with rooms, lobbies and matchmaking
- Get the right code for your game and add it
- Test the multiplayer with simulated players
- Add leaderboards and saved data
- See who is playing, how much data the game uses, and why something fails
- Choose regions and room sizes
- Put a browser game online with a link to share

| Tool | What it does |
| --- | --- |
| `create_game` | Creates the game on Ludport |
| `get_integration_guide` | Gives the code for the game's engine |
| `run_multiplayer_test` | Checks the multiplayer with simulated players |
| `get_game_status` | Shows live players, rooms and recent activity |
| `update_game_settings` | Changes room size, pace and other settings |
| `set_regions` | Chooses where the game's rooms run |
| `manage_leaderboards` | Creates and manages leaderboards |
| `deploy_game` | Puts a browser game online |
| `diagnose` | Finds out why players can't connect |

The server has more tools; your agent lists them after you connect.

## Which games it works with

- **Browser games** in JavaScript, for example with Phaser, three.js, React or plain canvas
- **iPhone, iPad, Mac and Android apps** (experimental)
- **PSP homebrew** in C

Unity and Godot are planned, not available yet.

## Links

[Website](https://ludport.com) |
[Documentation](https://docs.ludport.com) |
[About the MCP server](https://ludport.com/mcp/) |
[Support](https://docs.ludport.com/help/troubleshooting/#contact-support) |
[Privacy](https://ludport.com/privacy/) |
[Terms](https://ludport.com/terms/)

Keywords: gaming, multiplayer, online multiplayer, game development, gamedev, browser games, HTML5 games, game server,
game backend, WebSocket, lobbies, matchmaking, leaderboards, MCP server.
