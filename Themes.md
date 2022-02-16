## Creating a theme (WIP)
* If one does not already exist, create a new theme directory in the user data folder.
  * **Windows:** `%appdata%/Cider/themes`
  * **Mac:** `~/Library/Application Support/Cider/themes`
  * **Linux:** `~/.config/Cider/themes`
* Create a new folder in the themes directory with the name of your theme.
  * This folder needs to contain the following files:
    * `index.less` - The main theme file
    * `theme.json` - Contains several properties for your theme
  * You can clone a starter template from here: [Theme Starter Template](https://github.com/ciderapp/CiderThemeTemplate)
* In Cider, select the theme in the settings.
* To enable hot reloading for the theme, open the DevTools and enter `less.watch()` in the console.

### Theme definitions (theme.json)
`theme.json` files require the following properties:
* `name` - The name of the theme
* `description` - Brief description of the theme
* `version` - Version of the theme
* `author` - Theme authors
* `github_repo` - The source repository of the theme, this is required for Cider to automatically update the theme.  Formatted `<owner>/<repo_name>`

### Using Resources in Themes (Images, Fonts, etc.)
Resources in the theme can be accessed by their filenames in the theme folder.

Examples: 

`background: url("my_image.png")`

`@import url('another_less_file.less')`

### Publishing to GitHub
Once you have completed your theme its time to publish!
Create a new repository for the theme and upload the files in the same structure as [the starter template](https://github.com/ciderapp/CiderThemeTemplate).

To have the theme indexed into Cider's built in theme explorer, add `cidermusictheme` as a topic on the repository.

Themes from GitHub in Cider will display the repos README.md file within the Explore Themes on GitHub page, so be sure to include some screenshots showing off your theme.

## Creating a theme (basic)
* If one does not already exist, create a new theme directory in the user data folder.
  * **Windows:** `%appdata%/Cider/themes`
  * **Mac:** `~/Library/Application Support/Cider/themes`
  * **Linux:** `~/.config/Cider/themes`
* Create a `theme.less` file with the name of the theme.
* In Cider, select the theme in the settings.
* To enable hot reloading for the theme, open the DevTools and enter `less.watch()` in the console.

## Resources
* The default styles.less can be found in: [src/renderer/style.less](https://github.com/ciderapp/Cider/tree/main/src/renderer/style.less)
* [Less.js documentation](https://lesscss.org/)