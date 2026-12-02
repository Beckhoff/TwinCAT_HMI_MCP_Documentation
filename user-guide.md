# User guide

You talk to the **HMI Designer** agent in the chat of your AI host; it drives the HMI
designer, the HMI server and the PLC through the HMI MCP server. Install and register
first: [setup](setup.md).

Before every session:

1. Open the HMI project in Visual Studio or TwinCAT XAE Shell, and keep it open.
2. Open the chat (CoAgent: **TwinCAT > CoAgent > ChatWindow**) and pick **HMI Designer**.
3. Ask in plain language. The agent reads the project first, picks the tools and asks
   before it installs a package or overwrites a file.

## Walkthrough

One project, built from scratch in the TwinCAT CoAgent in Visual Studio 2022, with a
local PLC running a wind-turbine demo. The screenshots show the chat or the result in the
Live View.

### 1. Create the project

> Create a new HMI project called WindTurbineHmi.

The engineering's own New Project wizard runs in the open solution and the project is
restored. The agent reports what the project has: server extensions, theme, and what is
missing for a header and navigation. It places controls only on a page the designer has
loaded, so open `Desktop.view` in the designer if it asks.

![Create the project](images/01-create-project.png)

### 2. Let the agent design the overview

> Search my PLC for the wind turbine variables and build an overview page for the operator: the key values as gauges, the health of brake and supply, and a stop button. Install the BaseTemplate package in its latest version for the header and navigation.

Every tool call shows in the chat: the agent searches the PLC, maps the variables it
needs, installs the package, lays the page out in a grid, creates the controls and
checks the result in a layout preview.

![Tool calls in the chat](images/02-tool-calls.png)

The CoAgent stops a turn after 20 tool calls. Answer **Continue.** and the agent carries
on. The finished page, opened in the Live View (**TwinCAT HMI > Live View**):

![The overview page](images/02-overview.png)

### 3. Change what you do not like

> Yes, make the gauges round dials and read-only.

The rest of the page stays as it is. The agent reads the saved page back and reports
what it checked and what it did not.

![Round dials](images/03-iterate.png)

### 4. Theme

> Switch the HMI to the dark theme.

The agent switches the theme, makes the status texts readable on dark and names what it
left as it was, here the grey section icons.

![Dark theme](images/04-dark-theme.png)

### 5. Alarms

> Raise a warning alarm when the generator temperature is above 80 degrees and a critical one above 100. Add an alarm page with an event grid to the navigation.

The page comes first. The alarms need a server extension the project does not have, and
installing a package means accepting a license, so the agent asks:

![The agent asks before installing](images/05-asks-first.png)

> Yes, install Beckhoff.TwinCAT.HMI.Alarm 25.0.334 and create the two alarms.

The HMI Server helper writes the alarm configuration and reads it back. The demo's
generator temperature swings around both limits, so the alarms come and go right away:

![Alarms](images/05-alarms.png)

The server's alarms also show up in the Visual Studio Error List:

![Alarms in the Error List](images/05-alarms-errorlist.png)

### 6. Historized data and trends

> Historize the wind speed and the rotor speed and add a trend chart of both to the overview.

Same pattern: the agent proposes the SqliteHistorize package with its defaults (one sample
per second, 24 hours, a 10-minute trend window) and waits for a yes.

> Yes, install it with those defaults.

![Trend chart](images/06-trend.png)

### 7. A settings page

> Add a settings page with a slider for the power adjustment in percent and a reset button that sets it back to 0.

The agent maps the variable, adds the page to the navigation and says what it guessed:
the 0 to 100 % range, and that the reset needs no confirmation. Tell it if either is
wrong.

![Settings page](images/07-settings.png)

### 8. Leave the design to the agent

> The PLC also runs a smart home in the program HOUSE. Build an energy page for it and add it to the navigation. You decide what the operator needs to see.

A prompt that names no controls loads the `tchmi-design` skill: the agent works out from
the PLC symbols what the plant is (here a home energy system with solar, battery, grid, EV
charger and heat pump), picks the matching overview, draws it as an SVG and places the
live values on the drawing, with the day's key figures beside it. It reports what it left
off and offers the next pages.

![Energy page](images/08-energy.png)

Eight prompts and two confirmations. The project is saved in Visual Studio like any
other: nothing in it depends on the agent.

## Features

Each feature lists example prompts and the tools behind it. The agent picks the tools.

### Projects and packages

- *Create a new HMI project called LineDemo.*
- *Create a Framework project MyControls.* (a TypeScript Framework project with one
  control to start from)
- *What is in this HMI project?*
- *Which NuGet packages does this project use? Is there a newer Controls package?*
- *Install the BaseTemplate package.*
- *Build the project.*

