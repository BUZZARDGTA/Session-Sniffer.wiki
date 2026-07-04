# Script Settings Configuration

Before proceeding, ensure you are using Windows 10 (x64) or above.

Additionally, for packet sniffing functionality, you'll require to install [Npcap](https://nmap.org/npcap/) driver.  

## Editing Settings

You can configure all preferences directly within the application by opening the **Settings** dialog (**Settings -> Preferences** or the settings toolbar button). Settings changed within the app take effect immediately (options that require a capture restart will automatically restart the capture engine).

The settings file is stored at:  
`%AppData%\Session-Sniffer\Settings.ini`

For detailed explanations of each setting, **click to expand below:**

<details>
<summary>📖 Settings Details (Click to Expand/Collapse)</summary>

### Launcher Settings

* **Auto Connect** (INI: `GUI_INTERFACE_SELECTION_AUTO_CONNECT`)  
  *Path: **Settings ➔ Preferences ➔ Launcher ➔ Interface Selection***  
  Automatically connect to the last used interface on startup.  
  Default: `False`

* **Hide Inactive** (INI: `GUI_INTERFACE_SELECTION_HIDE_INACTIVE`)  
  *Path: **Settings ➔ Preferences ➔ Launcher ➔ Interface Selection***  
  Hide network interfaces with no active traffic.  
  Default: `True`

* **Hide Neighbours** (INI: `GUI_INTERFACE_SELECTION_HIDE_NEIGHBOURS`)  
  *Path: **Settings ➔ Preferences ➔ Launcher ➔ Interface Selection***  
  Hide neighbour entries (devices discovered via ARP on the local network).  
  Default: `False`

* **Show Discord Intro Popup** (INI: `SHOW_DISCORD_POPUP`)  
  *Path: **Settings ➔ Preferences ➔ Launcher ➔ Popups***  
  Show the Discord intro popup on application startup.  
  Default: `True`

* **Update Channel** (INI: `UPDATER_CHANNEL`)  
  *Path: **Settings ➔ Preferences ➔ Launcher ➔ Updater***  
  Release channel to check for updates.  
  Allowed values: `Stable, Pre-release`.  
  Default: `Stable`


### Capture Settings

