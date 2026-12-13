# Authentication

This page explains how the HA Config extension connects to Home Assistant, where it gets your Home Assistant instance URL and Long-Lived Access Token, and how to manage them.

You can store one URL and token for all your workspaces, or give a workspace its own connection in its workspace settings. See [Use a different instance per workspace](#use-a-different-instance-per-workspace).

The extension offers these commands for managing and checking your connection:

- **Manage Home Assistant Authentication**: set or clear the stored URL and token, view them (obscured), or test the connection.
- **Test Home Assistant Connection**: checks that the extension can reach your Home Assistant instance with the credentials it's using.
- **Debug Home Assistant Authentication**: shows where the URL and token come from, whether the token is valid, and the result of a connection test.
- **Repair Home Assistant Authentication Configuration**: moves credentials left in your user settings into secure storage.

## Where the URL and token come from

**In a trusted workspace that sets `vscode-ha-config.hostUrl` or `vscode-ha-config.longLivedAccessToken` in its workspace settings**, both come from the workspace settings. Nothing else is used, even if one of them is missing. That way your stored token is never sent to a URL the workspace chose, or the other way round. If the workspace sets only one of them, the extension warns you and links to the workspace settings.

**Otherwise**, the extension looks up the URL and the token separately, in this order, and uses the first one it finds:

1. **VS Code SecretStorage** (most secure): the credentials you stored with **Manage Home Assistant Authentication**. They're kept in your operating system's credential store and used in every workspace.
2. **Environment variables**: `HASS_SERVER` for the URL, and `HASS_TOKEN` (or `SUPERVISOR_TOKEN`) for the token.
3. **User settings**: `vscode-ha-config.hostUrl` and `vscode-ha-config.longLivedAccessToken` in your user `settings.json`. This is the legacy method. These values are moved to SecretStorage automatically.

Workspace settings are ignored while a workspace is untrusted (Restricted Mode). When you trust the workspace, the extension switches to the workspace's connection straight away.

## Use a different instance per workspace

If you work on configurations for more than one Home Assistant instance, you can point each workspace at its own instance:

1. Open the workspace settings: run **Preferences: Open Workspace Settings (JSON)** from the Command Palette.
2. Add both the URL and the token:

   ```json
   {
     "vscode-ha-config.hostUrl": "http://homeassistant.local:8123",
     "vscode-ha-config.longLivedAccessToken": "<your long-lived access token>"
   }
   ```

3. Make sure you trust the workspace. Workspace settings aren't used in Restricted Mode.

Things to know:

- **Set both values.** When the workspace sets either one, both come from the workspace, and your stored credentials aren't used there.
- **Keep the token out of version control.** The workspace `settings.json` (in the `.vscode` folder) is plain text. Add `.vscode/settings.json` to your `.gitignore` if the folder is a Git repository.
- **Workspace settings stay where they are.** Only your user settings are moved to SecretStorage. The workspace's URL and token are never copied into SecretStorage or used by other workspaces.
- **The stored credentials are separate.** In a workspace with its own connection, **Set Token** warns you that it changes the stored credentials used by other workspaces, and offers to open the workspace settings instead.

To go back to your stored credentials, remove both settings from the workspace settings.

## Environment variables

You can use these environment variables:

- `HASS_SERVER`: your Home Assistant instance URL.
- `HASS_TOKEN`: your Home Assistant Long-Lived Access Token.
- `SUPERVISOR_TOKEN`: set automatically when running in the Home Assistant OS/Supervised environment (for example, the Studio Code Server add-on). If no URL is set, the extension then uses the Supervisor API at `http://supervisor/core`.

Environment variables are only used when SecretStorage has no value, and never in a workspace that sets its own connection.

## Managing your stored credentials

1. **Open the Command Palette**: press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS).
2. **Run** `Home Assistant: Manage Home Assistant Authentication`.
3. **Choose an action**:

    - **Set Home Assistant Instance URL**: enter your instance URL (for example, `http://homeassistant.local:8123` or `https://your_domain.duckdns.org`). It's stored securely.

    - **Set Token**:
        1. You're asked for your Home Assistant instance URL first, so the token is always stored with the instance it belongs to.
        2. Next, paste your Long-Lived Access Token.
        3. The URL and token are stored together. If you cancel either prompt, or storing fails, the stored URL and token are left unchanged.

    - **Clear Token** / **Clear Home Assistant Instance URL**: removes the stored token or URL from secure storage, after you confirm.

    - **View Auth Details (Obscured)**: shows the URL in use and a partially hidden version of the token, so you can check which credentials the extension is using without exposing the token.

    - **Test Connection**: tests the connection with the credentials in use (see below).

These actions change the credentials in SecretStorage. In a workspace with its own connection, edit the workspace settings instead.

## Testing your connection

1. **Open the Command Palette**: press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS).
2. **Run** `Home Assistant: Test Home Assistant Connection`.
3. **View the result**: the extension connects with the credentials it's using (the workspace's own, or your stored ones) and tells you whether the connection worked. If the URL or token is missing, it offers to set it. If a workspace sets only one of them, it tells you to fix the workspace settings.

## Advanced authentication management

1. **Home Assistant: Debug Home Assistant Authentication**
    - Writes a report to the Output panel. It shows where the URL and token come from (workspace settings, SecretStorage, environment variables or user settings), details about the token (such as its expiry, if it's a JWT), and the result of a connection test.
    - Use it to see exactly which credentials the extension is using and to diagnose connection problems.

2. **Home Assistant: Repair Home Assistant Authentication Configuration**
    - Moves a URL or token left in your user settings into SecretStorage and removes it from your user settings. It doesn't touch workspace settings.
    - Use it if your credentials don't seem to be stored correctly, or you had problems after an update.

## Migrating credentials from settings

Starting with v1.44.0, the extension (then called Home Assistant Config Helper) stores your URL and token with VS Code's SecretStorage API. Your credentials are kept in your operating system's credential manager (Keychain on macOS, Windows Credential Manager, or Secret Service/libsecret on Linux) instead of in `settings.json`, so they're not exposed when you share or sync your settings.

If your user settings still contain a URL or token and SecretStorage doesn't have one yet, the extension moves it to SecretStorage, removes it from your user settings and shows a notification. When **Set Token** or **Set Home Assistant Instance URL** stores a new value, it also removes the old copy from your user settings, and tells you which setting to remove yourself if that fails. Workspace settings are never migrated.

## Troubleshooting connection issues

If you have authentication problems:

1. Run **Debug Home Assistant Authentication** to see which URL and token, and from where, the extension is using.
2. If the workspace has its own connection, check that its workspace settings set both the URL and the token, and that the workspace is trusted.
3. Check whether your token has expired (JWT tokens have an expiry date).
4. Check that the right Home Assistant instance URL is configured.
5. For TLS certificate problems:
    - If Home Assistant's certificate comes from your own or your company's certificate authority, trust it in your operating system. The extension trusts the certificate authorities your operating system trusts, unless you turn off `vscode-ha-config.useSystemCertificates`.
    - As a last resort, turn on `vscode-ha-config.ignoreCertificates`. It accepts any certificate, so the connection is no longer protected from someone in between.
6. Check the **Home Assistant Language Server** and **Home Assistant Auth** logs in the Output panel (`View > Output`).

## Security considerations

- Stored credentials are kept only on your device, in your operating system's credential store.
- No authentication details are sent to any third party.
- If you use VS Code's Settings Sync, your stored credentials are NOT synced between devices.
- A token in a workspace's settings is stored in plain text in that workspace's `.vscode/settings.json`. Keep that file out of version control and don't share it.
