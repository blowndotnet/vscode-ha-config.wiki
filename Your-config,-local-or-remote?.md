Does this extension open the files on your Home Assistant host?

No. The extension works on the configuration files that VS Code has open, so VS Code needs to reach them. There are a few ways to work on the files of your Home Assistant host:

- **The [Samba share add-on](https://github.com/home-assistant/addons/tree/master/samba)**: open your configuration folder as a network share.
- **The [Studio Code Server add-on](https://github.com/hassio-addons/addon-vscode)**: VS Code in your browser, running on your Home Assistant host. It comes with the original Home Assistant Config Helper extension. To use HA Config instead, install it from the Extensions view (it's [on Open VSX](https://open-vsx.org/extension/blown/vscode-ha-config)) and disable the original, so you don't get every warning twice.
- **[VS Code Remote Development](https://code.visualstudio.com/docs/remote/remote-overview)**, for example over SSH. See [VS Code Remote SSH](VS-Code-Remote-SSH).
