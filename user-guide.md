# User guide

The **HMI Designer** agent is used in the chat of the AI host. Through the HMI MCP server
it works with the HMI designer, the HMI server and the PLC. The installation is described in
[Setup](setup.md).

1. Open the HMI project in Visual Studio or TwinCAT XAE Shell. If no IDE is running, the
   MCP server opens the project there on the first request.
2. Open the chat (CoAgent: **TwinCAT > CoAgent > ChatWindow**) and select **HMI Designer**.
3. Describe the task. The agent reads the project first and asks before it installs a
   package or overwrites a file.

## Walkthrough

The walkthrough builds one project from scratch in the TwinCAT CoAgent in Visual Studio
2022, with a local PLC running a wind-turbine demo. The screenshots show the chat or the
result in the Live View.

### 1. Create the project

> Create a new HMI project called WindTurbineHmi.

The agent creates the project in the open solution and reports what it has: server
extensions, theme, and what is missing for a header and navigation. It places controls
only on a page the designer has loaded, so open `Desktop.view` in the designer if it asks.

![Create the project](images/01-create-project.png)

### 2. Let the agent design the overview

> Search my PLC for the wind turbine variables and build an overview page for the operator: the key values as gauges, the health of brake and supply, and a stop button. Install the BaseTemplate package in its latest version for the header and navigation.

Every tool call shows in the chat: the agent searches the PLC, maps the variables it
needs, installs the package, lays the page out in a grid, creates the controls and
checks the result in a layout preview.

The CoAgent stops a turn after 20 tool calls. Answer **Continue.** and the agent carries
on. The finished page, opened in the Live View (**TwinCAT HMI > Live View**):

![The overview page](images/02-overview.png)

### 3. Change details

> Yes, make the gauges round dials and read-only.

The rest of the page stays as it is.

![Round dials](images/03-iterate.png)

### 4. Theme

> Switch the HMI to the dark theme.

The agent switches the theme, makes the status texts readable on dark and names what it
left as it was, here the grey section icons.

![Dark theme](images/04-dark-theme.png)

### 5. Alarms

> Raise a warning alarm when the generator temperature is above 80 degrees and a critical one above 100. Add an alarm page with an event grid to the navigation.

The agent creates the page first. The alarms need a server extension the project does not
have, and installing a package means accepting a license, so the agent asks:

![The agent asks before installing](images/05-asks-first.png)

> Yes, install it and create the two alarms.

The HMI Server agent writes the alarm configuration. The demo's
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

A prompt that names no controls leaves the design to the agent. It works out from the PLC
symbols what the plant is, here a home energy system with solar, battery, grid, EV charger
and heat pump. It picks a matching overview, draws it as an SVG and places the live values
on the drawing, with the day's key figures beside it. Then it reports what it left off and
offers the next pages.

![Energy page](images/08-energy.png)

## Features

### Projects and packages

- *Create a new HMI project called LineDemo.*
- *Create a Framework project MyControls.* (a TypeScript Framework project with one
  control to start from)
- *What is in this HMI project?*
- *Which NuGet packages does this project use? Is there a newer Controls package?*
- *Install the BaseTemplate package.*
- *Build the project.*

A package change goes through the IDE that has the project open; installing and
uninstalling is confirmed first. The agent ends every task that changed the project with a
build and fixes the errors its own changes caused.

### Pages and files

- *Create a content page Settings.content.*
- *Add an EtherCAT diagnostics page.* (engineering item templates: Dashboard, Tiles,
  Settings, Events, EtherCAT Diagnostics, LoginPage and more)
- *Which pages does the project have? Open Overview.content.*
- *Delete the page Test.content.*

`.css` and `.js` files are registered in the project automatically.

### Controls

- *Add 4 toggle switches for MAIN.bool1 to MAIN.bool4 and one button that toggles all four.*
- *Show MAIN.fTemperature as a radial gauge from 0 to 120 °C with a readout below.*
- *Add a table of MAIN.aOrders with the columns id, product and quantity.*
- *Make the start button twice as wide and green.*
- *Remove the pie chart from the overview page.*

The core controls are Button, ToggleSwitch, TextBlock, TextBox, SpinBoxInput, ComboBox, Gauge,
PageTitle, SectionTitle, Image (icons and SVG drawings), TrendLineChart, BarChart,
PieChart, DataGrid, EventGrid, AuditTrailGrid, Region, AccordionNavigation, Header.
Controls from other installed packages are offered too.

### Custom controls

- *Create a new control RingGauge that shows a percentage as a ring, and place it bound to MAIN.nLevel.*
- *Create a Framework project MyControls with a status lamp control and use it in this HMI.*

The agent creates a Framework control, builds it and places it. A control to share between
projects goes into a Framework project of its own.

### Layout and preview

- *Lay out the overview in three columns: motor, temperatures, alarms.*
- *Show me a draft of the page before you build it.*
- *Check the current page for overlapping controls.*

### Designing a whole HMI

- *Search my PLC for variables an operator needs and build an HMI for them.*
- *Create an HMI with several pages: an event grid, a trend line chart and a page with gauges, with a navigation on the left.*

The agent designs the pages from the PLC symbols, as in step 8 of the walkthrough.

### Navigation and theme

- *Switch the HMI to the dark theme.*
- *Add a header with the user name, a theme switch and a logout button.*
- *Add a navigation on the left with Overview, Trends and Alarms.*

The themes are `Base` and `Base-Dark`. The header and navigation controls come from the package
`Beckhoff.TwinCAT.HMI.BaseTemplate`.

### PLC variables