Tools: [`CreateProject`](tools/CreateProject.md), [`GetLoadedHmiInfo`](tools/GetLoadedHmiInfo.md), [`NuGetPackage`](tools/NuGetPackage.md), [`BuildProject`](tools/BuildProject.md). A package
change goes through the IDE that has the project open; installing and uninstalling is
confirmed first. The agent ends every task that changed the project with a build and fixes
the errors its own changes caused.

### Pages and files

- *Create a content page Settings.content.*
- *Add an EtherCAT diagnostics page.* (engineering item templates: Dashboard, Tiles,
  Settings, Events, EtherCAT Diagnostics, LoginPage and more)
- *Which pages does the project have? Open Overview.content.*
- *Delete the page Test.content.*

Tools: [`CreateProjectFile`](tools/CreateProjectFile.md), [`RemoveProjectFile`](tools/RemoveProjectFile.md), [`GetLoadedHmiInfo`](tools/GetLoadedHmiInfo.md), [`ShowContentPage`](tools/ShowContentPage.md).
`.css` and `.js` files are registered in the project automatically.

### Controls

- *Add 4 toggle switches for MAIN.bool1 to MAIN.bool4 and one button that toggles all four.*
- *Show MAIN.fTemperature as a radial gauge from 0 to 120 °C with a readout below.*
- *Add a table of MAIN.aOrders with the columns id, product and quantity.*
- *Make the start button twice as wide and green.*
- *Remove the pie chart from the overview page.*

Tools: [`CreateControls`](tools/CreateControls.md), [`UpdateControls`](tools/UpdateControls.md), [`RemoveControls`](tools/RemoveControls.md), [`DescribeControl`](tools/DescribeControl.md). The core
controls: Button, ToggleSwitch, TextBlock, TextBox, SpinBoxInput, ComboBox, Gauge,
PageTitle, SectionTitle, Image (icons and SVG drawings), TrendLineChart, BarChart,
PieChart, DataGrid, EventGrid, AuditTrailGrid, Region, AccordionNavigation, Header.
Controls from other installed packages are offered too.

### Controls of your own

- *Create a new control RingGauge that shows a percentage as a ring, and place it bound to MAIN.nLevel.*
- *Create a Framework project MyControls with a status lamp control and use it in this HMI.*

A new control is a Framework control in the HMI project: the agent stamps it from the
**Framework Control (TypeScript)** template, has the JavaScript helper write its files,
builds the project and only then places it. A control to share between projects goes into
a Framework project of its own; building that packs it into the Beckhoff offline folder,
and the agent installs that version in the HMI project.

Tools: [`CreateProjectFile`](tools/CreateProjectFile.md), [`CreateProject`](tools/CreateProject.md), [`BuildProject`](tools/BuildProject.md), [`NuGetPackage`](tools/NuGetPackage.md),
[`DescribeControl`](tools/DescribeControl.md), [`CreateControls`](tools/CreateControls.md).

### Layout and preview

- *Lay out the overview in three columns: motor, temperatures, alarms.*
- *Show me a draft of the page before you build it.*
- *Check the current page for overlapping controls.*

Tools: [`CreateGrid`](tools/CreateGrid.md), [`DraftScreenshot`](tools/DraftScreenshot.md).

### Designing a whole HMI

- *Search my PLC for variables an operator needs and build an HMI for them.*
- *Create an HMI with several pages: an event grid, a trend line chart and a page with gauges, with a navigation on the left.*

The agent recognises the system from the PLC symbols, picks an overview, frames the pages
and designs one component per unit (the `tchmi-design` skill, step 8 of the walkthrough).

### Navigation and theme

- *Switch the HMI to the dark theme.*
- *Add a header with the user name, a theme switch and a logout button.*
- *Add a navigation on the left with Overview, Trends and Alarms.*

Tools: [`ChangeTheme`](tools/ChangeTheme.md) (`Base`, `Base-Dark`), [`CreateControls`](tools/CreateControls.md) with `Region`,
`AccordionNavigation`, `Header` (package `Beckhoff.TwinCAT.HMI.BaseTemplate`).

### PLC variables

- *What is the value of MAIN.nCounter?*
- *Set MAIN.fSetpoint to 42.5.*
- *Which variables does the conveyor have?*
- *Start the motor.*
- *Search the unmapped PLC variables too.*
- *Map PLC1.MAIN.stMotor::bStart.*

Tools: [`FindVariables`](tools/FindVariables.md) (mapped symbols, extension symbols, then the PLC, whose hits are
mapped automatically when nothing mapped matches), [`ExecuteApiRequest`](tools/ExecuteApiRequest.md).

### Historized data and charts

