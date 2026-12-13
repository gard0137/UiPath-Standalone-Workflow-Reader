# UiPath Standalone Workflow Reader

A single-file, read-only viewer for UiPath XAML projects. Use it to trace automation logic, inspect expressions, and review arguments before rebuilding a workflow in Automation Anywhere. It runs locally in a browser using built-in browser APIs and requires no UiPath installation, license, or third-party libraries.

**[Explore REFramework in the live demo](https://gard0137.github.io/UiPath-Workflow-Reader/Workflow%20Reader.html?demo=reframework)**

Start in `Main.xaml` and double-click **Initialization**. On **Invoke InitAllSettings workflow**, choose **Open workflow** to see how the framework loads configuration settings. Click `out_Config` in **Arguments** to trace where the dictionary is populated and passed back to the caller.

[![Open the live REFramework demo showing the four states of Main.xaml](docs/screenshots/state-machine.png)](https://gard0137.github.io/UiPath-Workflow-Reader/Workflow%20Reader.html?demo=reframework)

The demo includes all 13 XAML workflows from [UiPath’s REFramework template](https://github.com/UiPath/ReFrameWork/tree/9778e76f06899eb9b5def1570fadd0fe6b8bddf2), distributed under the [MIT license](https://github.com/UiPath/ReFrameWork/blob/9778e76f06899eb9b5def1570fadd0fe6b8bddf2/LICENSE). It opens in memory and keeps your saved projects separate.

## Open a project

1. Download [Workflow Reader.html](./Workflow%20Reader.html) using GitHub’s **Download raw file** button, or clone this repository.
2. Open the HTML file in Edge or Chrome. There is no build or install step.
3. Choose **Open project folder** and select the folder containing your project's `project.json`. Choose **Open files** to inspect individual XAML files, or **Explore an example** to try the viewer before opening a project.

## Read a workflow

- Choose **Search** in Project Explorer or press **Ctrl+Shift+F** (**Cmd+Shift+F** on Mac) to search names, activity types, and saved expressions across every loaded XAML file. Results are grouped by file. Select a result to open the activity, or select a declaration to see its row in **Variables** or **Arguments**. The result list stays open so you can follow the next match.
- Click a name in **Variables** or **Arguments** to find its usages. Select a usage to jump to the activity and see the expression. For a workflow argument, the list also includes caller mappings from **Invoke Workflow File** activities whose saved paths resolve to that workflow. A path computed at runtime can only be traced manually.
- Click a filename to fold or unfold its matches. With several matching files, choose **Collapse files** and open only the files you want to inspect. **Back to search** restores your text query after viewing usages.
- Select a state or flowchart node to highlight its outgoing routes and destinations. Double-click to open it. **Reading size** keeps large diagrams legible while you scroll. **Fit diagram** shows the whole map.
- Follow the arrows in a sequence. Within an activity, the canvas groups the loop body, **Then** and **Else** branches, named switch cases, and **Try**, **Catches**, and **Finally** sections. Assignments show the destination alongside the assigned value.
- Collapse a complex activity to see its summary, or choose **Use saved folds** to apply the expanded and collapsed states recorded in the XAML. **View parent** moves up one level within the current workflow.
- Select an activity to inspect its saved properties. Use the **Variables** and **Arguments** tabs below the canvas to review declarations, directions, types, scopes, and defaults.
- On an **Invoke Workflow File** activity, choose **View arguments** to see the caller’s input expressions and output destinations. Choose **Open workflow** to follow a literal file path within the loaded project. For paths computed at runtime, select the destination in Project Explorer.
- Drag file tabs to reorder them. Drag panel dividers to resize the workspace, or click a panel heading to collapse it.

In REFramework’s `InitAllSettings.xaml`, the row loop checks for a nonempty name before adding the row’s value to `out_Config`. The Arguments panel shows the inputs and output for the workflow.

![Expanded row loop showing the If condition, dictionary assignment, and workflow argument declarations](docs/screenshots/nested-workflow.png)

On the calling activity, **View arguments** shows where each value comes from and where it goes. Here, the caller receives `out_Config` in its `Config` variable.

![Invoke arguments dialog showing the configuration file and sheet inputs and the output mapped to Config](docs/screenshots/invoke-arguments.png)

## Local storage and recent projects

The viewer reads workflow source as data and makes no external network requests. It stores a snapshot of the selected XAML files in IndexedDB and saves navigation and panel preferences in the browser profile. **Recent projects** restores each project’s tabs and reading position. Open the project folder again to read changes from disk.

Use the same browser profile and HTML file location to resume a saved session. **Forget this project** removes the selected project's saved copy from the reader. The original project files stay on disk.

## Supported input

The reader needs readable `.xaml` source. It displays the activity definitions and properties present in those files. Compiled-only packages and the internal implementation of custom activities require other source material. Workflow review is offline and read-only throughout.
