# TwinCAT HMI MCP Server Documentation

The TwinCAT HMI MCP server lets an AI assistant work on a TwinCAT HMI project in natural
language: create projects and pages, place and bind controls, read and write PLC
variables, configure the HMI server, set up alarms and the audit trail, write JavaScript
and generate server extensions in Node.js or C#.

It is one TcPkg package, `TwinCAT.HMI.MCP`: a local
[MCP](https://modelcontextprotocol.io) server with the HMI tools plus the
**HMI Designer** agent for the AI chat you already use.

| Host | Where you chat |
| --- | --- |
| TwinCAT CoAgent | **TwinCAT > CoAgent > ChatWindow** in TwinCAT XAE Shell or Visual Studio |
| GitHub Copilot | Copilot Chat in Visual Studio 2022 / 2026, or in VS Code |
| Claude Code | the terminal |

## Key Points

1. **Works in your project** - Page changes are made by the HMI designer of your IDE in
   the open page, like an edit by hand. Nothing in the project depends on the agent.

2. **Knows your PLC** - Variables, historized data, alarms, the audit trail and server
   settings are read and written through the HMI server of your project.

3. **Bring your own model** - The AI host brings the language model. The MCP server never
   calls a model itself.

4. **Local** - The server runs on your machine and talks only to the HMI server of your
   project, apart from two public sources: nuget.org for package search, and the
   [documentation of HMI server extensions](https://github.com/Beckhoff/TF2000_Server_Documentation)
   on GitHub.

## Getting Started

Start with the [Setup](setup.md) to install the package and register it with your AI
host. The [User guide](user-guide.md) then walks through one project from scratch.

## Documentation

The documentation is organized into these sections:

- [Setup](setup.md): install the package, use it in each host, troubleshooting
- [Choosing a model](setup.md#8-choosing-a-model): which language model for which task
- [User guide](user-guide.md): a walkthrough with screenshots, and every feature with
  example prompts
- [Tool reference](tools/README.md): every tool of the MCP server with its parameters
- [TwinCAT HMI Server documentation](https://github.com/Beckhoff/TF2000_Server_Documentation)
- [Examples for writing custom server extensions](https://github.com/Beckhoff/TF2000_Server_Samples)

## How It Works

```mermaid
flowchart LR
    you([you]) --> host["<b>AI host</b><br/>CoAgent, Copilot or Claude Code"]
    host --> llm[language model]
    host -->|starts it on your machine| mcp["<b>HMI MCP server</b><br/>Node.js, local"]
    mcp --> hmi["<b>HMI server of your project</b><br/>started by the IDE"]
    hmi --> plc[PLC]
    hmi --> designer["<b>HMI designer in the IDE</b><br/>Visual Studio or XAE Shell"]
```

- The **AI host** brings the language model. The MCP server never calls a model itself.
- The MCP server connects to the **HMI server of your project** like any other HMI
  client and finds it on its own from the running `TcHmiSrv.exe` processes and the open
  solution.
- **Page changes** go through that HMI server to the **HMI designer** in the IDE, which
  makes them in the open page, like an edit by hand. So an engineering instance with the
  HMI project open is needed by every host, command-line hosts such as Claude Code
  included.
- **Variables, historized data, alarms, the audit trail and server settings** are read and
  written through the HMI server and its ADS connection to the PLC.
- **What leaves your machine:** your prompts and the tool results go to the host's model
  provider, as with any chat in that host.
