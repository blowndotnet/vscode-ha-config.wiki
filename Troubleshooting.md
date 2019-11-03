1. Make sure the Language is set to 'Home Assistant' using the language picker:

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