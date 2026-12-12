# UiPath Standalone Workflow Reader

A single-file, read-only viewer for UiPath XAML projects. Use it to trace automation logic, inspect expressions, and review arguments before rebuilding a workflow in Automation Anywhere. It runs locally in a browser using built-in browser APIs and requires no UiPath installation, license, or third-party libraries.

## Open a project

1. Download [Workflow Reader.html](./Workflow%20Reader.html) using GitHub’s **Download raw file** button, or clone this repository.
2. Open the HTML file in Edge or Chrome. There is no build or install step.
3. Choose **Open project folder** and select the folder containing your project's `project.json`. Choose **Open files** to inspect individual XAML files, or **Explore an example** to try the viewer before opening a project.

## Read a workflow

- Double-click a state or flowchart node to open its activities. Expand sequences, loops, branches, and exception handlers in the main canvas.
- Select an activity to inspect its saved properties. Use the **Variables** and **Arguments** tabs below the canvas to review declarations, directions, types, scopes, and defaults.
- On an **Invoke Workflow File** activity, choose **View arguments** to see the caller’s input expressions and output destinations. Choose **Open workflow** to follow a literal file path within the loaded project. For paths computed at runtime, select the destination in Project Explorer.
- Drag file tabs to reorder them. Drag panel dividers to resize the workspace, or click a panel heading to collapse it.

## Local storage and recent projects

The viewer reads workflow source as data and makes no external network requests. It stores a snapshot of the selected XAML files in IndexedDB and saves navigation and panel preferences in the browser profile. **Recent projects** restores each project’s tabs and reading position. Open the project folder again to read changes from disk.

Use the same browser profile and HTML file location to resume a saved session. **Forget this project** removes the selected project's saved copy from the reader. The original project files stay on disk.

## Supported input

The reader needs readable `.xaml` source. It displays the activity definitions and properties present in those files. Compiled-only packages and the internal implementation of custom activities require other source material. Workflow review is offline and read-only throughout.