* **Interface Name** (INI: `CAPTURE_INTERFACE_NAME`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ Interface***  
  Network interface name for packet capture.  
  Default: `None`

* **IP Address** (INI: `CAPTURE_IP_ADDRESS`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ Interface***  
  Local IP address to bind for capture.  
  Default: `None`

* **MAC Address** (INI: `CAPTURE_MAC_ADDRESS`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ Interface***  
  Local MAC address override for capture.  
  Default: `None`

* **ARP Spoofing** (INI: `CAPTURE_ARP_SPOOFING`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ Interface***  
  Enable ARP spoofing for packet interception.  
  Default: `False`

* **Feature Set** (INI: `CAPTURE_FEATURE_SET`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ General***  
  Unlock specific tools and exclusive features tailored for the selected software/game.
  - **GTA5**: Unlocks exclusive features for Grand Theft Auto V, including:
    - **Session Host Detection**: Automatically detects and highlights the player who is currently hosting the session. *(Enable path: **Settings ➔ Preferences ➔ Session ➔ Session Host Detection**)*
    - **Player Username Resolver**: Connects to the Looky System API to automatically look up and display in-game Rockstar usernames for player IPs in the table. *(Enable path: **Settings ➔ Preferences ➔ Looky System ➔ Enable Looky System & Auto-resolve Usernames**)*  
  Allowed values: `None, GTA5`.  
  Default: `None`

* **Overflow Timer** (INI: `CAPTURE_OVERFLOW_TIMER`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ General***  
  When the capture falls behind real time (e.g. during a sudden spike of incoming packets),
scapy buffers the backlog and delivers packets with increasing latency —
meaning you are processing old traffic instead of live sessions.

This threshold defines the maximum allowed packet latency (in seconds).
If a packet arrives more than this many seconds late, the capture is automatically
restarted to resync with real time and the stale backlog is discarded.

Recommended: 3-5 seconds — low enough to recover quickly without triggering on brief spikes.

Disabled (0): The capture never auto-restarts.
Under heavy traffic the sniffer will keep falling further behind real time,
showing outdated player data and missing live connections until traffic subsides or you restart manually.  
  Default: `3`

* **Third-Party Providers** (INI: `CAPTURE_BLOCK_THIRD_PARTY_SERVERS`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  Select which third-party server IP ranges to exclude from capture.  
  Default: `('AKAMAI_CONNECTED_CLOUD', 'AMAZON', 'BATTLEYE', 'CLOUDFLARE', 'COMNET_INTERNATIONAL_BV', 'COMVIVE_SERVIDORES', 'DEMONWARE', 'DIMENSION_DATA', 'DISCORD', 'EA', 'FRIEND_IT', 'G_CORE_LABS', 'GOOGLE_LLC', 'I3D_NET', 'LATITUDE_SH', 'LEVEL_3_PARENT', 'LIMESTONE_NETWORKS', 'MICROSOFT', 'OVH', 'PLAYSTATION_SONY', 'RUSTDESK', 'SERVERS_COM', 'TAKETWO_INTERACTIVE', 'TELLAS_GREECE', 'TENCENT', 'THE_CONSTANT_COMPANY', 'SEFLOW', 'UK_MINISTRY_OF_DEFENCE', 'US_DEPARTMENT_OF_DEFENSE', 'VALVE', 'ZENLAYER')`

* **Custom Blocklist (IPs / Ranges)** (INI: `CAPTURE_BLOCKED_IPS`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  IP addresses and ranges blocked from appearing in the session. Add entries here or via the right-click context menu on any player.  
  Default: `()`

* **Custom Capture Filter** (INI: `CAPTURE_PREPEND_CUSTOM_CAPTURE_FILTER`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  Additional BPF filter prepended to the capture filter.  
  Default: `None`

* **Block RTCP** (INI: `CAPTURE_FILTER_BLOCK_RTCP`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  Exclude RTCP (Real-Time Control Protocol) packets from capture.

RTCP packets can reveal IPs of third-party services such as Discord voice servers.
Enable this to hide those IPs; disable to see them in the session table.  
  Default: `False`

* **Block SSDP** (INI: `CAPTURE_FILTER_BLOCK_SSDP`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  Exclude SSDP (Simple Service Discovery Protocol) packets from capture (port 1900). These are local network device discovery broadcasts unrelated to gaming sessions.  
  Default: `True`

* **Block RakNet** (INI: `CAPTURE_FILTER_BLOCK_RAKNET`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  Exclude RakNet protocol packets from capture (port 19132). Used by Minecraft Bedrock Edition LAN discovery and similar services.  
  Default: `True`

* **Block DTLS** (INI: `CAPTURE_FILTER_BLOCK_DTLS`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  Exclude DTLS (Datagram Transport Layer Security) packets from capture. Identified by payload inspection.  
  Default: `True`

* **Block UAUDP** (INI: `CAPTURE_FILTER_BLOCK_UAUDP`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  Exclude UAUDP (Avaya/UA audio over UDP) packets from capture (port 4569).  
  Default: `True`

* **Block ClassicSTUN** (INI: `CAPTURE_FILTER_BLOCK_CLASSICSTUN`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  Exclude ClassicSTUN (Session Traversal Utilities for NAT) packets from capture (port 3478).  
  Default: `True`

* **Block LLMNR** (INI: `CAPTURE_FILTER_BLOCK_LLMNR`)  
  *Path: **Settings ➔ Preferences ➔ Capture ➔ IP Filters***  
  Exclude LLMNR (Link-Local Multicast Name Resolution) packets from capture (port 5355). These are Windows local network name resolution broadcasts unrelated to gaming sessions.  
  Default: `True`


### Session Settings

* **Sessions Logging** (INI: `GUI_SESSIONS_LOGGING`)  
  *Path: **Settings ➔ Preferences ➔ Session ➔ General***  
  Log session data to the Sessions Logging folder.  
  Default: `True`

* **Reset Ports on Rejoins** (INI: `GUI_RESET_PORTS_ON_REJOINS`)  
  *Path: **Settings ➔ Preferences ➔ Session ➔ General***  
  Clear recorded ports when a player rejoins.  
  Default: `True`

* **Session Host Detection** (INI: `GUI_SESSION_HOST_DETECTION`)  
  *Path: **Settings ➔ Preferences ➔ Session ➔ General***  
  Detect and highlight the session host in the connected-players table (GTA5 feature set only).  
  Default: `True`

* **Rate Graph Always on Top** (INI: `GUI_RATE_GRAPH_ALWAYS_ON_TOP`)  
  *Path: **Settings ➔ Preferences ➔ Session ➔ Rate Graph***  
  Keep rate graph windows above all other windows by default.  
  Default: `True`

* **Rate Graph Max History** (INI: `GUI_RATE_GRAPH_MAX_HISTORY`)  
  *Path: **Settings ➔ Preferences ➔ Session ➔ Rate Graph***  
  Maximum number of seconds of rate history stored for the Rate Graph. Determines how far back in time you can scroll.  
  Default: `3600`

* **Connected Rows Per Page** (INI: `GUI_CONNECTED_TABLE_ROWS_PER_PAGE`)  
  *Path: **Settings ➔ Preferences ➔ Session ➔ Pagination***  
  Maximum rows per page in the connected-players table. 0 = show all.  
  Default: `0`

* **Disconnected Rows Per Page** (INI: `GUI_DISCONNECTED_TABLE_ROWS_PER_PAGE`)  
  *Path: **Settings ➔ Preferences ➔ Session ➔ Pagination***  
  Maximum rows per page in the disconnected-players table. 0 = show all.  
  Default: `0`

* **Disconnected Timer** (INI: `GUI_DISCONNECTED_PLAYERS_TIMER`)  
  *Path: **Settings ➔ Preferences ➔ Session ➔ Disconnected Players***  
  Seconds of inactivity before a player is marked disconnected.  
  Default: `10`


### Columns Settings

* **Connected Shown Columns** (INI: `GUI_COLUMNS_CONNECTED_SHOWN`)  
  *Path: **Settings ➔ Preferences ➔ Columns ➔ Toggle Columns***  
  Columns shown in the connected-players table.  
  Default: `('Packets', 'PPS', 'Min Packet Length', 'Avg Packet Length', 'Max Packet Length', 'Bandwidth', 'BPS', 'Hostname', 'Last Port', 'Country', 'Region', 'ASN / ISP', 'Mobile', 'VPN', 'Hosting', 'Pinging')`

* **Disconnected Shown Columns** (INI: `GUI_COLUMNS_DISCONNECTED_SHOWN`)  
  *Path: **Settings ➔ Preferences ➔ Columns ➔ Toggle Columns***  
  Columns shown in the disconnected-players table.  
  Default: `('T. Session Time', 'Session Time', 'Packets', 'Min Packet Length', 'Avg Packet Length', 'Max Packet Length', 'Bandwidth', 'Hostname', 'Last Port', 'Country', 'Region', 'ASN / ISP', 'Mobile', 'VPN', 'Hosting', 'Pinging')`

* **Show Date** (INI: `GUI_COLUMNS_DATETIME_SHOW_DATE`)  
  *Path: **Settings ➔ Preferences ➔ Columns ➔ Datetime***  
  Display the date portion in datetime columns.  
  Default: `False`

* **Show Time** (INI: `GUI_COLUMNS_DATETIME_SHOW_TIME`)  
  *Path: **Settings ➔ Preferences ➔ Columns ➔ Datetime***  
  Display the time portion in datetime columns.  
  Default: `False`

* **Show Elapsed Time** (INI: `GUI_COLUMNS_DATETIME_SHOW_ELAPSED_TIME`)  
  *Path: **Settings ➔ Preferences ➔ Columns ➔ Datetime***  
  Display elapsed time in datetime columns.  
  Default: `True`

* **Timezone Column Display** (INI: `GUI_COLUMNS_TIMEZONE_DISPLAY`)  
  *Path: **Settings ➔ Preferences ➔ Columns ➔ Datetime***  
  Controls what is shown in the Time Zone column. 'Timezone' shows only the timezone name, 'Timezone + Local Time' appends the player's current local time, 'Local Time' shows only the local time.  
  Allowed values: `Timezone, Timezone + Local Time, Local Time`.  
  Default: `Timezone`

* **Country Append Alpha-2** (INI: `GUI_COLUMNS_GEO_COUNTRY_APPEND_ALPHA2`)  
  *Path: **Settings ➔ Preferences ➔ Columns ➔ Geo***  
  Append ISO 3166-1 alpha-2 code to country names.  
  Default: `True`

* **Continent Append Alpha-2** (INI: `GUI_COLUMNS_GEO_CONTINENT_APPEND_ALPHA2`)  
  *Path: **Settings ➔ Preferences ➔ Columns ➔ Geo***  
  Append two-letter code to continent names.  
  Default: `True`


### Discord Settings

* **Enabled** (INI: `DISCORD_PRESENCE`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Rich Presence (RPC)***  
  Enable Discord Rich Presence (RPC) status updates.  
  Default: `True`

* **Presence Title** (INI: `DISCORD_PRESENCE_TITLE`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Rich Presence (RPC)***  
  Custom title text displayed in your Discord Rich Presence status (leave empty to disable, or use 2+ characters).  
  Default: `Sniffing session traffic`

* **Enabled** (INI: `DISCORD_WEBHOOK_ENABLED`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Mirror the live Connected/Disconnected players tables to a Discord channel via webhook.  
  Default: `False`

* **Webhook URL** (INI: `DISCORD_WEBHOOK_URL`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Discord channel webhook URL (e.g. https://discord.com/api/webhooks/<id>/<token>).  
  Default: `None`

* **Refresh Interval (s)** (INI: `DISCORD_WEBHOOK_REFRESH_INTERVAL`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Seconds between webhook updates. Lower values risk Discord rate limits (minimum 5).  
  Default: `15`

* **Include Connected Table** (INI: `DISCORD_WEBHOOK_INCLUDE_CONNECTED`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Post the connected-players table.  
  Default: `True`

* **Include Disconnected Table** (INI: `DISCORD_WEBHOOK_INCLUDE_DISCONNECTED`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Post the disconnected-players table.  
  Default: `True`

* **Max Rows Per Table** (INI: `DISCORD_WEBHOOK_MAX_ROWS_PER_TABLE`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Maximum rows shown per table (extra rows are summarized as "… and N more").  
  Default: `25`

* **Max Connected Players** (INI: `DISCORD_WEBHOOK_MAX_CONNECTED_PLAYERS`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Maximum number of connected players sent to the webhook. Set to 0 to include all players.  
  Default: `0`

* **Max Disconnected Players** (INI: `DISCORD_WEBHOOK_MAX_DISCONNECTED_PLAYERS`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Maximum number of disconnected players sent to the webhook. Set to 0 to include all players.  
  Default: `0`

* **Output Format** (INI: `DISCORD_WEBHOOK_FORMAT`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Desktop: wide bordered table inside a code block (best on PC).
Mobile: per-player markdown blocks rendered inside a Discord embed (readable on phone Discord).  
  Allowed values: `Desktop, Mobile`.  
  Default: `Desktop`

* **Connected Columns** (INI: `DISCORD_WEBHOOK_COLUMNS_CONNECTED`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Columns shown in the connected-players webhook table.  
  Default: `('Usernames', 'IP Address', 'Country', 'Last Port', 'Packets', 'Session Time', 'Last Rejoin')`

* **Disconnected Columns** (INI: `DISCORD_WEBHOOK_COLUMNS_DISCONNECTED`)  
  *Path: **Settings ➔ Preferences ➔ Discord ➔ Webhook***  
  Columns shown in the disconnected-players webhook table.  
  Default: `('Usernames', 'IP Address', 'Country', 'Last Port', 'Packets', 'Session Time', 'Last Seen')`


### Web Server Settings

* **Enable Web Server** (INI: `WEBSERVER_ENABLED`)  
  *Path: **Settings ➔ Preferences ➔ Web Server ➔ Connection***  
  Enable local web server for browser access to live session data.  
  Default: `False`

* **Host** (INI: `WEBSERVER_HOST`)  
  *Path: **Settings ➔ Preferences ➔ Web Server ➔ Connection***  
  IP address to bind the web server to (0.0.0.0 = all interfaces).  
  Default: `0.0.0.0`

* **Port** (INI: `WEBSERVER_PORT`)  
  *Path: **Settings ➔ Preferences ➔ Web Server ➔ Connection***  
  Port number for the web server (1-65535).  
  Default: `80`

* **Username** (INI: `WEBSERVER_USERNAME`)  
  *Path: **Settings ➔ Preferences ➔ Web Server ➔ Authentication***  
  Optional HTTP Basic Auth username. Leave empty to disable authentication.  
  Default: `None`

* **Password** (INI: `WEBSERVER_PASSWORD`)  
  *Path: **Settings ➔ Preferences ➔ Web Server ➔ Authentication***  
  Optional HTTP Basic Auth password. Authentication is enabled only when both username and password are set.  
  Default: `None`


### Looky System Settings

* **Enable Looky System** (INI: `LOOKY_ENABLED`)  
  *Path: **Settings ➔ Preferences ➔ Looky System ➔ General***  
  Master toggle for all Looky System features. Disabling this prevents any Looky System API calls.  
  Default: `True`

* **Auto-resolve Usernames** (INI: `LOOKY_AUTO_RESOLVE`)  
  *Path: **Settings ➔ Preferences ➔ Looky System ➔ General***  
  Continuously resolve player usernames via Looky System in the background and display them in the Usernames column.  
  Default: `True`

* **Game Version** (INI: `LOOKY_GAME_VERSION`)  
  *Path: **Settings ➔ Preferences ➔ Looky System ➔ General***  
  Version filter applied to all Looky System API queries. Affects both background auto-resolve and manual Looky System Lookup.  
  Allowed values: `Both, Legacy, Enhanced`.  
  Default: `Both`

* **API Key** (INI: `LOOKY_API_KEY`)  
  *Path: **Settings ➔ Preferences ➔ Looky System ➔ Authentication***  
  Your Looky System Bearer token. Required for all Looky System features — auto-resolve, manual lookups, and crawler requests.  
  Default: `None`
</details>

## Scan through a VPN

When using a VPN, make sure that you scan from your actual VPN interface.  
Additionally, ensure that in the preferences dialog (**Settings -> Preferences -> Launcher**), the **Auto Connect** option is unchecked (set `GUI_INTERFACE_SELECTION_AUTO_CONNECT` to `False`).

## Scan for a console or mobile device

In order to scan for a console (PS3/PS4/PS5, Xbox 360/Xbox One/Xbox Series X|S, Nintendo Switch) or a mobile device (Android, iOS), you'll need to follow these steps:

1. Open the **Preferences** dialog (**Settings -> Preferences**).
2. Select the **Launcher** tab and ensure **Auto Connect** is unchecked (set `GUI_INTERFACE_SELECTION_AUTO_CONNECT` to `False`), forcing the interface selection screen to appear at startup.
3. Select the **Capture** tab and check **ARP Spoofing** (set `CAPTURE_ARP_SPOOFING` to `True`). (This allows you to view all currently connected external devices within your local network in the interface selection screen)
4. Ensure that your console is currently running and **connected to internet through your PC's internet connection (Wired / Hotspot)**.
5. Start the script and wait for it to enter the "Capture network interface selection" screen.
6. Then, you'll need to identify the console's IP and MAC Address and select it accordingly.

## Resolving Country, City and ASN / ISP IP Lookup columns

The script relies on the free [MaxMind’s GeoLite2 databases](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) to resolve this information.  
Upon startup, it automatically attempts to check for updates and downloads the latest version from the [PrxyHunter/GeoLite2](https://github.com/PrxyHunter/GeoLite2) repository.

In the event that this repository is deleted, you will need to manually download the following MaxMind GeoLite2 databases: `GeoLite2-ASN.mmdb`, `GeoLite2-City.mmdb` and `GeoLite2-Country.mmdb`.  
You can obtain copies of these databases by signing up for GeoLite2 on the [MaxMind](https://www.maxmind.com/) official website and downloading them from there.  
Then you will need to place the database files into the existing `GeoLite2 Databases` folder within the script's directory.

Please note that I am not allowed to publicly distribute their databases in my project due to their strict [license](https://www.maxmind.com/en/site-license-overview).  
You must obtain it directly from [MaxMind](https://www.maxmind.com/) website.

## Resolving other IP Lookup columns

The script relies on the free [IP-API website](https://ip-api.com/) to resolve this information.  
No action is required, as the script handles this process seamlessly.  
It allows up to 1500 IP resolutions per minute.

# Looky System Configuration

Looky System is a paid third-party IP-to-player lookup service that enables automatic GTA Online (PC) username resolution in Session Sniffer.

---

## 🔑 Obtaining an API Key

To use the Looky System integration, you need a valid Bearer Token (API Key):
* Visit the official Looky System website at [https://looky-gta.cc/](https://looky-gta.cc/).
* Or purchase access/get details via their official [Discord Server](https://discord.gg/XqggW7QpFg).

---

## ⚙️ Configuration Steps

To configure and enable Looky System:

### 1. Enable the GTA5 Feature Set
Looky System is tailored for GTA Online and is only active when the GTA5 Feature Set is enabled.
* Go to **Settings ➔ Capture**.
* Under the **General** group, change **Feature Set** to `GTA5`.
* *(Note: Changing this setting requires a capture restart if you are currently sniffing).*

### 2. Enter your API Key
* Go to the **Looky System** tab in the Settings dialog.
* Check **Enable Looky System** (this is the master toggle).
* Paste your token into the **API Key** text box.
* Once pasted, the application will automatically run a background check to verify your token and display your subscription details, Rockstar ID, and API Access status in the **Account Information** panel.

### 3. Adjust Additional Options
* **Auto-resolve Usernames**: Keep this checked to automatically look up player names in the background when their IP is detected and display them in the sniffer's **Usernames** column.
* **Game Version**: Customize if you want to query both, legacy, or enhanced game client databases.

### 4. Save and Apply
* Click **Save** to save the configuration to your `Settings.ini` file.

# UserIP INI databases Configuration

## What's an UserIP database ?

A UserIP database tracks users by linking their in-game usernames to their IP addresses.

In earlier versions, the script used a single database, `Blacklist.ini, for blacklisting users.  
Since [v1.1.8](https://github.com/BUZZARDGTA/Session-Sniffer/releases/tag/v1.1.8), you can create multiple lists with custom behaviors to better suit your needs.

By default, these lists are generated the first time the script runs:

* Blacklist.ini: Highlights users in red and suspends the GTA5 process as a protection.
* Enemylist.ini: Highlights users in yellow and notifies you when they join the session.
* Friendlist.ini: Highlights users in green while keeping voice notifications about them.
* Randomlist.ini: Highlights users in white while suppressing notifications about them.
* Searchlist.ini: Highlights users in white and tracks whose IPs you are searching for.

Throughout these INI files, any text following a `;` or `#` symbol is treated as a comment.  
This allows you to add notes or explanations without affecting the script's functionality.

In the folder named `UserIP Databases` add any *.ini files for the script to read.  
To create these files, follow these guidelines:

## UserIP Settings

These are settings specific for each UserIP database files configuration.

For detailed explanations of each UserIP database settings, **click to expand below:**

<details>
<summary>📖 UserIP Database Settings Details (Click to Expand/Collapse)</summary>

* `<ENABLED>`  
Determine if you want or not to enable this UserIP database.

* `<COLOR>`  
Determine which color will be applied on the script's output for these users.
Valid values are either one of the following colors:  
[https://doc.qt.io/qtforpython-5/PySide2/QtGui/QColorConstants.html#svg-colors](https://doc.qt.io/qtforpython-5/PySide2/QtGui/QColorConstants.html#svg-colors)

* `<NOTIFICATIONS>`  
Determine if you want or not to display a notification when a user is detected.

* `<VOICE_NOTIFICATIONS>`  
This setting determines the voice that will play when a user is detected or when they disconnect.  
Valid values are either `Male` or `Female`.  
Set it to `False` to disable this setting.

* `<LOG>`  
Determine if you want or not to log the user in the UserIP logging file.

* `<PROTECTION>`  
Determine if you want or not a protection when a user is found.  
Valid values include any of the following protections:  
`Suspend_Process`, `Exit_Process`, `Restart_Process`, `Shutdown_PC`, `Restart_PC`  
Set it to `False` value to disable this setting.

* `<PROTECTION_PROCESS_PATH>`  
The file path of the process that will be used for the `<PROTECTION>` setting.  
Please note that UWP apps are not supported.

* `<PROTECTION_RESTART_PROCESS_PATH>`  
The file path of the process that will be started when  
the `<PROTECTION>` setting is set to the `Restart_Process` value.  
Please note that UWP apps are not supported.

* `<PROTECTION_SUSPEND_PROCESS_MODE>`  
Specifies the duration (in seconds) for which the `<PROTECTION_PROCESS_PATH>` process will be suspended when `<PROTECTION>` is set to `Suspend_Process`.  
    * Floating-point number: Specify a duration in seconds (e.g., 2.5 for 2.5 seconds).  
    * `Auto`: Keep the process suspended as long as the IP is detected in the session.  
    * `Manual`: Suspend the process indefinitely until the user manually resumes it.

</details>

## UserIP Entries

You need to list the entries under the `[UserIP]` section of the INI file in this format:  
`<USERNAME>=<IP>`

## Example UserIP file

```
[Settings]
ENABLED=True
COLOR=RED
LOG=True
NOTIFICATIONS=True
VOICE_NOTIFICATIONS=Male
PROTECTION=Suspend_Process
PROTECTION_PROCESS_PATH=C:\Program Files\Epic Games\GTAVEnhanced\GTA5_Enhanced.exe
PROTECTION_RESTART_PROCESS_PATH=C:\Program Files\Epic Games\GTAVEnhanced\GTA5_Enhanced.exe
PROTECTION_SUSPEND_PROCESS_MODE=8

[UserIP]
username1=0.0.0.0
username2=127.0.0.1
username3=255.255.255.255
```
