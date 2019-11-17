VS Code allows you to connect to a remote (file) system over SSH via a [VS Code Extension](https://code.visualstudio.com/docs/remote/ssh)

![](https://code.visualstudio.com/assets/docs/remote/ssh/architecture-ssh.png)

This extension support this way of working with 2 big remarks:
- It does not (yet) work for Raspberry Pi's
- The user, used to login with, needs to have write access to your configuration, enable your user via:

  `sudo chown -R yourusername /home/homeassistant/.homeassistant/`

  replace `yourusername` with your username!