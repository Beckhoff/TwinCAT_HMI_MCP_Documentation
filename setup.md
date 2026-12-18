# Setup

Install the `TwinCAT.HMI.MCP` package with TcPkg. The package registers the HMI MCP server
and the **HMI Designer** agent with the AI hosts available on the machine:

- **TwinCAT CoAgent** in TwinCAT XAE Shell or Visual Studio
- **GitHub Copilot** in Visual Studio and in VS Code
- **Claude Code**

## Quick start

1. Install the AI hosts to be used. The package registers only the hosts it finds; for a
   host added later, see [Update and uninstall](#update-and-uninstall).
2. Install the package and accept the disclaimer:

   ```powershell
   tcpkg install TwinCAT.HMI.MCP
   ```

3. Restart the AI host.
4. Open the HMI project in Visual Studio or TwinCAT XAE Shell and select the
   **HMI Designer** agent.

The agent edits pages in the designer of Visual Studio or TwinCAT XAE Shell. If no IDE is
running, the MCP server opens the project there on the first request.

## Prerequisites

| What | Needed for |
| --- | --- |
| Windows with TcPkg and TwinCAT 3.1 XAE in TwinCAT XAE Shell or Visual Studio 2017 to 2026 | every host |
| TwinCAT 3 CoAgent 0.9.61 or newer (`tcpkg install TE1700.CoAgent.XAE`) with an LLM provider set up | CoAgent |
| Visual Studio 2022 (17.14 or newer) or 2026 with GitHub Copilot, signed in | Copilot in Visual Studio |
| VS Code with GitHub Copilot, signed in | Copilot in VS Code |
| Claude Code, signed in | Claude Code |

The package brings Node.js and the TwinCAT HMI Engineering version it needs.

### Which IDE works with which host

| IDE with the HMI project open | Chat inside the IDE | Separate programs that also work |
| --- | --- | --- |
| TwinCAT XAE Shell (32/64-bit) | CoAgent only (no Copilot in XAE Shell) | Claude Code, Copilot in VS Code |
| Visual Studio 2017 / 2019 | CoAgent only | Claude Code, Copilot in VS Code |
| Visual Studio 2022 | CoAgent; Copilot 17.14+ with tools only, no agent | Claude Code, Copilot in VS Code |
| Visual Studio 2026 | CoAgent; Copilot with the `tchmi` agent (April 2026 update or newer) | Claude Code, Copilot in VS Code |

## TwinCAT CoAgent

1. Open the HMI solution in TwinCAT XAE Shell or Visual Studio.
2. Open **TwinCAT > CoAgent > ChatWindow**.
3. If not done yet, set up the LLM provider and API key in **Provider Administration**
   (gear button).
4. Select **HMI Designer** in the agent list.

## GitHub Copilot in Visual Studio

1. Open the HMI solution in Visual Studio.
2. Open **Copilot Chat** and switch to **Agent** mode.
3. Switch on `hmi` in the tools button. Visual Studio keeps a new MCP server off until it
   is switched on, and remembers the choice.
4. In Visual Studio 2026, select **tchmi** (HMI Designer) in the agent picker. Visual
   Studio 2022 has no agent, so the prompt needs to be more specific.
5. Ask, for example: *Which controls can I use in this project?*

Copilot asks before it runs a tool.

If the agent replies that the chat has no tool to read files, select **Agent** instead of
**tchmi** and ask again.

Without the agent, Copilot in **Agent** mode loads the `tchmi` skill for HMI work. The skill
holds the same rules, but Copilot then keeps all of its tools, including search and the
terminal. Select the agent where it is available.

## GitHub Copilot in VS Code

1. Open the HMI project in Visual Studio or XAE Shell.
2. Run **MCP: List Servers** in VS Code and start `hmi` if it is stopped.
3. Open the Chat view, choose **Agent**, then **tchmi**.

## Claude Code

1. Open the HMI project in Visual Studio or XAE Shell.
2. Open a terminal in the solution folder: the server finds the project from the folder
   Claude Code was started in.
3. Start Claude Code as the HMI Designer:

   ```powershell
   claude --agent tchmi
   ```

   Or start `claude` and ask: *Use the tchmi agent to add a start button for MAIN.bStart.*

In a session, `/mcp` shows the server and `/agents` lists `tchmi` and the three agents it
delegates to. Claude Code asks before it runs a tool.

## More than one HMI project

| Host | Works on |
| --- | --- |
| CoAgent | the solution open when it started the server |
| Copilot in Visual Studio | the solution open in that Visual Studio |
| Copilot in VS Code | the only open HMI project |
| Claude Code | the solution folder it was started in |

If the agent works on the wrong project, or stops with
`... nothing says which one this session is for`, close the other project. The CoAgent
keeps the solution that was open when it started: open the solution first, then restart
the CoAgent.

## Choosing a model

The HMI MCP server works with any model that supports tool calls. The result depends on
the model:

| Task | Model |
| --- | --- |
| Complex, well designed HMIs | Claude Opus or Claude Sonnet |
| Smaller components | Claude Haiku |

Choose a model with image input: the agent checks its layouts in a rendered preview.

The model is selected in the host:
[CoAgent](https://infosys.beckhoff.com/content/1033/te1700_tc3_coagent/22086553099.html),
[GitHub Copilot](https://docs.github.com/en/copilot/how-tos/use-ai-models/change-the-chat-model),
[Claude Code](https://code.claude.com/docs/en/model-config).

## Update and uninstall

Update the package:

```powershell
tcpkg upgrade TwinCAT.HMI.MCP
```

A host installed later gets the server, agents and skills with:

```powershell
agenttools sync hmi --tags
```

The package installs `agenttools` and adds it to `PATH`. If the command is not found, the
shell was opened before the install: open a new shell, or call
`%LOCALAPPDATA%\Programs\Beckhoff\AgentTools\agenttools.exe`.

Uninstalling removes the server, its registration in every host and the agent and skill
files:

```powershell
tcpkg uninstall TwinCAT.HMI.MCP
```

A registration made for a single solution stays: delete the `hmi` entry from the
`.mcp.json` or `.vscode\mcp.json` in the solution folder by hand.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The host shows no `hmi` server or tools | Restart the host and check the end of the install output: it lists the hosts it registered. |
| Visual Studio warns *The tool '\*' required by this agent is unavailable because MCP server 'hmi' is disabled* | Switch on `hmi` in the tools button of Copilot Chat. |
| Copilot warns *The tool '...' required by this agent is unavailable* for a file tool such as `read/readFile` or `view` | Nothing to do. The agent lists the file tools of Visual Studio, VS Code and the Copilot CLI, and each host lacks the others' tools. |
| The agent replies *Warning: this chat has no tool to read files, so the HMI work cannot go on.* | Select **Agent** instead of **tchmi** and ask again. Copilot then loads the `tchmi` skill and keeps its own file tools, including search and the terminal. The cause is a Visual Studio update that renamed its file tools; an update of the `TwinCAT.HMI.MCP` package fixes the names for the `tchmi` agent. |
| Copilot shows no MCP servers at all | The organization's *MCP servers in Copilot* policy may be off; ask the GitHub admin. |
| Every page change is refused | An IDE runs, but not with this HMI project, or its HMI server is not running. Open the HMI project there. |
| Every page change times out: `Timeout: no designer answered ... on ws://...` | The server attached to another project's HMI server. Close the other HMI project ([more than one HMI project](#more-than-one-hmi-project)). |
| Install: `... not as SYSTEM` | Install again from a user account. |
| The host cannot start `node` | `tcpkg repair Node.js.Beckhoff`, then `tcpkg repair TwinCAT.HMI.MCP`. |

## The agents

| Agent | Shown as | Does |
| --- | --- | --- |
| `tchmi` | HMI Designer | Projects, pages, controls, layout, variables, themes, NuGet packages; hands work to the three below |
| `tchmi-serveragent` | HMI Server | Server configuration, users, alarms, audit trail, extension symbols |
| `tchmi-javascript` | HMI JavaScript | JavaScript for control actions and project files |
| `tchmi-extensiongenerator` | HMI Extension Generator | Server extensions in Node.js or C# |

Always start with **HMI Designer**. It delegates by itself.
