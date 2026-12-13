VS Code can work on the files of another machine over SSH with the [Remote - SSH extension](https://code.visualstudio.com/docs/remote/ssh). HA Config then runs on that machine, next to your configuration.

![](https://code.visualstudio.com/assets/docs/remote/ssh/architecture-ssh.png)

To use it:

- Install HA Config on the remote side: in the Extensions view, choose **Install in SSH: …**.
- Open the folder that contains your `configuration.yaml`, for example `/config` on Home Assistant OS with the SSH add-on, or the configuration folder of your Container or Core install.
- The user you log in with needs write access to the configuration folder.

Check [the Remote - SSH requirements](https://code.visualstudio.com/docs/remote/ssh#_system-requirements) for the remote machine. On Home Assistant OS, the SSH add-on runs in its own container, so check that it meets them too. If it doesn't, see [Your config, local or remote?](Your-config,-local-or-remote%3F) for other ways to work on your files.
