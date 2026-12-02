# Tool Reference

The tools the TwinCAT HMI MCP server offers to an AI host. The agents pick them on
their own; this reference is for reading a tool call in the chat and for hosts and
agents of your own.

## Designer and project tools

| Name | Text |
| ---- | ---- |
| [ChangeTheme](ChangeTheme.md) | Changes the current theme. |
| [ClearHMI](ClearHMI.md) | Clears the HMI project. |
| [CreateProjectFile](CreateProjectFile.md) | Creates a project file and writes its content in one call. |
| [RemoveProjectFile](RemoveProjectFile.md) | Deletes a project file. |
| [SetLocalizedTexts](SetLocalizedTexts.md) | Adds, changes or removes texts in the project's existing .localization files, one file per locale, and leaves every other key as it is. |
| [CreateControls](CreateControls.md) | Creates controls on a page or inside a Grid column. |
| [CreateGrid](CreateGrid.md) | Creates a TcHmiGridContainer (framework 14.4+) that divides a page area into columns (and optionally multiple rows). |
| [DescribeControl](DescribeControl.md) | Returns the props and binding field for a control type usable with CreateControls. |
| [DraftScreenshot](DraftScreenshot.md) | Renders a layout mockup as a screenshot. |
| [ExecuteApiRequest](ExecuteApiRequest.md) | Reads, writes and calls HMI server symbols. |
| [FindVariables](FindVariables.md) | Finds variable names that fit well to a users request. |
| [GetCameraImage](GetCameraImage.md) | Captures an image from an attached camera. |
| [GetHistorizedData](GetHistorizedData.md) | Get the historic data of a variable with the tag 'historized'. |
| [GetLoadedHmiInfo](GetLoadedHmiInfo.md) | Gets information about the currently loaded HMI project. |
| [RemoveControls](RemoveControls.md) | Removes controls from the specified page. |
| [UpdateControls](UpdateControls.md) | Changes props and geometry of controls already on a page, in place, in one call. |
| [ShowContentPage](ShowContentPage.md) | Opens a content page, a .view or Desktop.view in the editor. |
| [CreateProject](CreateProject.md) | Creates a TwinCAT HMI project with the HMI engineering's own New Project, in the Visual Studio or XAE Shell this server runs under, else any running one. |
| [BuildProject](BuildProject.md) | Builds a project in the Visual Studio or XAE Shell that has it loaded, as its Build Project does. |
| [NuGetPackage](NuGetPackage.md) | Manages the NuGet packages of a TwinCAT HMI project, as the IDE's NuGet Package Manager does. |

## Server tools

| Name | Text |
| ---- | ---- |
| [GetExtensionDocumentation](GetExtensionDocumentation.md) | Get reference information for an HMI server extension (domain). |
| [GetServerConfigProperty](GetServerConfigProperty.md) | Find a config property for a given query and return its full path, schema, and current runtime value in one call. |

## Server extension tools

| Name | Text |
| ---- | ---- |
| [ActivateExtension](ActivateExtension.md) | Activate the given extension and wait until it is initialized. |
| [RemoveExtension](RemoveExtension.md) | Remove an extension from the HMI server. |
| [ListCreatedVariables](ListCreatedVariables.md) | List all created variables in the HMI project by the generated extension. |
