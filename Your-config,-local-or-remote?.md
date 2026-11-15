I often get the question if this extension will provide access to the files on the (remote) Home Assistant host.

The answer is no. This extension runs on the machine with VS Code and needs the configuration files locally. 

There are a couple of tricks to be able to work on 'remote' files:

- Via the [Hassio Samba Share add-on](https://www.home-assistant.io/addons/samba/)
  
  With this add-on, you can directly work on your files via a network share.

- Via the [Hassio VS Code Add-on](https://github.com/hassio-addons/addon-vscode/tree/master) which comes with the original Home Assistant Config Helper extension pre-installed

- Via [VS Code Remote development](https://code.visualstudio.com/docs/remote/remote-overview). This does not seem to work on a Raspberry Pi, but technically this should work (I've not tested it)
