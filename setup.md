# Setup

You install one TcPkg package, `TwinCAT.HMI.MCP`. It registers the HMI MCP server and the
**HMI Designer** agent with the AI hosts it finds on the machine:

- **TwinCAT CoAgent** in TwinCAT XAE Shell or Visual Studio
- **GitHub Copilot** in Visual Studio and in VS Code
- **Claude Code**

Using it afterwards: [user guide](user-guide.md).

## Quick start

1. Install the AI hosts you want to use ([prerequisites](#1-prerequisites)).
2. In a terminal, from your own Windows account:

   ```powershell
   tcpkg install TwinCAT.HMI.MCP
   ```

   Press `Y` to accept the disclaimer.
3. Restart the host, open your HMI project in Visual Studio or TwinCAT XAE Shell, and pick
   the **HMI Designer** agent.

> **An engineering instance must be open:** Visual Studio or TwinCAT XAE Shell with your
> HMI project. This applies to every host, also to Claude Code: the server works through
> the HMI server and the designer of that instance. If no IDE runs at all, the server
> opens the project in Visual Studio itself and asks to try again once it has loaded.

## 1. Prerequisites

| What | Needed for |
| --- | --- |
| Windows with TwinCAT 3.1 XAE and TcPkg | everything |
| Your HMI project open in TwinCAT XAE Shell or Visual Studio 2017 to 2026, with TwinCAT HMI Engineering | every host |
| TwinCAT 3 CoAgent (`tcpkg install TE1700.CoAgent.XAE`) with an LLM provider set up | CoAgent |
| Visual Studio 2022 (17.14 or newer) or 2026 with GitHub Copilot, signed in | Copilot in Visual Studio |
| VS Code with GitHub Copilot, signed in | Copilot in VS Code |
| Claude Code, signed in | Claude Code |
| A running PLC | the variable features |

The package brings the rest along: Node.js and the TwinCAT HMI Engineering version it
needs. TcPkg upgrades them if yours are older.

> **Install the AI hosts first.** The install registers only the hosts it finds. For a
> host you add later, install the package again ([section 9](#9-update-and-uninstall)).

### Which IDE works with which host

| IDE with the HMI project open | Chat inside the IDE | Separate programs that also work |
| --- | --- | --- |
| TwinCAT XAE Shell (32/64-bit) | CoAgent only (no Copilot in XAE Shell) | Claude Code, Copilot in VS Code |
| Visual Studio 2017 / 2019 | CoAgent only | Claude Code, Copilot in VS Code |
| Visual Studio 2022 | CoAgent; Copilot from 17.14 (tools only, no agent, [why](#why-there-is-no-tchmi-agent-in-visual-studio-2022)) | Claude Code, Copilot in VS Code |
| Visual Studio 2026 | CoAgent; Copilot with the `TcHmi` agent (April 2026 update or newer) | Claude Code, Copilot in VS Code |

## 2. Install

From **your own Windows account** (TcPkg asks for administrator rights itself):

```powershell
tcpkg install TwinCAT.HMI.MCP
```

Copilot and Claude Code are set up in the profile of the account that runs the install.
At the end the install prints what it registered:

```text
HMI MCP server registered with:
  - CoAgent: restart TwinCAT-Chat to pick it up
  - Copilot: reopen the solution in Visual Studio to pick it up
  - Claude Code: start a new session to pick it up
```

### Restart the hosts

No host picks up a new MCP server while it runs: restart the CoAgent (TwinCAT-Chat),
reopen the solution in Visual Studio, reload VS Code, start a new Claude Code session.

### Check the registration

| Host | Check |
| --- | --- |
| CoAgent | **HMI Designer** is in the agent list |
| Copilot in Visual Studio | the tools button in Copilot Chat lists `hmi` |
| Copilot in VS Code | **MCP: List Servers** shows `hmi` |
| Claude Code | `claude mcp list` shows `hmi: ... Connected`; `/agents` lists `TcHmi` |

## 3. TwinCAT CoAgent

1. Restart the CoAgent (TwinCAT-Chat) after the install.
2. Open the HMI solution in TwinCAT XAE Shell or Visual Studio (2017 to 2026).
3. Open **TwinCAT > CoAgent > ChatWindow**.
4. If not done yet, set up your LLM provider and API key in **Provider Administration**
   (gear button).
5. Select **HMI Designer** in the agent list and ask.

The CoAgent passes the open solution to the server when it starts it. After switching to
another HMI solution, restart the CoAgent.

## 4. GitHub Copilot in Visual Studio

Needs Visual Studio 2022 17.14 or newer, or Visual Studio 2026. Not TwinCAT XAE Shell:
there, use the CoAgent or Claude Code.

1. Open your HMI solution in Visual Studio. The project's HMI server starts with it.
2. Open **Copilot Chat** and switch to **Agent** mode.
3. Once: switch on `hmi` in the tools button. Visual Studio keeps every new MCP server
   off until you do, and remembers the choice.
4. Visual Studio 2026: pick **TcHmi** (HMI Designer) in the agent picker. Visual Studio
   2022 has no agent picker entry: be specific in the prompt.
5. Ask, for example: *Which controls can I use in this project?*

Copilot asks before it runs a tool.

## 5. GitHub Copilot in VS Code

1. Open the HMI project in Visual Studio or XAE Shell as well: the designer runs there.
2. In VS Code run **MCP: List Servers** and start `hmi` if it is stopped.
3. Open the Chat view, choose **Agent**, then **TcHmi**.

## 6. Claude Code

1. Open the HMI project in Visual Studio or XAE Shell and keep it open.
2. Open a terminal in the solution folder (the one with the `.sln`): the server finds the
   project from the folder Claude Code was started in.
3. Start Claude Code as the HMI Designer:

   ```powershell
   claude --agent TcHmi
   ```

   Or start `claude` and ask: *Use the TcHmi agent to add a start button for MAIN.bStart.*

In a session, `/mcp` shows the server and `/agents` lists `TcHmi` and its three helpers.
Claude Code asks before it runs a tool.

## 7. More than one HMI project

| Host | Works on |
| --- | --- |
| CoAgent | the solution open when it started the server |
| Copilot in Visual Studio | the solution open in that Visual Studio |
| Copilot in VS Code | the only open HMI project |
| Claude Code | the solution folder it was started in |

If several HMI projects are open and the host cannot tell which one is meant, the server
stops with `... nothing says which one this session is for`. Then ask Claude Code or
Copilot, in that solution:

- *Set up the HMI MCP server for this solution.*

This ties the solution to its HMI project. Restart the host afterwards.

## 8. Choosing a model

The AI host brings the language model; the HMI MCP server works with any model that
supports tool calls. How well a task goes depends on the model.

| Task | Recommended |
| --- | --- |
| Designing pages or a whole HMI, server extensions, JavaScript | The most capable model your host offers, for example Claude Opus or Claude Sonnet, or the current GPT model |
| Single changes, reading and writing variables, questions about the project | A small, fast model is enough, for example Claude Haiku |

- Choose a model with **image input**: the agent checks its layouts in a rendered preview,
  and camera images are returned as pictures.
- Small models make more mistakes in large tasks, such as wrong variable bindings. If a
  result is not good enough, repeat the prompt with a larger model.
- Where to choose: the CoAgent chat (providers are set up in **Provider Administration**),
  the model picker in Copilot Chat, `/model` in Claude Code.

## 9. Update and uninstall

**Update:**

```powershell
tcpkg upgrade TwinCAT.HMI.MCP
```

**Add a host** you installed later: install the package again.

```powershell
tcpkg uninstall TwinCAT.HMI.MCP
tcpkg install TwinCAT.HMI.MCP
```

**Uninstall** removes the server, its registration in every host and the agent and skill
files:

```powershell
tcpkg uninstall TwinCAT.HMI.MCP
```

A registration made for a single solution ([section 7](#7-more-than-one-hmi-project))
stays: delete the `hmi` entry from the `.mcp.json` or `.vscode\mcp.json` in the solution
folder by hand.

## 10. Troubleshooting

| Symptom | What to do |
| --- | --- |
| The host shows no `hmi` server or tools | Restart the host and check the end of the install output: it lists the hosts it registered. |
| `TcHmi` is missing in Visual Studio's agent picker | Visual Studio 2022 cannot load it; use Visual Studio 2026 (April 2026 update or newer). |
| Visual Studio warns *The tool '\*' required by this agent is unavailable because MCP server 'hmi' is disabled* | Switch on `hmi` in the tools button of Copilot Chat. |
| No Copilot in TwinCAT XAE Shell | Expected. Use the CoAgent or Claude Code, or Visual Studio 2022 17.14+ / 2026. |
| Copilot shows no MCP servers at all | The organization's *MCP servers in Copilot* policy may be off; ask your GitHub admin. |
| Every page change is refused | An IDE runs, but not with this HMI project, or its HMI server is not running. Open the HMI project there. |
| Every page change times out: `Timeout: no designer answered ... on ws://...` | The server attached to another project's HMI server ([section 7](#7-more-than-one-hmi-project)). |
| CoAgent works on the previous solution, or says `nothing says which one this session is for` | Open the solution first, then restart the CoAgent. |
| Install: `Running as SYSTEM` | Install again from your own account. |
| Install: `No node.exe found` | `tcpkg repair Node.js.Beckhoff`, then `tcpkg repair TwinCAT.HMI.MCP`. |

### Why there is no TcHmi agent in Visual Studio 2022

Copilot loads custom agents only in Visual Studio 2026 (April 2026 update or newer).
Visual Studio 2022 gets the tools only: it works without the agent's instructions, so it
does not read the project first, does not know the house style and cannot delegate. For
the full experience use Visual Studio 2026, the CoAgent or Claude Code.

## The agents

| Agent | Shown as | Does |
| --- | --- | --- |
| `TcHmi` | HMI Designer | Projects, pages, controls, layout, variables, themes, NuGet packages; hands work to the three below |
| `TcHmi-serveragent` | HMI Server | Server configuration, users, alarms, audit trail, extension symbols |
| `TcHmi-javascript` | HMI JavaScript | JavaScript for control actions and project files |
| `TcHmi-extensiongenerator` | HMI Extension Generator | Server extensions in Node.js or C# |

Always start with **HMI Designer**. It delegates by itself.
