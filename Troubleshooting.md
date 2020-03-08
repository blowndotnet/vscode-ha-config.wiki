A couple of FAQ's

1. **How do I turn on the extension for my configuration files?**

   Make sure the Language is set to 'Home Assistant' using the language picker:

    <img src="https://raw.githubusercontent.com/keesschollaart81/vscode-home-assistant/dev/assets/select_language.png" width="250"/>

    and/or pin it via a `./vscode/settings.json` file in your Home Assistant configuration folder:

    ``` yaml
    {
        "files.associations": {
            "*.yaml": "home-assistant"
        }
    }
    ```
    
    [The VS Code docs](https://code.visualstudio.com/docs/languages/overview#_changing-the-language-for-the-selected-file) also explain how to set the 'Home Assistant' language as default for '.yaml' or for a workspace (via a settings file).

2. **How do I open files on my remote Home Assistant host?** 

   [Read the answer here](https://github.com/keesschollaart81/vscode-home-assistant/wiki/Your-config,-local-or-remote%3F)

3. **I get errors on my configuration but they're wrong**

   Fix this schema or logic yourself ([read more](https://github.com/keesschollaart81/vscode-home-assistant/wiki/HowTo:-Update-the-schema's)) or create an Issue in this repository

4. ** Where do I find the logs? **
   
   In VS Code, go to `View > Output`. In the bottom of VS Code, in the Output Pane, select 'Home Assistant'.

   ![image](https://user-images.githubusercontent.com/6755359/76163053-4665c800-6143-11ea-8b37-8b9193ae75fa.png)
