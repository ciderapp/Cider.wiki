# Getting Started
Step by step:
* Create a plugins folder in the Cider user data directory named `plugins`
* Create a folder for your plugin
* In this folder run `npm init` and fill in the plugin information
<details>
<summary markdown="span">PluginEnv</summary>

When plugins are loaded in Cider the `constructor()` in the plugin class is passed a `PluginEnv` object, this object contains:
  * `app` - The Electron app
  * `store` - Electron Store
  * `utils` - Cider utils
  * `win` - The renderer window
  * `dir` - Path to the plugin directory
  * `dirName` - Plugin directory name

</details>