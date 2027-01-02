# Tesela

[Español](README.md) | **English**

Manage Minecraft Java mods, resource packs and shaders by server. Each community has its own game folder, catalog and history. You can run one group and play in another.

**[Download Tesela for Windows](https://github.com/saidabel26/TGS26-App/releases/latest/download/Tesela-Setup.exe)** · 64-bit Windows 10 and 11 · [What’s new in 1.0.3](https://github.com/saidabel26/TGS26-App/releases/tag/v1.0.3)

New installations open **My servers**. Upgrading from TGS26 keeps your profile, settings and history.

![Tesela on first launch with options to create a server or join with an invitation](img/start.png)

## Join a community

1. Ask the administrator for the JSON invitation and the required Minecraft, Fabric and Java versions. Set up a separate instance in your launcher, start the game once and close it.
2. In **My servers → Join with invitation**, open the JSON and choose the instance folder. Confirm the key fingerprint with the administrator through another channel before saving the profile.
3. In **Home → Verify files**, review the downloads and replacements. Confirm the changes and start the same instance in your launcher.

Use **Preferences** to choose optional content, order resource packs and review Iris recommendations. **Recovery** lets you undo changes. Press **F1** for the offline guide in English or Spanish.

## Manage your server

In **My servers → Create server**, enter a name, specify the versions and choose an instance. The profile organizes your group's content. You manage hosting, server access and your launcher separately.

![Sample draft in Tesela Manager showing client and server projects](img/manager-en.png)

In **Manager**, add Modrinth projects and choose **CLIENT** for players, **HOST** for the server or **Both**. Review dependencies before selecting **Sign revision**. Export the HOST files separately.

In **Manage server**, save the invitation and an encrypted key backup. **Share only the JSON.** Store the PEM file and its password separately.

| Delivery method | What to do for each revision |
| --- | --- |
| JSON file | Send the updated invitation to your group. Each player selects **Import catalog**. |
| HTTPS link | Publish the signed JSON at the same address. Players can check for updates when they open the profile and confirm changes before installation. |

GitHub is optional. The guide explains how to host the JSON in a public repository. You can also prepare a ZIP for your own site. Tesela saves files locally and you decide when to publish them.

## Upgrading from TGS26

In **Settings → Check for app updates**, download the installer. Close TGS26 and install the update in the same folder without uninstalling first. Your TGS26 profile and catalog channel will carry over. With Minecraft closed, verify files from Home to update Tesela Link on compatible clients.

The TGS26 updater downloads the same installer under its previous name. You only need to run one installer.
