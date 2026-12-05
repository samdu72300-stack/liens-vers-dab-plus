# Liens vers DAB+ — FM-DX Webserver plugin

Adds a DAB+ shortcut to the FM-DX Webserver top bar. The server administrator enters their own Magic DAB+ URL in the FM-DX plugin settings; that URL is shared with all visitors. Clicking the button stops browser FM audio if it is playing, then opens the configured DAB+ page in a separate window or tab.

The plugin does not control or stop the physical FM receiver. It adds no Node.js dependencies. Prepared for the user's FM-DX Webserver 1.4.2 installation.

## Installation on Ubuntu

1. Download the ZIP on your computer and transfer it to the Ubuntu server with WinSCP (SFTP) or `scp`. For example, put it in the account's home directory.
2. Connect to Ubuntu over SSH and set `FM` to the actual FM-DX installation folder. Then extract and copy the plugin files:

   ```bash
   FM="$HOME/fm-dx-webserver"
   ZIP="$HOME/Liens-vers-DAB-plus-v1.3.1.zip"
   mkdir -p "$HOME/dabplus-plugin-v1.3"
   unzip -o "$ZIP" -d "$HOME/dabplus-plugin-v1.3"
   mkdir -p "$FM/plugins"
   cp "$HOME/dabplus-plugin-v1.3/JuigneDabServerLink.js" "$FM/plugins/"
   cp -a "$HOME/dabplus-plugin-v1.3/JuigneDabServerLink" "$FM/plugins/"
   ```

   Change the `FM` path if FM-DX is installed elsewhere. If updating an existing copy, back up `plugins/JuigneDabServerLink.js` and `plugins/JuigneDabServerLink/` first.

3. Restart the service so FM-DX detects the plugin:

   ```bash
   sudo systemctl restart fm-dx-webserver
   ```

4. In the administrator page, open **Plugins** and enable **Liens vers DAB+**. Restart the service once more so its server-side part loads:

   ```bash
   sudo systemctl restart fm-dx-webserver
   ```

5. Open **Plugins** again. Under **Plugin settings**, paste the full Magic DAB+ address into **Adresse du serveur Magic DAB+** and save the FM-DX settings.
6. Return to the FM-DX page and refresh it. The DAB+ button appears in the top bar.

Use a full `https://` or `http://` address. Leave the field empty to hide the button. The setting is stored in the FM-DX server configuration, so all visitors use the same URL.

## Files

- `JuigneDabServerLink.js` — FM-DX plugin metadata.
- `JuigneDabServerLink/link.js` — top-bar button and administrator settings field.
- `JuigneDabServerLink/link_server.js` — serves only the saved public URL through a read-only HTTP route. Changes are saved through the existing FM-DX admin interface.

## Logo

The DAB+ logo is embedded in the script as an SVG data URL. The source image is the [DAB+ logo on Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DABplus_logo_2018.svg). Check the file page for attribution and licensing terms before redistributing this plugin.
