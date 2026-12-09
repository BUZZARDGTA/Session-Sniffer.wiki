# Script Settings Configuration



## Editing Settings

You can configure all preferences directly within the application by opening the **Settings** dialog (**Settings ➔ Open Settings**, or `Ctrl+,` by default). Click **Save** to persist and apply your changes (options that require a capture restart or web server rebind are applied automatically when saved, while clicking **Cancel** discards unsaved edits).

The settings file is stored at:  
- **Windows**: `%AppData%\Session Sniffer\settings.json`  
- **Linux**: `~/.config/Session Sniffer/settings.json`  
- **macOS**: `~/Library/Application Support/Session Sniffer/settings.json`

For detailed explanations of each setting, **click to expand below:**

<details>
<summary>📖 Settings Details (Click to Expand/Collapse)</summary>

### General Settings

* **Follow System Language** (JSON: `GUI_LANGUAGE_FOLLOW_SYSTEM`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Language***  
  Automatically match the application language to your operating system display language, falling back to `en` (English) if the system locale is not among the supported languages (including runtime OS locale changes while active). Uncheck this option to choose a language manually.  
  Default: `True`

* **Language** (JSON: `GUI_LANGUAGE`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Language***  
  Display language for the application interface and embedded web panel when **Follow System Language** is disabled (`en`: English, `ar`: Arabic, `bg`: Bulgarian, `ca`: Catalan, `cs`: Czech, `da`: Danish, `de`: German, `es`: Spanish, `fa`: Persian, `fi`: Finnish, `fr`: French, `gd`: Scottish Gaelic, `he`: Hebrew, `hr`: Croatian, `hu`: Hungarian, `it`: Italian, `ja`: Japanese, `ka`: Georgian, `kk`: Kazakh, `ko`: Korean, `lg`: Luganda, `lv`: Latvian, `nl`: Dutch, `nn`: Norwegian Nynorsk, `pl`: Polish, `pt-BR`: Portuguese - Brazil, `ru`: Russian, `sk`: Slovak, `sv`: Swedish, `tr`: Turkish, `uk`: Ukrainian, `zh-CN`: Simplified Chinese, `zh-TW`: Traditional Chinese). Applies live immediately across open windows and web dashboard clients when changed, including automatic right-to-left (`RTL`) layout mirroring for `ar`, `fa`, and `he` (click **Save** to persist it, or **Cancel** to revert to the previous language).  
  Allowed values: `en, ar, bg, ca, cs, da, de, es, fa, fi, fr, gd, he, hr, hu, it, ja, ka, kk, ko, lg, lv, nl, nn, pl, pt-BR, ru, sk, sv, tr, uk, zh-CN, zh-TW`.  
  Default: `en`

* **Always on Top** (JSON: `GUI_ALWAYS_ON_TOP`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Application Window***  
  Keep the main application window above all other windows.  
  Default: `False`

* **Remember Window & Tables Layout** (JSON: `GUI_REMEMBER_WINDOW_LAYOUT`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Application Window***  
  Save and restore window positions, sizes, maximized states, splitters, active tabs, **Always on Top** toggles, collapsible panels, and table layouts (column widths, visual column order, hidden columns, and sorting) across windows and application launches — including the main window (geometry, connected/disconnected vertical splitter, collapsed/expanded table sections, table merge/split state, and connected/disconnected column widths and order; main-table sorting and pagination remain controlled by **Settings**), **UserIP Databases Manager** (geometry, splitter, **Database Settings** drawer state, account grouping, and table columns/sorting), **Logs Manager** (geometry, active tab, **Sessions Logging** splitter, and CSV table widths, order, hidden columns, and sorting), **Interface Selection**, **Most Seen Players**, **Player Resolver**, **Port Scanner**, **Ping Diagnostics**, **Settings** (geometry and active tab), **Detections Manager** (geometry and active tab), **Theme Manager**, **Target Process**, **UserIP Conflict Resolver**, **Session Host Diagnostics**, Looky **UserIP Refresh Review** (geometry and review tree columns/sorting), statistics & **Player Joins** windows (cascading multi-instance joins windows), per-player **Rate Graph** windows (window size and **Always on Top** without stacking positions), and single-instance live graphs (**Capture Statistics** including **All time** latency, **Session Rate**, **PPS**, **BPS**, and **Packets Latency**). Saved layouts are stored locally in `gui_state.json`, automatically clamp and recenter on-screen if a previously used monitor is disconnected, and can be cleared at any time with the **Reset Saved Layout…** button next to this setting.  
  Default: `False`

* **Auto Connect** (JSON: `GUI_INTERFACE_SELECTION_AUTO_CONNECT`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Interface Selection***  
  Automatically connect to the last used interface on startup.  
  Default: `False`

* **Hide Inactive** (JSON: `GUI_INTERFACE_SELECTION_HIDE_INACTIVE`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Interface Selection***  
  Hide network interfaces with no active traffic.  
  Default: `True`

* **Hide Neighbours** (JSON: `GUI_INTERFACE_SELECTION_HIDE_NEIGHBOURS`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Interface Selection***  
  Hide neighbour entries (devices discovered via ARP on the local network).  
  Default: `False`

* **Show Discord Intro Popup** (JSON: `SHOW_DISCORD_POPUP`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Application Popups***  
  Show the Discord intro popup on application startup.  
  Default: `True`

* **Update Channel** (JSON: `UPDATER_CHANNEL`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Updater***  
  Release channel to check for updates.  
  Allowed values: `Stable, Pre-release`.  
  Default: `Stable`

* **Skipped Version** (JSON: `UPDATER_SKIPPED_VERSION`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ Updater***  
  Specific version to skip when checking for updates automatically on startup. Leave empty to not skip any version.  
  Default: `None`

* **Backup Frequency** (JSON: `USERIP_BACKUP_FREQUENCY`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ UserIP Databases***  
  Automatic backup frequency for UserIP databases. Backups are stored as ZIP archives in the `UserIP Databases Backups` directory.  
  Allowed values: `Disabled, Every 6 Hours, Daily, Weekly`.  
  Default: `Daily`

* **Backup Retention Limit** (JSON: `USERIP_BACKUP_RETENTION_LIMIT`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ UserIP Databases***  
  Maximum number of UserIP database backup archives to retain in Roaming AppData. Set to 0 to keep all backups (0-100).  
  Default: `10`

* **Synchronize Known Alt Accounts** (JSON: `USERIP_SYNC_KNOWN_ALTS`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ UserIP Databases***  
  When adding or resolving usernames for an IP, automatically include known alt accounts linked to those usernames across UserIP databases.  
  Default: `True`

* **Auto-Feed from Usernames** (JSON: `USERIP_AUTO_FEED_FROM_USERNAMES`)  
  *Path: **Settings ➔ Open Settings ➔ General ➔ UserIP Databases***  
  Automatically resolve and append player IPs to matching UserIP databases when detected from mod menu logs or Looky System on PC.  
  Default: `True`

### Themes Settings

* **Follow System Theme** (JSON: `GUI_THEME_FOLLOW_SYSTEM`)  
  *Path: **Settings ➔ Open Settings ➔ Themes ➔ Active Theme***  
  Automatically apply the built-in `Dark` or `Light` theme to match your operating system color scheme (including on first launch and whenever the system switches between dark and light mode at runtime). Also accessible directly inside **Theme Manager…**. Uncheck this option or click any theme preview card to select a theme manually.  
  Default: `True`

* **Theme** (JSON: `GUI_THEME`)  
  *Path: **Settings ➔ Open Settings ➔ Themes ➔ Active Theme***  
  Color theme for the application interface when **Follow System Theme** is disabled. Click any side-by-side preview card or choose from the built-in presets (`Dark`, `Light`, `Midnight`, `Dracula`, `Nord`, `Solarized Light`) to apply the theme live immediately across the application (click **Save** to persist it, or **Cancel** to revert to the previous theme), or create, duplicate, edit, import, and export custom themes via **Theme Manager…** (stored in `themes.json` in Roaming AppData).  
  Allowed values: `Dark, Light, Midnight, Dracula, Nord, Solarized Light` (plus any custom theme names defined in `themes.json`).  
  Default: `Dark`

* **Christmas Snowfall** (JSON: `GUI_CHRISTMAS_SNOWFALL`)  
  *Path: **Settings ➔ Open Settings ➔ Themes ➔ Seasonal Effects***  
  Display falling snow across the main window menu bar and dashboard header, tinted automatically to stay legible on both dark and light themes. `Auto (December)` activates snowfall automatically during December, `Always On` keeps snowfall active year-round, and `Disabled` turns it off completely. Changes preview live immediately (click **Save** to persist, or **Cancel** to revert to the previous setting).  
  Allowed values: `Auto (December), Always On, Disabled`.  
  Default: `Auto (December)`

### Shortcuts Settings

* **Enable Shortcuts** (JSON: `SHORTCUTS_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ General***  
  Master toggle for all global hotkeys and main window keyboard shortcuts. Uncheck to temporarily disable all shortcuts while keeping their assigned keybinds.  
  Default: `True`

* **Enable Focus Global Search** (JSON: `SHORTCUT_FOCUS_SEARCH_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Enable or disable the Focus Global Search shortcut while keeping its assigned keybind.  
  Default: `True`

* **Focus Global Search** (JSON: `SHORTCUT_FOCUS_SEARCH`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Keyboard shortcut to focus the global search bar when the main window is active. Leave empty to disable.  
  Default: `Ctrl+F`

* **Enable Merge / Split Tables** (JSON: `SHORTCUT_MERGE_TABLES_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Enable or disable the Merge / Split Tables shortcut while keeping its assigned keybind.  
  Default: `True`

* **Merge / Split Tables** (JSON: `SHORTCUT_MERGE_TABLES`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Keyboard shortcut to merge or split the connected and disconnected player tables when the main window is active. Leave empty to disable.  
  Default: `Ctrl+M`

* **Enable Open Settings** (JSON: `SHORTCUT_OPEN_SETTINGS_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Enable or disable the Open Settings shortcut while keeping its assigned keybind.  
  Default: `True`

* **Open Settings** (JSON: `SHORTCUT_OPEN_SETTINGS`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Keyboard shortcut to open the Settings dialog when the main window is active. Leave empty to disable.  
  Default: `Ctrl+,`

* **Enable Clear Connected Players** (JSON: `SHORTCUT_CLEAR_CONNECTED_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Enable or disable the Clear Connected Players shortcut while keeping its assigned keybind.  
  Default: `True`

* **Clear Connected Players** (JSON: `SHORTCUT_CLEAR_CONNECTED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Keyboard shortcut to clear all connected players when the main window is active. Leave empty to disable.  
  Default: `None`

* **Enable Clear Disconnected Players** (JSON: `SHORTCUT_CLEAR_DISCONNECTED_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Enable or disable the Clear Disconnected Players shortcut while keeping its assigned keybind.  
  Default: `True`

* **Clear Disconnected Players** (JSON: `SHORTCUT_CLEAR_DISCONNECTED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Main Window***  
  Keyboard shortcut to clear all disconnected players when the main window is active. Leave empty to disable.  
  Default: `None`

* **Enable Start / Stop Capture** (JSON: `TOGGLE_CAPTURE_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Capture & Notifications***  
  Enable or disable the Start / Stop Capture global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Start / Stop Capture** (JSON: `TOGGLE_CAPTURE_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Capture & Notifications***  
  Global keyboard shortcut to start or stop packet capture at any time (including while in-game). Leave empty to disable.  
  Default: `None`

* **Enable Toggle Visual Notifications** (JSON: `TOGGLE_VISUAL_NOTIFICATIONS_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Capture & Notifications***  
  Enable or disable the Toggle Visual Notifications global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Toggle Visual Notifications** (JSON: `TOGGLE_VISUAL_NOTIFICATIONS_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Capture & Notifications***  
  Global keyboard shortcut to mute or enable visual popup notifications at any time (including while in-game). Leave empty to disable.  
  Default: `None`

* **Enable Toggle Voice Notifications** (JSON: `TOGGLE_VOICE_NOTIFICATIONS_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Capture & Notifications***  
  Enable or disable the Toggle Voice Notifications global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Toggle Voice Notifications** (JSON: `TOGGLE_VOICE_NOTIFICATIONS_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Capture & Notifications***  
  Global keyboard shortcut to mute or enable voice notifications at any time (including while in-game). Leave empty to disable.  
  Default: `None`

* **Enable Toggle All Notifications** (JSON: `TOGGLE_ALL_NOTIFICATIONS_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Capture & Notifications***  
  Enable or disable the Toggle All Notifications global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Toggle All Notifications** (JSON: `TOGGLE_ALL_NOTIFICATIONS_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Capture & Notifications***  
  Global keyboard shortcut to mute or enable all visual and voice notifications at any time (including while in-game). Leave empty to disable.  
  Default: `None`

* **Enable Solo Public Session** (JSON: `SOLO_SESSION_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Game Process & Session***  
  Enable or disable the Solo Public Session global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Solo Public Session** (JSON: `SOLO_SESSION_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Game Process & Session***  
  Global keyboard shortcut to trigger a Solo Public Session at any time (including while in-game). Leave empty to disable.  
  Default: `None`

* **Enable Suspend / Resume Process** (JSON: `SUSPEND_PROCESS_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Game Process & Session***  
  Enable or disable the Suspend / Resume Process global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Suspend / Resume Process** (JSON: `SUSPEND_PROCESS_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Game Process & Session***  
  Global keyboard shortcut to manually suspend or resume the active game process (GTA5 / RDR2) at any time (including while in-game). Press once to suspend, press again to resume. Leave empty to disable.  
  Default: `None`

* **Enable Player Resolver** (JSON: `PLAYER_RESOLVER_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Game Process & Session***  
  Enable or disable the Player Resolver global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Player Resolver** (JSON: `PLAYER_RESOLVER_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Game Process & Session***  
  Global keyboard shortcut to open or focus the Player Resolver window (GTA V / RDR2). Leave empty to disable.  
  Default: `None`

* **Enable Re-detect Host** (JSON: `REDETECT_HOST_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Game Process & Session***  
  Enable or disable the Re-detect Host global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Re-detect Host** (JSON: `REDETECT_HOST_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Game Process & Session***  
  Global keyboard shortcut to clear and immediately re-evaluate session host detection (GTA V / RDR2). Leave empty to disable.  
  Default: `None`

* **Enable Request Crawler in My Session** (JSON: `LOOKY_CRAWLER_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Looky System***  
  Enable or disable the Request Crawler in My Session global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Request Crawler in My Session** (JSON: `LOOKY_CRAWLER_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Looky System***  
  Global keyboard shortcut to request the Looky System crawler bot in your current GTA5 session. Leave empty to disable.  
  Default: `None`

* **Enable Rescan All Players** (JSON: `LOOKY_RESCAN_HOTKEY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Looky System***  
  Enable or disable the Rescan All Players global hotkey while keeping its assigned keybind.  
  Default: `True`

* **Rescan All Players** (JSON: `LOOKY_RESCAN_HOTKEY`)  
  *Path: **Settings ➔ Open Settings ➔ Shortcuts ➔ Looky System***  
  Global keyboard shortcut to immediately refresh Looky System data for all eligible GTA5 players. Leave empty to disable.  
  Default: `None`

### Capture Settings

* **Feature Set** (JSON: `CAPTURE_FEATURE_SET`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ General***  
  - **GTA V**: Unlocks exclusive features for Grand Theft Auto V, including:
    - **Session Host Detection**: Automatically detects and tracks the player who is currently hosting the session. *(Enable path: **Settings ➔ Open Settings ➔ GTA V ➔ Session Host ➔ Session Host Detection**)*
    - **Player Username Resolver**: Connects to the Looky System API to automatically look up and display in-game Rockstar usernames for player IPs in the table. *(Enable path: **Settings ➔ Open Settings ➔ GTA V ➔ Looky System ➔ Enable Looky System**)*  
    - **Player Resolver Tool**: An automated toolkit (available via **GTA V ➔ Player Resolver**) containing a Player High Rate Monitor and a Player Identifier to help you pinpoint which IP belongs to a specific player.
    - **Solo Public Session**: Suspend the GTA V process (6 seconds by default) to force a private public lobby. *(Available via **GTA V ➔ GTA5 Process ➔ Solo Public Session**)*
  - **RDR2**: Unlocks features for Red Dead Redemption 2, including:
    - **Session Host Detection**: Automatically detects and tracks the player who is currently hosting the session. *(Enable path: **Settings ➔ Open Settings ➔ RDR2 ➔ Session Host ➔ Session Host Detection**)*
    - **Player Resolver Tool**: An automated toolkit (available via **RDR2 ➔ Player Resolver**) containing a Player High Rate Monitor and a Player Identifier to help you pinpoint which IP belongs to a specific player.
    - **Solo Public Session**: Suspend the RDR2 process (6 seconds by default) to force a private public lobby. *(Available via **RDR2 ➔ RDR2 Process ➔ Solo Public Session**)*
  Allowed values: `None, GTA V, RDR2`.  
  Default: `None`

* **Capture Scope** (JSON: `CAPTURE_FILTER_PROCESS_PID`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ General***  
  When running locally on this PC, restrict the packet sniffer to only capture network traffic belonging directly to the specified Process ID (PID) by matching its active local UDP socket ports. Use the **Specific Process** option to pick a running process, or the browse button to open the advanced process selector. All background noise and other applications on your computer will be completely ignored.  
  - When set to `Disabled` (0) and not tracking by process name, the sniffer captures all local UDP traffic without process filtering.  
  - When set to a specific PID (> 0), only traffic for that PID is captured (0-4194304).  
  *Note:* Only applies to local PC captures. When scanning an external device (such as a console via ARP spoofing or a secondary adapter), external process socket inspection is not possible, so this restriction is automatically bypassed.  
  Default: `0`

* **Track Target Process By Name** (JSON: `CAPTURE_FILTER_PROCESS_TRACK_BY_NAME`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ General***  
  When enabled, Session Sniffer tracks the selected target executable name instead of locking onto a static PID. If the game or application restarts (resulting in a new PID), or if you switch between game editions (such as GTA V Legacy `GTA5.exe` and GTA V Enhanced `GTA5_Enhanced.exe`), Session Sniffer automatically re-detects the new process, verifies its Authenticode signature, re-binds the active UDP socket ports, and continues capturing without requiring any manual intervention. When the tracked application closes, Session Sniffer pauses packet capture until the executable launches again rather than falling back to capturing all background traffic.  
  Default: `True`

* **Overflow Timer** (JSON: `CAPTURE_OVERFLOW_TIMER`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ General***  
  When the capture falls behind real time (e.g. during a sudden spike of incoming packets),
the capture engine buffers the backlog and delivers packets with increasing latency —
meaning you are processing old traffic instead of live sessions.

This threshold defines the maximum allowed packet latency (in seconds).
If a packet arrives more than this many seconds late, stale packets are automatically
dropped to catch up with real time without restarting the capture.

Recommended: 3-5 seconds — low enough to recover quickly without triggering on brief spikes.

Disabled (0): Stale packets are never auto-dropped.
Under heavy traffic the sniffer will keep falling further behind real time,
showing outdated player data and missing live connections until traffic subsides.  
  Default: `3`

* **PS3 Name Resolver** (JSON: `CAPTURE_PS3_NAME_RESOLVER`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ General***  
  Extract and resolve PlayStation usernames directly from PS3 game packet payloads and display them in the Usernames column.  
  Note: This feature only works on select PS3 games that broadcast unencrypted PlayStation usernames in their network packet payloads (such as *Grand Theft Auto IV*, *Minecraft: PlayStation®3 Edition*, *Payday 2*, *Red Dead Redemption*, and *Sniper Elite 3*).  
  Default: `False`

* **Third-Party Providers** (JSON: `CAPTURE_BLOCK_THIRD_PARTY_SERVERS`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Select which third-party server IP ranges to exclude from capture.  
  Default: `('AKAMAI_CONNECTED_CLOUD', 'AMAZON', 'BATTLEYE', 'CLOUDFLARE', 'COMNET_INTERNATIONAL_BV', 'COMVIVE_SERVIDORES', 'DEMONWARE', 'DIMENSION_DATA', 'DISCORD', 'EA', 'FRIEND_IT', 'G_CORE_LABS', 'GOOGLE_LLC', 'I3D_NET', 'LATITUDE_SH', 'LEVEL_3_PARENT', 'LIMESTONE_NETWORKS', 'MICROSOFT', 'OVH', 'PLAYSTATION_SONY', 'RUSTDESK', 'SERVERS_COM', 'TAKETWO_INTERACTIVE', 'TELLAS_GREECE', 'TENCENT', 'THE_CONSTANT_COMPANY', 'SEFLOW', 'UK_MINISTRY_OF_DEFENCE', 'UNITY_TECHNOLOGIES_APS', 'US_DEPARTMENT_OF_DEFENSE', 'VALVE', 'ZENLAYER')`

* **Custom Blocklist (IPs / Ranges)** (JSON: `CAPTURE_BLOCKED_IPS`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  IP addresses and ranges blocked from appearing in the session. Add entries here or via the right-click context menu on any player.  
  Default: `()`

* **Filtered ISPs / ASNs** (JSON: `CAPTURE_FILTERED_ISPS`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Exclude players whose ISP or ASN matches any entry in this list. Enter full or partial ISP or ASN names (e.g. Take-Two, Amazon, Hetzner, AS15169). Add entries here or via the right-click context menu on any player.  
  Default: `()`

* **Custom Capture Filter** (JSON: `CAPTURE_PREPEND_CUSTOM_CAPTURE_FILTER`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Additional BPF filter prepended to the capture filter.  
  Default: `None`

* **Block RTCP** (JSON: `CAPTURE_FILTER_BLOCK_RTCP`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Exclude RTCP (Real-Time Control Protocol) packets from capture.

RTCP packets can reveal IPs of third-party services such as Discord voice servers.
Enable this to hide those IPs; disable to see them in the session table.  
  Default: `True`

* **Block SSDP** (JSON: `CAPTURE_FILTER_BLOCK_SSDP`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Exclude SSDP (Simple Service Discovery Protocol) packets from capture (port 1900). These are local network device discovery broadcasts unrelated to gaming sessions.  
  Default: `True`

* **Block RakNet** (JSON: `CAPTURE_FILTER_BLOCK_RAKNET`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Exclude RakNet protocol packets from capture (port 19132). Used by Minecraft Bedrock Edition LAN discovery and similar services.  
  Default: `True`

* **Block DTLS** (JSON: `CAPTURE_FILTER_BLOCK_DTLS`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Exclude DTLS (Datagram Transport Layer Security) packets from capture. Identified by payload inspection.  
  Default: `True`

* **Block UAUDP** (JSON: `CAPTURE_FILTER_BLOCK_UAUDP`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Exclude UAUDP (Avaya/UA audio over UDP) packets from capture (port 4569).  
  Default: `True`

* **Block ClassicSTUN** (JSON: `CAPTURE_FILTER_BLOCK_CLASSICSTUN`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Exclude ClassicSTUN (Session Traversal Utilities for NAT) packets from capture (port 3478).  
  Default: `True`

* **Block LLMNR** (JSON: `CAPTURE_FILTER_BLOCK_LLMNR`)  
  *Path: **Settings ➔ Open Settings ➔ Capture ➔ IP Filters***  
  Exclude LLMNR (Link-Local Multicast Name Resolution) packets from capture (port 5355). These are Windows local network name resolution broadcasts unrelated to gaming sessions.  
  Default: `True`

### Session Settings

* **Sessions Logging** (JSON: `GUI_SESSIONS_LOGGING`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Sessions Logging***  
  Log session data to the session logging directory:  
  - **Windows**: `%LocalAppData%\Session Sniffer\Logging\Sessions\`  
  - **Linux**: `~/.local/share/Session Sniffer/Logging/Sessions/`  
  - **macOS**: `~/Library/Application Support/Session Sniffer/Logging/Sessions/`  
  Default: `True`

* **Delete Empty Files** (JSON: `GUI_SESSIONS_LOGGING_DELETE_EMPTY_FILES`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Sessions Logging***  
  Automatically delete session log files with no players found.  
  Default: `False`

* **Delete Empty Folders** (JSON: `GUI_SESSIONS_LOGGING_DELETE_EMPTY_FOLDERS`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Sessions Logging***  
  Automatically delete empty year, month, or day log folders.  
  Default: `False`


* **Reset Player Ports on Rejoin** (JSON: `GUI_RESET_PORTS_ON_REJOINS`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ General***  
  Clear recorded player ports when a player rejoins the session.  
  Default: `True`

* **Detected Server Color Enabled** (JSON: `GUI_SERVERS_COLOR_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Detected Servers***  
  Highlight detected game and hosting servers with a custom background color in the player tables.  
  Default: `True`

* **Detected Server Color** (JSON: `GUI_SERVERS_COLOR`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Detected Servers***  
  Background color used to highlight detected game and hosting servers in the player tables (supports standard SVG color names or hex codes).  
  Default: `purple`

* **Direct Ping (Fast)** (JSON: `PINGER_LOCAL`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Player Pinging***  
  Choose whether to send ping requests directly from your PC or through third-party web servers. Direct Ping provides significantly faster response times with no third-party rate limits, but your public IP may be visible to the target. When disabled, ping requests are routed through external servers to help hide your IP, but may be slower and subject to server rate limits or downtime.  
  Default: `True`

* **Ping Count** (JSON: `PING_COUNT`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Player Pinging***  
  Number of ping requests to send when probing a player or target. Set to 0 for continuous pinging until manually stopped (0-10000).  
  Default: `4`

* **Ping Interval** (JSON: `PING_INTERVAL_MS`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Player Pinging***  
  Delay in milliseconds between consecutive ping requests (50-10000).  
  Default: `250`

* **Ping Timeout** (JSON: `PING_TIMEOUT_MS`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Player Pinging***  
  Maximum time in milliseconds to wait for a probe response before considering the request lost or timed out (100-10000).  
  Default: `1000`

* **Ping Payload Size** (JSON: `PING_PAYLOAD_BYTES`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Player Pinging***  
  Size of the ping payload in bytes sent with ICMP and UDP probes (0-65500).  
  Default: `32`

* **Connected Rows Per Page** (JSON: `GUI_CONNECTED_TABLE_ROWS_PER_PAGE`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Table Pagination***  
  Maximum rows per page in the connected-players table. 0 = show all (0-5000).  
  Default: `0`

* **Disconnected Rows Per Page** (JSON: `GUI_DISCONNECTED_TABLE_ROWS_PER_PAGE`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Table Pagination***  
  Maximum rows per page in the disconnected-players table. 0 = show all (0-5000).  
  Default: `0`

* **Disconnected Players Enabled** (JSON: `GUI_DISCONNECTED_PLAYERS_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Disconnected Players***  
  Enable tracking and displaying disconnected players in a separate table below connected players.  
  Default: `True`

* **Disconnected Timer** (JSON: `GUI_DISCONNECTED_PLAYERS_TIMER`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Disconnected Players***  
  Seconds of inactivity before a player is marked disconnected (minimum 3).  
  Default: `10`

* **Disconnected Limit** (JSON: `GUI_DISCONNECTED_PLAYERS_LIMIT`)  
  *Path: **Settings ➔ Open Settings ➔ Session ➔ Disconnected Players***  
  Maximum number of disconnected players retained in memory and in the table. Set to 0 for unlimited (0-20000).  
  Default: `500`

### Columns Settings

* **Connected Shown Columns** (JSON: `GUI_COLUMNS_CONNECTED_SHOWN`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Column Visibility***  
  Columns shown in the connected-players table.  
  Default: `('Packets', 'PPS', 'Bandwidth', 'BPS', 'Hostname', 'Ports', 'Country', 'Region', 'ASN / ISP', 'Mobile', 'VPN', 'Hosting', 'Pinging')`

* **Disconnected Shown Columns** (JSON: `GUI_COLUMNS_DISCONNECTED_SHOWN`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Column Visibility***  
  Columns shown in the disconnected-players table.  
  Default: `('T. Session Time', 'Session Time', 'Packets', 'Bandwidth', 'Hostname', 'Ports', 'Country', 'Region', 'ASN / ISP', 'Mobile', 'VPN', 'Hosting', 'Pinging')`

* **Connected Sort Column** (JSON: `GUI_CONNECTED_TABLE_SORT_COLUMN`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Table Sorting***  
  Default column used to sort the connected-players table.  
  Default: `Last Rejoin`

* **Connected Sort Order** (JSON: `GUI_CONNECTED_TABLE_SORT_ORDER`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Table Sorting***  
  Default sort order used for the connected-players table.  
  Allowed values: `Ascending, Descending`.  
  Default: `Descending`

* **Disconnected Sort Column** (JSON: `GUI_DISCONNECTED_TABLE_SORT_COLUMN`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Table Sorting***  
  Default column used to sort the disconnected-players table.  
  Default: `Last Seen`

* **Disconnected Sort Order** (JSON: `GUI_DISCONNECTED_TABLE_SORT_ORDER`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Table Sorting***  
  Default sort order used for the disconnected-players table.  
  Allowed values: `Ascending, Descending`.  
  Default: `Ascending`

* **Show Date** (JSON: `GUI_COLUMNS_DATETIME_SHOW_DATE`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Date & Time Formatting***  
  Display the date portion in datetime columns.  
  Default: `False`

* **Show Time** (JSON: `GUI_COLUMNS_DATETIME_SHOW_TIME`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Date & Time Formatting***  
  Display the time portion in datetime columns.  
  Default: `False`

* **Show Elapsed Time** (JSON: `GUI_COLUMNS_DATETIME_SHOW_ELAPSED_TIME`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Date & Time Formatting***  
  Display elapsed time in datetime columns.  
  Default: `True`

* **Timezone Column Display** (JSON: `GUI_COLUMNS_TIMEZONE_DISPLAY`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Date & Time Formatting***  
  Controls what is shown in the Time Zone column. 'Timezone' shows only the timezone name, 'Timezone + Local Time' appends the player's current local time, 'Local Time' shows only the local time.  
  Allowed values: `Timezone, Timezone + Local Time, Local Time`.  
  Default: `Timezone`

* **Append Country Code** (JSON: `GUI_COLUMNS_GEO_COUNTRY_APPEND_ALPHA2`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Geolocation Data***  
  Append ISO 3166-1 alpha-2 code to country names.  
  Default: `True`

* **Append Continent Code** (JSON: `GUI_COLUMNS_GEO_CONTINENT_APPEND_ALPHA2`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Geolocation Data***  
  Append two-letter code to continent names.  
  Default: `True`

* **Show UserIP Notes** (JSON: `GUI_COLUMNS_USERNAMES_SHOW_NOTES`)  
  *Path: **Settings ➔ Open Settings ➔ Columns ➔ Usernames***  
  Append UserIP database notes in parentheses to the Usernames column (e.g. "Username (Note)").  
  Default: `True`

### Discord Settings

* **Enabled** (JSON: `DISCORD_PRESENCE`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Rich Presence (RPC)***  
  Enable Discord Rich Presence (RPC) status updates.  
  Default: `True`

* **Presence Title** (JSON: `DISCORD_PRESENCE_TITLE`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Rich Presence (RPC)***  
  Custom title text displayed in your Discord Rich Presence status (leave empty to disable, or use 2+ characters).  
  Default: `Sniffing session traffic`

* **Enabled** (JSON: `DISCORD_WEBHOOK_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Mirror the live Connected/Disconnected players tables to a Discord channel via webhook.  
  Default: `False`

* **Webhook URL** (JSON: `DISCORD_WEBHOOK_URL`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Discord channel webhook URL (e.g. https://discord.com/api/webhooks/<id>/<token>).  
  Default: `None`

* **Refresh Interval** (JSON: `DISCORD_WEBHOOK_REFRESH_INTERVAL`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Seconds between webhook updates. Lower values risk Discord rate limits (5-300).  
  Default: `15`

* **Include Connected Table** (JSON: `DISCORD_WEBHOOK_INCLUDE_CONNECTED`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Post the connected-players table.  
  Default: `True`

* **Include Disconnected Table** (JSON: `DISCORD_WEBHOOK_INCLUDE_DISCONNECTED`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Post the disconnected-players table.  
  Default: `True`

* **Max Rows Per Table** (JSON: `DISCORD_WEBHOOK_MAX_ROWS_PER_TABLE`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Maximum rows shown per table (extra rows are summarized as "… and N more") (1-100).  
  Default: `25`

* **Max Connected Players** (JSON: `DISCORD_WEBHOOK_MAX_CONNECTED_PLAYERS`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Maximum number of connected players sent to the webhook. Set to 0 to include all players (0-100).  
  Default: `0`

* **Max Disconnected Players** (JSON: `DISCORD_WEBHOOK_MAX_DISCONNECTED_PLAYERS`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Maximum number of disconnected players sent to the webhook. Set to 0 to include all players (0-100).  
  Default: `0`

* **Output Format** (JSON: `DISCORD_WEBHOOK_FORMAT`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Desktop: wide bordered table inside a code block (best on PC).
Mobile: per-player markdown blocks rendered inside a Discord embed (readable on phone Discord).  
  Allowed values: `Desktop, Mobile`.  
  Default: `Desktop`

* **Connected Columns** (JSON: `DISCORD_WEBHOOK_COLUMNS_CONNECTED`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Columns shown in the connected-players webhook table.  
  Default: `('Usernames', 'IP Address', 'Country', 'Ports', 'Packets', 'Session Time', 'Last Rejoin')`

* **Disconnected Columns** (JSON: `DISCORD_WEBHOOK_COLUMNS_DISCONNECTED`)  
  *Path: **Settings ➔ Open Settings ➔ Discord ➔ Webhook***  
  Columns shown in the disconnected-players webhook table.  
  Default: `('Usernames', 'IP Address', 'Country', 'Ports', 'Packets', 'Session Time', 'Last Seen')`

### Web Server Settings

* **Enable Web Server** (JSON: `WEBSERVER_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ Web Server ➔ Connection***  
  Turn on the built-in web server to view live session data in a browser on this PC, your phone, or other devices.  
  Default: `False`

* **Network Access** (JSON: `WEBSERVER_HOST`)  
  *Path: **Settings ➔ Open Settings ➔ Web Server ➔ Connection***  
  Choose whether only this PC can open the web panel (`127.0.0.1` — **This PC Only (Private)**), any device on your local network (`0.0.0.0` — **Local Network (Phone & Other Devices)**), or a specific IPv4 address assigned to this PC (**Specific IP Address (Advanced)**).  
  Default: `0.0.0.0`

* **Port** (JSON: `WEBSERVER_PORT`)  
  *Path: **Settings ➔ Open Settings ➔ Web Server ➔ Connection***  
  Network port used by the web server (1-65535). Port 80 lets you omit the port from the URL; use 8080 or 8081 if port 80 is already in use.  
  Default: `80`

* **Username** (JSON: `WEBSERVER_USERNAME`)  
  *Path: **Settings ➔ Open Settings ➔ Web Server ➔ Authentication***  
  Optional login username required to open the web panel. Leave empty to allow access without a password.  
  Default: `None`

* **Password** (JSON: `WEBSERVER_PASSWORD`)  
  *Path: **Settings ➔ Open Settings ➔ Web Server ➔ Authentication***  
  Optional login password required to open the web panel. Authentication is enabled only when both username and password are set.  
  Default: `None`

### GTA V Settings

* **Enable Looky System** (JSON: `LOOKY_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Looky System***  
  Master toggle for all Looky System features. Disabling this prevents any Looky System API calls.  
  Default: `True`

* **Game Version** (JSON: `LOOKY_GAME_VERSION`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Looky System***  
  Version filter applied to Looky System database queries (background auto-resolve and manual lookups). Crawler requests automatically target the active running game edition.  
  Allowed values: `Both, Legacy, Enhanced`.  
  Default: `Both`

* **API Key** (JSON: `LOOKY_API_KEY`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Looky System***  
  Your Looky System Bearer token. Required for all Looky System features — auto-resolve, manual lookups, and crawler requests.  
  Default: `None`

* **Solo Session Suspend Duration** (JSON: `SOLO_SESSION_DURATION`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Solo Public Session***  
  Duration in seconds to suspend the GTA5 process to trigger a solo public session (6-60).  
  Default: `6`

* **Session Host Detection** (JSON: `GUI_SESSION_HOST_DETECTION`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Session Host***  
  Detect and track the session host for the active game session.  
  Default: `True`

* **Session Host Table Icon** (JSON: `GUI_SESSION_HOST_ICON`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Session Host***  
  Display the crown icon next to the session host IP address in the session tables.  
  Default: `True`

* **Session Relay Table Icon** (JSON: `GTA5_RELAY_ICON`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Session Relays***  
  Display the relay icon next to detected GTA5 relay IP addresses in the session tables.  
  Default: `True`

* **Session Relay Packet Threshold** (JSON: `GTA5_RELAY_PACKET_THRESHOLD`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Session Relays***  
  Minimum number of packets that must be exchanged with a relay IP before it is detected as an active relay (10-10000).  
  Default: `40`

* **Session Relay Minimum PPS** (JSON: `GTA5_RELAY_MIN_PPS`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Session Relays***  
  Minimum Packets Per Second required during the consecutive traffic streak to confirm an active relay (1-100).  
  Default: `2`

* **Session Relay Streak Duration** (JSON: `GTA5_RELAY_STREAK_DURATION`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Session Relays***  
  Number of consecutive seconds a relay IP must sustain the minimum PPS rate before triggering relay detection (1-30).  
  Default: `3`

* **Session Relay Minimum Bandwidth** (JSON: `GTA5_RELAY_MIN_BANDWIDTH_KB`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Session Relays***  
  Minimum bandwidth in kilobytes (KB) on the primary relay direction (Download or Upload) required for relay detection (1-1024).  
  Default: `5`

* **Player High Rate Monitor Mode** (JSON: `HIGH_RATE_MONITOR_MODE`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Detection method for high packet rate players (each open **Player Rate Graph** window can also temporarily override its own thresholds without modifying global settings):  
  * `Smart` — dynamically calculates outlier-resistant session median + interquartile dispersion for PPS and BPS across non-idle connected players (excluding `0 PPS` disconnecting/idle entries) and flags players exceeding both dynamic thresholds (`41 PPS` and `6 KB/s` minimum floors).  
  * `Manual` — uses fixed PPS and BPS thresholds.  
  Allowed values: `Smart, Manual`.  
  Default: `Smart`

* **Player High Rate Monitor Table Icon** (JSON: `HIGH_RATE_MONITOR_ICON`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Display the Player High Rate Monitor speedometer icon in the IP Address column for players exceeding rate thresholds.  
  Default: `True`

* **Player High Rate Monitor Run in Background** (JSON: `HIGH_RATE_MONITOR_RUN_IN_BACKGROUND`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  When enabled, the Player High Rate Monitor continuously tracks player packet rates in the background even when the Player Resolver window is closed. When disabled, player rate monitoring is only active while the Player Resolver window is open.  
  Default: `True`

* **Player High Rate Monitor Auto-Select in Table** (JSON: `HIGH_RATE_MONITOR_AUTO_SELECT`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Automatically select flagged high-rate players in the connected-players table.  
  Default: `True`

* **Player High Rate Monitor PPS Threshold** (JSON: `HIGH_RATE_MONITOR_PPS_THRESHOLD`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Minimum Packets Per Second required to flag a player as high-rate traffic (20-50; can also be overridden locally in any open **Player Rate Graph** window or by dragging its dashed PPS threshold line, which switches that graph to `Manual` mode without modifying global settings).  
  Default: `30`

* **Player High Rate Monitor BPS Threshold** (JSON: `HIGH_RATE_MONITOR_BPS_THRESHOLD`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Minimum bandwidth in kilobytes per second (KB/s) required to flag a player as high-rate traffic (3-500; can also be overridden locally in any open **Player Rate Graph** window or by dragging its dashed KB/s threshold line, which switches that graph to `Manual` mode without modifying global settings).  
  Default: `5`

* **Player High Rate Monitor Duration** (JSON: `HIGH_RATE_MONITOR_DURATION_THRESHOLD`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Number of consecutive seconds player traffic must exceed both active PPS and BPS thresholds in Smart or Manual mode (1-10).  
  Default: `3`

* **Spike Sound Alerts** (JSON: `HIGH_RATE_MONITOR_SPIKE_SOUND_ENABLED`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Play spike alert sounds for players with an open **Player Rate Graph** window when their traffic exceeds the threshold (**Spike Alerts** subsection; also toggleable live via the **Spike Sound** checkbox inside the **Player High Rate Monitor** panel and any open **Player Rate Graph** window).  
  Default: `True`

* **Spike Sound Behavior** (JSON: `HIGH_RATE_MONITOR_SPIKE_SOUND_MODE`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Playback behavior when a player triggers a traffic spike (**Spike Alerts** subsection; also accessible live inside the **Player High Rate Monitor** panel and any open **Player Rate Graph** window):  
  * `Once on Spike` — plays once when traffic crosses above the threshold.  
  * `Repeating` — repeats at **Spike Sound Repeat Interval** for as long as the spike persists.  
  * `Start & End` — plays on spike start and plays a descending chime when traffic drops back below the threshold.  
  * `Repeating + End` — repeats while spiking and plays a descending chime when the spike ends.  
  * `Adaptive Geiger` — acts as a proximity and rate radar, continuously accelerating its pulse cadence (down to `~10 Hz`) and climbing across 5 rising-pitch detector tones based on live PPS/BPS and positive player approach velocity (`+ΔPPS/s`), engaging early during player approach on open **Player Rate Graph** windows.  
  Allowed values: `Once on Spike, Repeating, Start & End, Repeating + End, Adaptive Geiger`.  
  Default: `Repeating`

* **Spike Sound Repeat Interval** (JSON: `HIGH_RATE_MONITOR_SPIKE_REPEAT_INTERVAL`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Base interval in seconds between repeated spike sounds while a spike remains active (1-30; also used as the baseline cadence in `Adaptive Geiger` mode).  
  Default: `2`

* **Spike Sound Preset** (JSON: `HIGH_RATE_MONITOR_SPIKE_SOUND_PRESET`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Built-in audio tone played when a traffic spike is triggered (**Preview** button available in **Settings**).  
  Allowed values: `Ding, Radar Ping, Double Beep, Geiger Click, Siren Pulse`.  
  Default: `Ding`

* **Spike Sound Volume** (JSON: `HIGH_RATE_MONITOR_SPIKE_SOUND_VOLUME`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Playback volume percentage for traffic spike alert sounds (0-100%; `0%` mutes audio playback; **Spike Alerts** subsection; also adjustable live via the clickable mute icon, mouse wheel, and volume slider inside the **Player High Rate Monitor** panel and any open **Player Rate Graph** window).  
  Default: `100`

* **Spike Trigger Condition** (JSON: `HIGH_RATE_MONITOR_SPIKE_TRIGGER_METRIC`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Condition that activates spike alert sounds and visual graph highlights:  
  * `Either (PPS or BPS)` — triggers immediately as soon as either PPS or KB/s reaches its threshold.  
  * `Follow Monitor` — triggers only after sustaining the active **Player High Rate Monitor Mode** and **Duration** requirement.  
  * `Both (PPS and BPS)` — triggers immediately when both PPS and KB/s reach their thresholds simultaneously.  
  * `PPS Only` — triggers immediately when PPS reaches its threshold.  
  * `BPS Only` — triggers immediately when KB/s reaches its threshold.  
  Allowed values: `Either (PPS or BPS), Follow Monitor, Both (PPS and BPS), PPS Only, BPS Only`.  
  Default: `Either (PPS or BPS)`

* **Spike Visual Highlight** (JSON: `HIGH_RATE_MONITOR_SPIKE_VISUAL_ALERT`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Render a dynamic multi-stop heat color gradient (`Green/Cyan ➔ Lime ➔ Yellow ➔ Orange ➔ Crimson ➔ Rose-Magenta`) along **Player Rate Graph** curves and area fills, paired with a heat-interpolated frame, danger-zone tint above threshold, and live `RADAR` / `SPIKE` status badges (with `▲` approach trend indicator).  
  Default: `True`

* **Auto-Open Graph on Spike** (JSON: `HIGH_RATE_MONITOR_AUTO_OPEN_GRAPH`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player High Rate Monitor***  
  Automatically open a live **Player Rate Graph** window (without stealing active window focus) whenever a player becomes flagged by the **Player High Rate Monitor**. Can also be toggled directly via the **Auto-open Graphs** checkbox in the **Player High Rate Monitor** panel.  
  Default: `False`

* **Player Identifier Table Icon** (JSON: `PLAYER_IDENTIFIER_ICON`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player Identifier***  
  Display the Player Identifier target icon in the IP Address column for players identified by the tool.  
  Default: `True`

* **Player Identifier Spike Z-Score** (JSON: `PLAYER_IDENTIFIER_SPIKE_ZSCORE`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player Identifier***  
  Statistical sensitivity threshold (z-score) to detect traffic spikes during correlation (1.0-20.0).  
  Default: `3.0`

* **Player Identifier Spike Duration** (JSON: `PLAYER_IDENTIFIER_SPIKE_SECONDS`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player Identifier***  
  Number of consecutive seconds a traffic burst must sustain to identify a player (1-30).  
  Default: `3`

* **Player Identifier Baseline Duration** (JSON: `PLAYER_IDENTIFIER_BASELINE_SECONDS`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player Identifier***  
  Duration in seconds to profile quiet background traffic before triggering player resolution (5-120).  
  Default: `10`

* **Player Identifier Contamination Z-Score** (JSON: `PLAYER_IDENTIFIER_CONTAMINATION_ZSCORE`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player Identifier***  
  Z-score threshold for detecting baseline contamination. Aborts baseline if an IP sustains this z-score (3.0-50.0).  
  Default: `10.0`

* **Player Identifier Contamination Duration** (JSON: `PLAYER_IDENTIFIER_CONTAMINATION_SECONDS`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player Identifier***  
  Consecutive seconds an IP must stay above the contamination z-score to trigger a baseline abort (1-30).  
  Default: `5`

* **Player Identifier Contamination Grace Period** (JSON: `PLAYER_IDENTIFIER_CONTAMINATION_MIN_SAMPLES`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player Identifier***  
  Minimum samples collected before contamination checking activates (5-60).  
  Default: `15`

* **Player Identifier Baseline Timeout** (JSON: `PLAYER_IDENTIFIER_BASELINE_TIMEOUT`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player Identifier***  
  Maximum time limit in seconds for the baseline phase before forcing baseline lock (10-300).  
  Default: `30`

* **Player Identifier Session Drift Z-Score** (JSON: `PLAYER_IDENTIFIER_SESSION_DRIFT_ZSCORE`)  
  *Path: **Settings ➔ Open Settings ➔ GTA V ➔ Player Identifier***  
  Aggregate z-score threshold across all tracked IPs for detecting session-wide traffic drift (1.0-30.0).  
  Default: `6.0`
</details>

## Scan through a VPN

When using a VPN, ensure you select your VPN's specific network interface for scanning:
- When launching Session Sniffer, select your VPN interface from the network interface selection screen.
- If the application is already running or has automatically connected to an interface, you can open it at any time from the menu bar via **Capture ➔ Change Interface**.

## Scan for a console or mobile device

In order to scan a console (PS3/PS4/PS5, Xbox 360/Xbox One/Xbox Series X|S, Nintendo Switch) or a mobile device (Android, iOS), choose the method below that matches how your device connects to the internet:

### Method 1: Shared PC Connection (Mobile Hotspot or Ethernet Cable) — Recommended

Use this method if your console or mobile device connects to the internet directly through your PC (via Mobile Hotspot or an Ethernet cable connected to your PC). Because all traffic already routes through your PC, ARP spoofing is not needed.

#### Step 1: Share your PC's internet connection
You can do this using either an Ethernet cable or Wi-Fi (choose one):
- **Ethernet Cable**: Connect an Ethernet cable between your PC and your console. (See this [video tutorial demonstrating the setup](https://www.youtube.com/watch?v=HjILE_bnl0E)).
- **Wi-Fi Hotspot**: Enable the **Mobile hotspot** / Wi-Fi sharing feature (directly via **Capture ➔ Hotspot & Sharing** on Windows, or in your operating system settings: Windows Settings, Linux Network Settings, or macOS System Settings ➔ General ➔ Sharing ➔ Internet Sharing) to share your PC's internet connection wirelessly.

#### Step 2: Connect the console to the shared network
Disconnect your console from any current internet connection, then connect it to the network you just created—either the PC's Wi-Fi hotspot or via the Ethernet cable connected to your PC.

#### Step 3: Launch Session Sniffer and select your device
1. Open the network interface selection screen:
   - When launching Session Sniffer, this screen will appear automatically (unless you previously enabled **Auto Connect**).
   - If the application is already running or has automatically connected to an interface, you can open it at any time from the menu bar via **Capture ➔ Change Interface**.
2. Make sure the **Enable ARP Spoofing** option at the bottom is **unchecked**.
3. In the interface table, look for the entry matching your console:
   - Look for rows labeled **Neighbour** in the **Type** column (or your shared adapter / hotspot).
   - Check the **Vendor Name** column to easily identify your console:
     - **Sony Interactive Entertainment Inc.** for PlayStation
     - **Microsoft Corporation** for Xbox
   - If vendor names are not shown or you are unsure, cross-reference the table's **IP Address** and **MAC Address** with the network settings on your console.
4. Select the matching row and click **Start Capture** (or double-click the row).

---

### Method 2: Over Wi-Fi / Local Network (ARP Spoofing)

Use this method if your console or mobile device connects independently to the same Wi-Fi network or router as your PC (without going through your PC). In this setup, Session Sniffer uses a feature called **ARP Spoofing**—which routes the device's traffic through your PC so the application can capture its packets.

1. Turn on your console or mobile device and make sure it is connected to the same Wi-Fi network or router as your PC.
2. Open the network interface selection screen:
   - When launching Session Sniffer, this screen will appear automatically (unless you previously enabled **Auto Connect**).
   - If the application is already running or has automatically connected to an interface, you can open it at any time from the menu bar via **Capture ➔ Change Interface**.
3. At the bottom of the interface selection screen, check the **Enable ARP Spoofing** option. (This allows you to view connected external devices on your local network, and automatically unchecks *Hide Neighbours*).
4. If your device does not appear in the list right away, click the **Refresh ARP** button next to the options to sweep and ping your local network for active devices.
5. Identify your console or mobile device in the table:
   - Look for rows labeled **Neighbour** in the **Type** column.
   - Check the **Vendor Name** column (**Sony Interactive Entertainment Inc.** for PlayStation, **Microsoft Corporation** for Xbox).
   - If needed, cross-reference the **IP Address** and **MAC Address** with the network settings on your console.
6. Select its row and click **Start Capture** (or double-click the device entry).

## Resolving Country, City and ASN / ISP IP Lookup columns

The application uses the free [MaxMind GeoLite2 databases](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data/) to resolve this information.  
Upon startup, it automatically checks for updates and downloads the latest versions from the [P3TERX/GeoLite.mmdb](https://github.com/P3TERX/GeoLite.mmdb) repository.

If this repository becomes unavailable, you must manually download the following databases: `GeoLite2-ASN.mmdb`, `GeoLite2-City.mmdb`, and `GeoLite2-Country.mmdb`.  
To do this, sign up for a free GeoLite2 account on the official [MaxMind](https://www.maxmind.com/) website.  
Once downloaded, place the files into the GeoLite2 Databases directory:  
- **Windows**: `%LocalAppData%\Session Sniffer\GeoLite2 Databases\`  
- **Linux**: `~/.local/share/Session Sniffer/GeoLite2 Databases/`  
- **macOS**: `~/Library/Application Support/Session Sniffer/GeoLite2 Databases/`

> [!NOTE]
> MaxMind's strict [license](https://www.maxmind.com/en/site-license-overview) prevents public distribution of these databases, so they must be obtained directly from their website.

## Resolving other IP Lookup columns

The application uses the free [IP-API service](https://ip-api.com/) to resolve this information.  
No configuration is required; this process is handled automatically in the background.  
The service allows up to 1,500 IP resolutions per minute.

# Looky System Configuration

Looky System is a paid third-party IP-to-player lookup service that enables automatic GTA Online (PC) username resolution in Session Sniffer.

---

## 🔑 Obtaining an API Key

To use the Looky System integration, you need a valid Bearer Token (API Key):
* Visit the official Looky System website at [https://looky-gta.cc/](https://looky-gta.cc/).
* Or purchase access/get details via their official [Discord Server](https://discord.com/invite/umZ4yXRVfE).

---

## ⚙️ Configuration Steps

To configure and enable Looky System:

### 1. Enable the GTA V Feature Set
Looky System is tailored for GTA Online and is only active when the GTA V Feature Set is enabled.
* Go to **Settings ➔ Open Settings ➔ Capture**.
* Under the **General** group, change **Feature Set** to `GTA V`.

### 2. Enter your API Key
* Go to the **GTA V** tab in the Settings dialog, under the **Looky System** group.
* Check **Enable Looky System** (this master toggle enables automatic background username resolution, manual lookups, and crawler requests).
* Paste your token into the **API Key** text box.
* Once pasted, the application will automatically run a background check to verify your token and display your subscription details, Rockstar ID, and API Access status in the **Account Information** panel.

### 3. Adjust Additional Options
* **Game Version**: Customize whether to query **Both** (recommended default), **Legacy**, or **Enhanced** database records for username lookups. (Crawler bot requests automatically detect and target the actively running game edition).

### 4. Save and Apply
* Click **Save** to save and apply the configuration.

# UserIP JSON Databases Configuration

## What's a UserIP database?

A UserIP database tracks users by linking their in-game usernames to their IP addresses (along with optional per-entry notes).

In earlier versions, Session Sniffer used a single database, `Blacklist.ini`, for blacklisting users.  
Since [v1.1.8](https://github.com/BUZZARDGTA/Session-Sniffer/releases/tag/v1.1.8), you can create multiple lists with custom behaviors to better suit your needs.

By default, these `.json` database files are generated the first time the application runs:

* `Blacklist.json`: Highlights users in red and notifies/logs when they are detected.
* `Enemylist.json`: Highlights users in dark goldenrod and notifies you when they join the session.
* `Friendlist.json`: Highlights users in dark green while keeping voice notifications about them.
* `Randomlist.json`: Highlights users in black while suppressing popup notifications about them.
* `Searchlist.json`: Highlights users in blue and tracks whose IPs you are searching for.


You can create, import, export, and delete UserIP database files, as well as customize their settings and manage entries (including inline-editable **Notes**), directly within the application using the **UserIP Manager** (accessed via **Tools ➔ UserIP Manager** or by right-clicking any player in the table). These database files are stored inside the `UserIP Databases` directory in Roaming AppData. Automated and manual backups of all UserIP databases are stored inside the `UserIP Databases Backups` directory as ZIP archives.

## UserIP Settings

These are settings specific to each UserIP database's `settings` JSON object. You can customize them using the visual editor inside the **UserIP Manager**.

For detailed explanations of each UserIP database setting, **click to expand below:**

<details>
<summary>📖 UserIP Database Settings Details (Click to Expand/Collapse)</summary>

* `ENABLED`  
Determine if you want to enable this UserIP database.  
Default: `true`

* `COLOR`  
Determine which color will be applied to these users in the GUI tables. Valid values include any standard SVG/CSS color name (e.g., `"RED"`, `"DARKGREEN"`, `"BLUE"`), `#RRGGBB` hex code, or `""` for no custom color.

* `LOG`  
Determine if you want to log these users to the UserIP logging file when they are detected.  
Default: `false` (`true` on default built-in databases)

* `NOTIFICATIONS`  
Determine if you want to display a notification dialog when a user from this database is detected.  
Default: `false`

* `VOICE_NOTIFICATIONS`  
The voice that will play when a user is detected or disconnects.  
Allowed values: `"Male"`, `"Female"`, `false` (disable).  
Default: `false`

* `PROTECTION`  
Trigger process suspension protection when a user from this database is found (when supported by the active feature set).  
Allowed values: `true`, `false`.  
Default: `false`

* `PROTECTION_SUSPEND_PROCESS_MODE`  
Specifies the suspension mode or duration (in seconds) when `PROTECTION` is `true`.  
- `"Auto"`: Keep the process suspended while the player's IP remains active in the session.  
- **Integer**: Suspend for a fixed number of seconds (e.g., `10`).  
Default: `"Auto"`

</details>

## UserIP Entries

Each entry in the `entries` array of a UserIP `.json` database file is a structured JSON object with metadata and ISO-8601 local timestamps:

```json
{
    "username": "ExamplePlayer",
    "ip": "192.168.1.100",
    "is_looky": false,
    "notes": "Met in session",
    "source": "Manual",
    "detections_count": 3,
    "added_at": "2026-10-15T12:30:00+02:00",
    "updated_at": "2026-10-15T12:45:00+02:00",
    "first_seen_at": "2026-10-15T12:31:10+02:00",
    "last_seen_at": "2026-10-15T13:15:42+02:00"
}
```

UserIP databases and the **UserIP Manager** support single IP addresses, IP ranges, CIDR blocks, notes, origin tracking, detection counters, and timestamps:

- **Single IP Address**: `"192.168.1.100"`
- **IP Range**: `"192.168.1.1-192.168.1.50"`
- **CIDR Block**: `"192.168.1.0/24"`
- **Notes** (`"notes"`): Optional text note editable inline in the **UserIP Manager**, via the right-click **UserIP ➔ Edit Note…** menu on any known player in the session tables, and displayed directly in the **Usernames** column (when **Show UserIP Notes** is enabled), in the **Usernames** column hover tooltip, and in the UserIP detection dialog.
- **Source** (`"source"`): Tracks how the entry was added (`"Manual"`, `"Looky"`, `"Auto-IP"`, or `"Import"`).
- **Detections** (`"detections_count"`): Automatically incremented each time the entry is matched in a live session.
- **Timestamps** (`"added_at"`, `"updated_at"`, `"first_seen_at"`, `"last_seen_at"`): Stored as ISO-8601 strings with local timezone offset and displayed as sortable columns in the **UserIP Manager**, in the **Usernames** column hover tooltip, and in the **UserIP Detected** dialog.
