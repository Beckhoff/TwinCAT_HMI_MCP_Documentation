# TwinCAT HMI MCP Server

[MCP](https://modelcontextprotocol.io) (Model Context Protocol) is an open standard through
which an AI assistant calls the tools of other programs. The `TwinCAT.HMI.MCP` package
includes an MCP server, AI agents and skills which can be used to generate an HMI with
TwinCAT HMI Engineering. It uses the TwinCAT Engineering integration in Visual Studio and
runs in GitHub Copilot, Claude Code or the TwinCAT CoAgent.

| Host | Chat |
| --- | --- |
| TwinCAT CoAgent | **TwinCAT > CoAgent > ChatWindow** in TwinCAT XAE Shell or Visual Studio |
| GitHub Copilot | Copilot Chat in Visual Studio 2022 / 2026, or in VS Code |
| Claude Code | the terminal |

## How It Works

```mermaid
flowchart LR
    user([Engineer]) --> host["AI chat<br/>CoAgent, Copilot or Claude Code"]
    host --> mcp["HMI MCP server"]
    mcp --> hmi["HMI server of the project"]
    hmi --> designer["HMI designer<br/>Visual Studio or XAE Shell"]
    hmi --> plc[PLC]
```

Prompts and tool results go to the language model the AI host is set up with.

## Contents

- [Setup](setup.md)
  - [Quick start](setup.md#quick-start)
  - [Prerequisites](setup.md#prerequisites)
  - [TwinCAT CoAgent](setup.md#twincat-coagent)
  - [GitHub Copilot in Visual Studio](setup.md#github-copilot-in-visual-studio)
  - [GitHub Copilot in VS Code](setup.md#github-copilot-in-vs-code)
  - [Claude Code](setup.md#claude-code)
  - [More than one HMI project](setup.md#more-than-one-hmi-project)
  - [Choosing a model](setup.md#choosing-a-model)
  - [Update and uninstall](setup.md#update-and-uninstall)
  - [Troubleshooting](setup.md#troubleshooting)
  - [The agents](setup.md#the-agents)
- [User guide](user-guide.md)
  - [Walkthrough](user-guide.md#walkthrough)
  - [Features](user-guide.md#features)
  - [Tools](user-guide.md#tools)
