# ACC navigator — opening cloud models
{: .no_toc }

<details open markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

The command opens Revit cloud models and automatically handles known warnings that may appear during opening. To find a model, use the Autodesk Docs tree, search loaded data, favorites, or the history of visited folders and opened models.

## Demo video

<video autoplay muted controls playsinline preload="metadata" width="960" style="max-width: 100%; height: auto;">
  <source src="https://github.com/SnrBim/BimTools/releases/download/v26.26/demo.mp4" type="video/mp4">
  Your browser does not support HTML video. <a href="https://github.com/SnrBim/BimTools/releases/download/v26.26/demo.mp4">Watch the demo video</a>.
</video>

![Main window: tree, search, favorites, and history](ui.png)

## Open a model

1. Sign in to Autodesk in Revit and launch **ACC nav** from the BIMTools ribbon.
2. Expand the account, project, and folders in the tree. When you first open a branch, its contents are loaded from Autodesk Docs.
3. Double-click a Revit cloud model. You can also right-click it and select **Open (same as double-click)**.
4. The tree window closes and Revit opens the model.

The command opens only Revit cloud models; other files may appear in the tree, but cannot be opened with this command. Opening cloud models is supported in Revit 2021 and later.

### Automatic warning handling

During opening, the command automatically clicks buttons in Revit warnings so they do not interrupt the process.

If a Revit dialog remains open, send its screenshot and the log file to the tool's author to help add automatic handling for it.

### Opening with workset options

Right-click a model and select an option:

- **Open (same as double-click)** — open the model with the usual Revit settings, without a workset mode specified by the command.
- **Open with all worksets open** — open all worksets.
- **Open with all worksets closed** — open user-created worksets closed.
- **Open with last viewed worksets** — use the last saved workset state.

Individual worksets cannot be selected in this window.

![Model context menu with opening options](model-menu.png)

## Autodesk Docs tree

The left side of the window shows accounts, projects, folders, and files for the current Revit year. Contents are loaded selectively: when you expand a project or folder, the command may also preload its immediate subfolders.

Folder navigation is synchronized with the Revit Home browser. Use the tree for quick navigation and the built-in browser for additional actions not available in ACC navigator.

- Click an account, project, or folder to expand or collapse it. Contents are refreshed when expanded. If it contains a chain of folders with a single nested item, part of the chain may expand automatically.
- The number after a name shows the number of immediate items found. A faded name with zero means the item had no children when it was last loaded.
- Hover over an item to see details: its full name, check time, and, when available, visit or file information.
- The **↻** symbol that appears when hovering over an expanded item refreshes its contents, just as collapsing and expanding it again would. Clicking the year refreshes the account and project list.

### Navigation and branch controls

- Drag the tree with the left mouse button; use the wheel to zoom.
- Double-click the middle mouse button to fit the visible tree in the window.
- Use the mini-map to see an overview and drag to the desired area.
- **Ctrl + click** or **Shift + click** an account, project, or folder to collapse the branch and all its descendants.
- **Alt + click** or shake an item to isolate its branch. Other branches collapse, while the selected branch keeps its state.

Both actions are also available in the context menu.

### Visit markers

The circle next to a folder shows when it was visited; next to a file, when the model was opened:

- green — the last 15 minutes;
- blue — today, excluding the last 15 minutes;
- purple — up to 7 days ago;
- gray — up to 30 days ago;
- light gray — more than 30 days ago;
- empty circle — no visit or opening recorded.

Among neighboring folders or files in the same color group, a brighter shade indicates a more recent visit or opening; a paler shade indicates an older one.

### Context menu

Right-click an account, project, folder, or file. The menu depends on the selected item.

- **View online in web browser** — open the folder in Autodesk Docs in a browser.
- **Copy name** and **Copy path** — copy the original name or Autodesk Docs path.
- **Copy identifiers** — copy available folder or file identifiers; these can help when requesting support.
- **Set alias…** — set a display name. Leave the field empty to remove the alias.
- **Favorite flag color** — mark the item with a colored flag or remove it with **×**.

Aliases and flags are stored locally and do not rename items in Autodesk Docs. The flag color is chosen by the user and is unrelated to the visit marker color.

![Folder context menu: alias, flag, and branch actions](folder-menu.png)

## Right panel

Drag the divider between the panel and the tree to change its width. Clicking a search result or list entry shows the item in the tree. To open a model, double-click it in the tree.

### Search

Enter part of a name or alias in **Search cached items**. The search uses only data already in the local cache, including previously loaded collapsed branches. It does not search all of Autodesk Docs or load unknown folders automatically.

Hover over a result to highlight its available path in the tree.

![Cache search and highlighted path in the tree](search.png)

### Favorites

**Favorites** shows items marked with a flag or given an alias.

### Visit history

**Visit history** shows up to 1,000 recently visited folders and opened models.

Hover over a favorite or history entry to highlight its path in the tree and related folder entries from the same project. **Short names** shortens long names in both sections; hover to see the full name and path.

## Tree settings

In **Tree settings**, you can choose a theme, adjust its background, shorten names, hide the mini-map and legend, or clear the cache. Themes with a background image are marked with a dot **•**. **Soft** softens the colors of the two basic themes, light and dark.

![Tree settings: theme, background, name width, and cache clearing](settings.png)

## Cache

The command first shows available local data, which may not reflect the latest changes in Autodesk Docs. Refresh the relevant branch if its contents have changed.

## If data does not load

Check whether the data is available in the built-in Autodesk Docs browser in Revit Home.

- If it is not available there either, check your Autodesk sign-in and project access permissions.
- If it is available in Revit Home but does not load in the tree, contact the developer and attach the log file.

The Revit Home integration is currently experimental and may be unstable.

