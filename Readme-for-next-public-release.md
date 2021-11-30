# Workspaces Plus

![Artboard-2-3](https://user-images.githubusercontent.com/46250921/133352216-e0a2c9b6-070b-46f7-9a6f-d3a18f0c69b1.png)

Workspaces Plus is a plugin that expands the functionality of [workspaces](https://help.obsidian.md/Plugins/Workspaces) in [Obsidian](https://obsidian.md/).

# Demo
![workspaces-plus-v4-beta-demo](https://user-images.githubusercontent.com/89109712/144071953-2a271328-dc3c-495e-ab35-bcea8a02c883.gif)

# Native Workspace Enhancements
- Workspaces can now have descriptions which can be defined in the plugin settings UI and will be displayed beneath the workspace name in the quick switcher modals
- Workspaces will now save the file explorer fold state upon workspace save. This will allow you to more effectively managed complex folder structures.
- You can now override the filename for any of the panes in a workspace via the settings UI. See the section below, titled "What are Workspace File Overrides?" for more details.

# Mobile Support
Workspaces Plus now supports mobile as of version 0.4.x. A few enhancements have been made to improve the mobile experience such as:

- The plugin will keep track of the currently active platform **per platform**
	- Previously, `workspaces.json` only contained a single reference to `activeWorkspace` which meant this value was synced between devices and platforms when using sync.
	- With Workspaces Plus enabled, `activeWorkspace` will be handled independently between mobile and desktop
	- See the "Sync Considerations" section below for more details
- New icons in the workspace switcher to indicate whether or not a workspace was created on mobile
- New settings to enable sidebar ribbon icons to invoke the workspace and mode switchers
- New buttons in the switchers that allow for saving new workspaces and modes

You may be wondering why you need workspace management on mobile. While it's true that you probably won't be creating complex pane layouts on mobile, there are other features such as Workspace Modes that can make switching between settings on mobile considerably easier and more flexible.

# Workspace Modes
## What are Workspace Modes?
Modes are a new type of Workspace that can store settings. You can think of modes as settings presets that you can switch between or toggle off and on. When you select a Mode, it will apply the associated Mode settings to your currently active workspace. Nothing else about your current workspace is changed when selecting a Mode. Your current open files, pane sizes, sidebar state, etc, will all be untouched.

When you activate a Mode, all native Obsidian configuration changes* made while the Mode is active will be stored directly to the Mode.

Native Workspaces keep track of the currently active mode. This allows you to assign a Mode to any workspace and when you load that workspace, the associate Mode will load along with it.

When there are no Modes activated, the Workspaces Plus plugin will revert back to the `Global` settings state which is analogous to the way the default Obsidian settings management works. 

When you first enable the `Workspace Modes` setting, the plugin will take a snapshot of your current settings and store them as the `Global` state. Any configuration changes made while the `Global` Mode is active, gets stored automatically to the `Global` settings storage within the plugin.

## How do I activate a Workspace Mode?
First, ensure that the `Workspace Mode` setting has been enabled within the Workspaces Plus plugin settings. Once enabled, a new Mode indicator will show up in the status bar which will display the currently active mode (or `Global` if no mode is active). You can click the status bar item to bring up the Mode quick switcher.

There is also a command, `Open Workspaces Plus Modes`,which you can access via the command palette, hotkey, or cMenu button

Lastly, there are toggles you can enable in the plugin settings to enable a sidebar ribbon button.

## How do I create a Workspace Mode?
You can create a Workspace Mode by opening the Workspace Mode switcher, entering the name for your new mode, and clicking the "Save as new mode" button (or use the keyboard shortcut shift+enter).

Newly saved modes do not get activated automatically. If you want to activate and customize the new mode, open the Mode switcher and select the new Mode you just created. The Mode status bar indicator should update to reflect that you have the new mode active.

In terms of order of operations, it is recommended that you create a new mode, activate the mode, and then start customizing the settings you want for that mode. This will ensure you don't pollute your `Global` state or any of your existing modes with your settings changes.

## Do Workspace Modes support saving enabled plugin status or plugin configuration items?
Modes do not currently support changing plugin status. Modes also do not store any settings defined by plugins.

## What are the use cases for Workspace Modes?
Modes are useful for any situation where you have multiple settings that you want to quickly and easily switch between. Rather than trying to keep track of and change all of the different settings, themes, snippets, you can store your preferred settings as a Mode.

One example might be to have different settings for reading vs. writing. You could create a `Reading` mode and a `Writing` mode and switch between them, as needed.

In the `Reading` mode you might set:
- `Readable line length = True`
- `Spellcheck = False`
- `Theme = Yin & Yang`
- `Snippets = ["ReadingCSS"]`

In the `Writing` mode you might set:
- `Readable line length = False`
- `Spellcheck = True`
- `Theme = Primary`
- `Snippets = ["WritingCSS"]`

With these two modes defined, you can now apply one of these modes to your current workspace, switch between them or turn them off completely and revert to the `Global` settings state.


## What else can I do with Workspace Modes?
Under "Per Mode Settings", you'll find an option to "Save and load left/right sidebar state" for each of your defined modes. This setting will store the state of the left and right sidebars to your modes. This will allow you to have modes that apply settings AND also change the sidebar state.

An example use case might be a "Search" mode where you setup the left sidebar with a predefined search query and the right sidebar with your desired graph view settings. Now you can quickly apply the "Search" mode to bring up your desired sidebar layout and unapply the mode to return back to normal after you're done searching.

## What are Workspace File Overrides?
File overrides are a way to force a specific workspace pane to always load a specific file. You can think of these similar to "pinned" panes but they still allow you to navigate between files within that pane.

By default, file overrides don't provide a ton of benefit over pinned panes. The real benefit comes from the fact that you can use date template strings in your override file names. This means you can set your file override to: `Daily Notes/{{date}}.md` or `Daily Notes/{{date-7d}}.md` or `Daily Notes/{{date-1y}}.md`.

The File Overrides feature has full support for Periodic Notes so if you're referencing a daily, weekly, monthly, etc note that does not exist, Workspaces Plus will attempt to create it and render it with the appropriate periodic template. You can install the Periodic Notes plugin to fully customize how periodic notes are handled.

This is the first step towards enabling dynamic workspaces that have embedded logic rather than loading, predefined, static layouts.

# Sync Considerations
## Configuration files
- Obsidian Core Files
	- `app.json`
		- Contains all settings defined in the `Editor` and `Files & Links` tabs
	- `appearance.json`
		- Contains all settings defined in the `Appearance` tabs
	- `workspace`
		- Contains the current state of your workspace including currently open files, sidebar layout, and pane dimensions.
- Obsidian Core Plugin Files
	- `workspaces.json`
		- Contains all of the metadata associated to your saved workspaces. 
		- Keeps track of the the name of the most recently opened workspace.
		- The Workspaces Plus plugin stores additional metadata into this file including:
			- Mode workspaces contain their own copy of the native Obsidian settings
			- Normal workspaces contain a reference to the currently active Mode
			- Normal workspaces additionally store the state of the file explorer fold state
- Workspaces Plus Files
	- `data.json`
		- This file stores the settings related to Workspaces Plus. Notable settings include:
			- The `Global` settings state
			- The currently active workspace name for Desktop
			- The currently active workspace name for Mobile

## Obsidian Sync Recommended Settings
- Enable
	- Themes and snippets
		- This will ensure your actual themes and snippets are available across devices. Enabling this does not include active/enabled status.
	- Core plugin settings
		- This is required in order to get the `workspaces.json` file to sync across devices
	- Installed community plugins
		- This is required in order to get the Workspaces Plus `data.json` file to sync across devices
- Disable
	- Main Settings
		- If you leave this enabled, sync will conflict with Workspace Mode settings and possibly cause unintended changes to your Modes
	- Appearance Settings
		- If you leave this enabled, sync will conflict with Workspace Mode settings and possibly cause unintended changes to your Modes

## Third Party Sync Recommended Settings
- Exclude syncing
	- appearance.json
	- app.json
	- workspace
- Include
	- workspaces.json

# Troubleshooting

## My settings/workspaces/etc are incorrect/missing after using the plugin

If you encounter any issues, backups of your app.json, appearance.json, and workspaces.json can be found in the `<vault>/.obsidian/plugins/workspaces-plus` directory. In that directory, you'll find `appearance.json.bak` `app.json.bak` and `workspaces.json.bak` which were created whenever you first upgraded to the v0.4 version of Workspaces Plus. 

With Obsidian closed, you can copy these files into `<vault>/.obsidian` and remove the .bak suffix to restore your settings back to what they were prior to upgrading to Workspaces Plus v0.4.