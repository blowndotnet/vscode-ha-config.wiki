A couple of FAQs

1. **How do I turn on the extension for my configuration files?**

   In a folder the extension recognises as a Home Assistant configuration, it sets the language of `.yaml` files to 'Home Assistant' itself, in the workspace settings. To stop it doing that, turn on the `vscode-ha-config.disableAutomaticFileAssociation` setting.

   Otherwise, set the language to 'Home Assistant' with the language picker:

   <img src="https://raw.githubusercontent.com/blowndotnet/vscode-ha-config/dev/assets/select_language.png" width="250"/>

   or for the whole folder, in a `.vscode/settings.json` file in your Home Assistant configuration folder:

   ```json
   {
     "files.associations": {
       "*.yaml": "home-assistant"
     }
   }
   ```

   [The VS Code docs](https://code.visualstudio.com/docs/languages/overview#_changing-the-language-for-the-selected-file) also explain how to change the language of a file or set a default for '.yaml' files.

2. **How do I open files on my remote Home Assistant host?**

   [Read the answer here](https://github.com/blowndotnet/vscode-ha-config/wiki/Your-config,-local-or-remote%3F)

3. **I get errors on my configuration but they're wrong**

   Check whether they come from the YAML parser ([read more](https://github.com/blowndotnet/vscode-ha-config/wiki/Is-it-the-YAML-parser%3F)). Otherwise fix the schema yourself ([read more](https://github.com/blowndotnet/vscode-ha-config/wiki/HowTo:-Update-the-schema's)) or [create an issue](https://github.com/blowndotnet/vscode-ha-config/issues/new/choose).

   If the error is about an entity, area, device or other ID that exists somewhere else, for example on another instance, you can silence it with a comment. See [Ignoring validation warnings](https://github.com/blowndotnet/vscode-ha-config#ignoring-validation-warnings) in the README.

4. **I can't connect to Home Assistant**

   See [Configure connection and authentication](https://github.com/blowndotnet/vscode-ha-config/wiki/Configure-connection-and-authentication#troubleshooting-connection-issues).

5. **Where do I find the logs?**

   In VS Code, go to `View > Output` and pick one of these in the list at the top right of the Output panel:

   - **Home Assistant Language Server**: the main log, including connecting to Home Assistant, validation and completion.
   - **Home Assistant Auth**: where the URL and token come from and when they're sent to the language server.
   - **Home Assistant Auth Debug**: the report written by **Debug Home Assistant Authentication**.