- *What is the value of MAIN.nCounter?*
- *Set MAIN.fSetpoint to 42.5.*
- *Which variables does the conveyor have?*
- *Start the motor.*
- *Search the unmapped PLC variables too.*
- *Map PLC1.MAIN.stMotor::bStart.*

The agent searches the mapped symbols first, then the PLC, and maps the variables it
needs.

> **Writing a variable changes the running PLC.** Copilot and Claude Code ask before every
> tool call: check the value there before confirming.

### Historized data and charts

- *Historize MAIN.fTemperature.*
- *What was the average temperature in the last hour?*
- *Add a trend line chart of MAIN.fTemperature and MAIN.fPressure.*

A trend line chart needs historized variables.

### Server configuration and API

- *Which endpoints does the HMI server listen on?*
- *Add a user operator1 in the group operators.*
- *List all active alarms. Show the server diagnostics.*
- *What does the TcHmiEventLogger extension offer?*

### Alarms and audit trail

- *Raise a critical alarm when MAIN.bEmergencyStop is true.*
- *Warn when MAIN.fTemperature is above 80. Remove the alarms on MAIN.fPressure.*
- *Log every change of MAIN.fSetpoint in the audit trail and require a comment.*
- *Add an audit trail grid to the Settings page.*

Alarms have the severities Diagnostics, Verbose, Info, Warning, Error and Critical. They
show in an `EventGrid`, audit records in an `AuditTrailGrid`.

### JavaScript

- *When the reset button is pressed, write 0 to MAIN.nCounter and show a message.*
- *Create a global function FormatDuration that turns seconds into hh:mm:ss.*
- *Add a script that switches to the Alarms page when a critical alarm comes.*

The HMI JavaScript agent writes the code.

### Server extensions (Node.js, .NET)

- *Create a server extension WeatherService that reads the outside temperature from an HTTP API every minute.*
- *Create an extension that counts the parts per hour from MAIN.nPartCounter.*
- *Create a Node.js extension that converts the batch counters into shift totals.*
- *Build an HMI page for the PartCounter extension.*

Extensions are written in C#/.NET unless the prompt names Node.js, TypeScript or JavaScript.
Where no C#/.NET extension can be created, as in a Visual Studio without the .NET desktop
development workload, a prompt that names no language gets a Node.js extension. An
extension uses what its platform itself has: further npm or NuGet packages are not
installed.

| Extension | Needs |
| --- | --- |
| Node.js/TypeScript | Visual Studio with the Node.js development workload |
| C#/.NET | Visual Studio with the .NET desktop development workload, and the .NET extension container of the server (`tcpkg install TwinCAT.HMI.Server.NET`) |

Server extensions cannot be created in the TwinCAT XAE Shell.

- The extension becomes a project of the solution, `<solution>\<Name>`, and is referenced
  by the HMI project, so a publish ships it.
- If Visual Studio asks to reload the HMI project afterwards, choose **Reload**.
- *Remove the PartCounter extension* unregisters the extension, removes the HMI project's
  reference to it and deletes its project folder.

### Starting over

- *HMI-Clear*

Only this exact phrase clears the HMI: every content page and every control on
`Desktop.view`, **hand-made ones included**, except the CoAgent control and its
containers, plus the stylesheets, scripts and Framework controls the agent created.
Phrases such as *clear the screen* or *start fresh* never trigger it. The agent does not
ask first.

### Files in the project

The server keeps a folder `.hmi` in the HMI project: what the project has installed, and a
copy of every page as the designer currently holds it. The agents read it first. It is
ignored by git, rewritten every session and can be deleted at any time.

## Tools

The agents work through these tools of the HMI MCP server. The host shows each call in the
chat.

| Tool | Does |
| --- | --- |
| **Projects and packages** | |
| `CreateProject` | Creates an HMI project, a Framework project or a server extension project in the open solution. |
| `GetLoadedHmiInfo` | Reads the open project: the controls on a page, the content pages and the theme. |
| `NuGetPackage` | Lists, searches, installs and uninstalls the NuGet packages of a project. |
| `BuildProject` | Builds a project in the IDE that has it open. |
| **Pages and files** | |
| `CreateProjectFile` | Creates a content page, view, stylesheet, script or other project file. |
| `RemoveProjectFile` | Deletes a project file. |
| `ShowContentPage` | Opens a page in the designer. |
| `SetLocalizedTexts` | Adds, changes or removes texts in the localization files. |
| `ClearHMI` | Clears the HMI (see [Starting over](#starting-over)). |
| **Controls and layout** | |
| `CreateControls` | Creates controls on a page or in a grid cell. |
| `CreateGrid` | Divides a page area into columns and rows. |
| `UpdateControls` | Changes the properties, size and position of existing controls. |
| `RemoveControls` | Removes controls from a page. |
| `DescribeControl` | Returns the properties of a control type. |
| `DraftScreenshot` | Renders a layout preview, planned or as built. |
| `ChangeTheme` | Switches the theme. |
| **PLC variables and data** | |
| `ListSymbols` | Lists the PLC programs, GVLs and extensions, and the mapped and unmapped variables below them. |
| `MapSymbols` | Maps the chosen PLC variables on the server. |
| `ExecuteApiRequest` | Reads, writes and calls HMI server symbols: variables, alarms, audit trail, users. |
| `GetHistorizedData` | Reads the history of a historized variable. |
| **Server and extensions** | |
| `GetServerConfigProperty` | Reads a server configuration property with its schema and current value. |
| `GetExtensionDocumentation` | Returns the symbols and configuration of a server extension. |
| `ListCreatedVariables` | Lists the variables of a generated server extension. |
| `ActivateExtension` | Activates a server extension and waits until it runs. |
| `RemoveExtension` | Removes a server extension from the server and the project. |
