# BiscuitMC Pterodactyl MCP

Manage your game server from an AI client that supports MCP (Model Context Protocol). You can check status, diagnose errors, edit configs, and manage backups without leaving chat. The connector uses your existing panel permissions; it does not give you VPS access or access to other customers’ servers.

## Connect your AI client

1. Open your client’s MCP settings. In ZCode, go to **Settings → MCP**.
2. Add a **remote MCP server** named `BiscuitMC`. Choose **Streamable HTTP** (called **HTTP** in some clients) and paste this URL:

   ```text
   https://panel.biscuitmc.ir/mcp
   ```

3. When prompted, sign in to the [BiscuitMC panel](https://panel.biscuitmc.ir/) in your browser and approve the requested access. Use your own account. Do not paste your password, API keys, or OAuth tokens into chat.
4. Ask **“List the BiscuitMC servers I can access. Don’t change anything.”** Then use the exact server name or short ID from that list in your requests.

Your client must support **remote MCP with OAuth**. Menu labels vary by client.

## What you can do

| Area | Features |
| --- | --- |
| **Status and activity** | Check whether a server is online, see uptime and CPU, RAM, and disk usage, and review recent panel activity. |
| **Console and power** | Read up to 100 recent console lines, wait for a startup message, and send console commands. Start, stop, or restart your server. Force-stop only if a normal stop fails; unsaved progress can be lost. |
| **Files** | Browse and search files, read logs, make targeted config edits, transfer files, and copy, rename, or delete them. Inspect a JAR or ZIP without extracting it, or pack and unpack archives. |
| **Backups** | List, create, download, lock, and restore backups where permitted. Check for a free slot before creating one. A restore stops the server and leaves it stopped. |
| **Schedules** | Set up timed commands, restarts, and backups. A new schedule needs at least one task. Check the panel’s timezone before enabling it. |
| **Ports and databases** | Manage network ports and MySQL/MariaDB databases where your plan allows. The panel chooses the number when it assigns a new port. |
| **Server settings** | View startup settings and change permitted variables, the server name or description, and supported Docker images. Resource limits and the full startup command are admin-only. |

Which actions you can use depends on the access granted to your account and your server’s plan. A connector cannot bypass those limits.

## Prompts to try

Replace `My Server` with your server’s name:

```text
Show the status, uptime, CPU, and RAM usage for My Server. Read-only.

Check the last 30 console lines on My Server. If that isn’t enough,
search /logs/latest.log for startup errors. Don’t change anything.

List the plugins on My Server. Read the config for ExamplePlugin
and show me the exact change you recommend. Do not write it yet.

List the backups for My Server and tell me whether there’s a free slot.

Plan a restart for My Server. Show the steps and wait for approval
before sending commands or restarting.
```

For Minecraft console commands, omit the leading slash. For example, `list` checks which players are online on a running server.

## Before making changes

- Confirm the server name and file path. Ask to see the proposed change before editing, replacing, or deleting anything.
- Download or create a backup before a major change, restore, or reinstall. Keep backup plugin JARs outside the `plugins` folder so the server doesn’t load two copies.
- Schedule restarts around active players. A config change may need the plugin’s own reload command or a planned restart to take effect.
- Treat file transfer and backup links as private. Anyone with a valid link may be able to use it. Don’t share logs or configs without removing passwords, keys, and personal data.

## Troubleshooting

- **Can’t connect:** Check the full URL, including `/mcp`, and use a client that supports Streamable HTTP and OAuth.
- **Unauthorized or no servers listed:** Reconnect and sign in with the panel account that can see the server.
- **Permission denied:** Ask the server owner to verify your panel permissions. Do not use someone else’s credentials.
- **Backup or port limit reached:** Check your current usage in the panel. Don’t delete an existing backup or remove a port in use just to retry.