- *Historize MAIN.fTemperature.*
- *What was the average temperature in the last hour?*
- *Add a trend line chart of MAIN.fTemperature and MAIN.fPressure.*

Tools: [`GetHistorizedData`](tools/GetHistorizedData.md), server configuration through the HMI Server helper. A trend
line chart needs historized variables.

### Server configuration and API

- *Which endpoints does the HMI server listen on?*
- *Add a user operator1 in the group operators.*
- *List all active alarms. Show the server diagnostics.*
- *What does the TcHmiEventLogger extension offer?*

Tools: [`GetServerConfigProperty`](tools/GetServerConfigProperty.md), [`GetExtensionDocumentation`](tools/GetExtensionDocumentation.md), [`ExecuteApiRequest`](tools/ExecuteApiRequest.md).

### Alarms and audit trail

- *Raise a critical alarm when MAIN.bEmergencyStop is true.*
- *Warn when MAIN.fTemperature is above 80. Remove the alarms on MAIN.fPressure.*
- *Log every change of MAIN.fSetpoint in the audit trail and require a comment.*
- *Add an audit trail grid to the Settings page.*

Tools: [`GetExtensionDocumentation`](tools/GetExtensionDocumentation.md) for the alarm and audit-trail schemas, [`ExecuteApiRequest`](tools/ExecuteApiRequest.md)
to write them. Severity: Diagnostics, Verbose, Info, Warning, Error, Critical. Alarms show in an `EventGrid`, audit
records in an `AuditTrailGrid`.

### JavaScript

- *When the reset button is pressed, write 0 to MAIN.nCounter and show a message.*
- *Create a global function FormatDuration that turns seconds into hh:mm:ss.*
- *Add a script that switches to the Alarms page when a critical alarm comes.*

Tools: [`CreateProjectFile`](tools/CreateProjectFile.md) (`.js`, `.ts`, global functions), [`CreateControls`](tools/CreateControls.md) (a button's
action). Written by the HMI JavaScript helper.

### Server extensions (Node.js, .NET)

- *Create a server extension WeatherService that reads the outside temperature from an HTTP API every minute.*
- *Create an extension that counts the parts per hour from MAIN.nPartCounter.*
- *Create a C# extension that converts the batch counters into shift totals.*
- *Build an HMI page for the PartCounter extension.*

Node.js/TypeScript unless you name C# or .NET. Python extensions are not supported yet. An
extension uses what its platform itself has: further npm or NuGet packages are not installed.

| Extension | Needs |
| --- | --- |
| Node.js/TypeScript | Visual Studio with the Node.js development workload |
| C#/.NET | Visual Studio with the .NET desktop development workload, and the .NET extension container of the server (`tcpkg install TwinCAT.HMI.Server.NET`) |

Server extensions cannot be created in the TwinCAT XAE Shell.

Tools: [`CreateProject`](tools/CreateProject.md), [`ActivateExtension`](tools/ActivateExtension.md), [`RemoveExtension`](tools/RemoveExtension.md), [`ListCreatedVariables`](tools/ListCreatedVariables.md).

- The extension becomes a project of your solution, `<solution>\<Name>`, and is referenced
  by the HMI project, so a publish ships it. A project of that name already on disk is
  loaded into the solution instead of created.
- The agent writes the files only into the extension's folder and activates the extension
  in the same turn. The first start runs npm or the .NET build and can take a while. A
  compile error goes back to the agent, which fixes the code.
- If Visual Studio asks to reload the HMI project afterwards, choose **Reload**.
- *Remove the PartCounter extension* unregisters the extension, removes the HMI project's
  reference to it and deletes its project folder.

### Camera images

- *Show me the image of Camera1. Is the part in position?*

Tool: [`GetCameraImage`](tools/GetCameraImage.md).

### Starting over

- *HMI-Clear*

Only this exact phrase clears the HMI: every content page and every control on
`Desktop.view`, **hand-made ones included**, except the CoAgent control and its
containers, plus the stylesheets, scripts and Framework controls the agent created.
Phrases such as *clear the screen* or *start fresh* never trigger it. The agent does not
ask first.

### Files in your project

The server keeps a folder `.hmi` in the HMI project: what the project has installed, and a
copy of every page as the designer currently holds it. The agents read it first. It is
ignored by git and rewritten every session: delete it any time.

## What works where

| Feature | CoAgent, Copilot in VS 2026, VS Code, Claude Code | Copilot in VS 2022 |
| --- | --- | --- |
| HMI Designer agent with helpers | yes | tools only |
| Projects, packages, builds, pages, controls, layout, theme | yes | yes |
| Variables, historized data, camera | yes | yes |
| Server configuration, alarms, audit trail | yes | yes |
| Server extensions (Node.js, .NET) | yes | yes |
