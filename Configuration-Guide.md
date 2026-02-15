# Script Settings Configuration

Before proceeding, ensure you are using Windows 10 (x64) or above.

Additionally, for packet sniffing functionality, you'll require to install [Npcap](https://nmap.org/npcap/) driver.  

## Editing Settings

## Example Settings file:
```
CAPTURE_INTERFACE_NAME=Ethernet
CAPTURE_IP_ADDRESS=192.168.1.158
CAPTURE_MAC_ADDRESS=34:5A:60:62:B3:C7
CAPTURE_ARP_SPOOFING=False
CAPTURE_BLOCK_THIRD_PARTY_SERVERS=True
CAPTURE_PROGRAM_PRESET=None
CAPTURE_OVERFLOW_TIMER=3.0
CAPTURE_PREPEND_CUSTOM_CAPTURE_FILTER=None
CAPTURE_PREPEND_CUSTOM_DISPLAY_FILTER=None
GUI_INTERFACE_SELECTION_AUTO_CONNECT=False
GUI_INTERFACE_SELECTION_HIDE_INACTIVE=True
GUI_INTERFACE_SELECTION_HIDE_ARP=False
GUI_SESSIONS_LOGGING=True
GUI_RESET_PORTS_ON_REJOINS=True
GUI_CONNECTED_FIELDS_TO_HIDE=('PPM', 'Middle Ports', 'First Port', 'Continent', 'R. Code', 'City', 'District', 'ZIP Code', 'Lat', 'Lon', 'Time Zone', 'Offset', 'Currency', 'Organization', 'ISP', 'AS', 'ASN')
GUI_DISCONNECTED_FIELDS_TO_HIDE=('PPM', 'Middle Ports', 'First Port', 'Continent', 'R. Code', 'City', 'District', 'ZIP Code', 'Lat', 'Lon', 'Time Zone', 'Offset', 'Currency', 'Organization', 'ISP', 'AS', 'ASN')
GUI_DATE_FIELDS_SHOW_DATE=False
GUI_DATE_FIELDS_SHOW_TIME=False
GUI_DATE_FIELDS_SHOW_ELAPSED=True
GUI_FIELD_SHOW_COUNTRY_CODE=True
GUI_FIELD_SHOW_CONTINENT_CODE=True
GUI_DISCONNECTED_PLAYERS_TIMER=10.0
DISCORD_PRESENCE=True
SHOW_DISCORD_POPUP=True
UPDATER_CHANNEL=Stable
```

To edit the script settings, open the `Settings.ini` file located at:  
`%AppData%\Session-Sniffer\Settings.ini`  
This file is created upon the first script launch and automatically updates thereafter.

Please note that any changes made to the file will take effect only after restarting the script.  
If unsure about a setting, remove its line. The script will analyze the file and reset missing settings to defaults upon restart.

For detailed explanations of each setting, **click to expand below:**

<details>
<summary>📖 Settings Details (Click to Expand/Collapse)</summary>

* `<CAPTURE_INTERFACE_NAME>`  
The network interface from which packets will be captured.

* `<CAPTURE_IP_ADDRESS>`  
The IP address of a network interface on your computer from which packets will be captured.  
If the `<CAPTURE_ARP_SPOOFING>` setting is enabled, it can be from any device on your home network.
Valid example value: "x.x.x.x"

* `<CAPTURE_MAC_ADDRESS>`  
The MAC address of a network interface on your computer from which packets will be captured.  
If the `<CAPTURE_ARP_SPOOFING>` setting is enabled, it can be from any device on your home network.  
Valid example value: "xx:xx:xx:xx:xx:xx" or "xx-xx-xx-xx-xx-xx"

* `<CAPTURE_ARP_SPOOFING>`  
Allows you to capture from devices located outside your computer but within your home network, such as gaming consoles and smartphones.

* `<CAPTURE_BLOCK_THIRD_PARTY_SERVERS>`  
Determine if you want or not to block the annoying IP ranges from servers that shouldn't be detected.

* `<CAPTURE_PROGRAM_PRESET>`  
A program preset that will help capturing the right packets for your program.  
Supported program presets are only "GTA5" and "Minecraft".  
Note that Minecraft only supports Bedrock Edition.  
Please also note that Minecraft have only been tested on PCs.  
I do not have information regarding it's functionality on consoles.

* `<CAPTURE_OVERFLOW_TIMER>`  
This timer represents the duration between the timestamp of a captured packet and the current time.  
When this timer is reached, the tshark process will be restarted.  
Valid values include any number greater than or equal to 3.

* `<CAPTURE_PREPEND_CUSTOM_CAPTURE_FILTER>`  
**For advanced users**; Allows you to specify a custom Tshark capture filter that will be prepended to the script’s internal one.  
Learn more: [Wireshark Capture Filters](https://wiki.wireshark.org/CaptureFilters) / [Tshark Capture Filters](https://tshark.dev/capture/capture_filters/)

* `<CAPTURE_PREPEND_CUSTOM_DISPLAY_FILTER>`  
**For advanced users**; Allows you to specify a custom Tshark display filter that will be prepended to the script’s internal one.  
Learn more: [Wireshark Display Filters](https://wiki.wireshark.org/DisplayFilters) / [Tshark Display Filters](https://tshark.dev/analyze/packet_hunting/packet_hunting/)

* `<GUI_INTERFACE_SELECTION_AUTO_CONNECT>`  
Allows you to skip the network interface selection by automatically  
using the `<CAPTURE_INTERFACE_NAME>`, `<CAPTURE_IP_ADDRESS>` and `<CAPTURE_MAC_ADDRESS>` settings.

* `<GUI_INTERFACE_SELECTION_HIDE_INACTIVE>`  
Hides inactive network interfaces from the interface selection dialog.

* `<GUI_INTERFACE_SELECTION_HIDE_ARP>`  
Hides external devices from the interface selection dialog when ARP spoofing is disabled.

* `<GUI_SESSIONS_LOGGING>`  
Determine if you want to log the gui session's output to the "Sessions Logging" folder.  
It is synced with the gui tables output and contains all fields.

* `<GUI_RESET_PORTS_ON_REJOINS>`  
When a player rejoins, clear their previously detected ports list.

* `<GUI_CONNECTED_FIELDS_TO_HIDE>`  
Specifies a list of fields you wish to hide from the output.  
It can only hides field names that are not essential to the script's functionality.  
Valid values include any of the following field names:
["Last Port", "Intermediate Ports", "First Port", "Continent", "Country", "Region", "R. Code", "City", "District", "ZIP Code", "Lat", "Lon", "Time Zone", "Offset", "Currency", "Organization", "ISP", "ASN / ISP", "AS", "ASN", "Mobile", "VPN", "Hosting"]

* `<GUI_DISCONNECTED_FIELDS_TO_HIDE>`  
Specifies a list of fields you wish to hide from the output.  
It can only hides field names that are not essential to the script's functionality.  
Valid values include any of the following field names:
["Last Port", "Intermediate Ports", "First Port", "Continent", "Country", "Region", "R. Code", "City", "District", "ZIP Code", "Lat", "Lon", "Time Zone", "Offset", "Currency", "Organization", "ISP", "ASN / ISP", "AS", "ASN", "Mobile", "VPN", "Hosting"]

* `<GUI_DATE_FIELDS_SHOW_DATE>`  
Shows or not the date from which a player has been captured in "First Seen", "Last Rejoin" and "Last Seen" fields.

* `<GUI_DATE_FIELDS_SHOW_TIME>`  
Shows or not the time from which a player has been captured in "First Seen", "Last Rejoin" and "Last Seen" fields.

* `<GUI_DATE_FIELDS_SHOW_ELAPSED>`  
Shows or not the elapsed time from which a player has been captured in "First Seen", "Last Rejoin" and "Last Seen" fields.

* `<GUI_FIELD_SHOW_COUNTRY_CODE>`  
Specify whether to display the country's ISO 2-letter code in parentheses next to the country name.

* `<GUI_FIELD_SHOW_CONTINENT_CODE>`  
Specify whether to display the continent's ISO 2-letter code in parentheses next to the continent name.

* `<GUI_DISCONNECTED_PLAYERS_TIMER>`  
The duration after which a player will be moved as disconnected on the console if no packets are received within this time.  
Valid values include any number greater than or equal to 3.

* `<DISCORD_PRESENCE>`  
Determine if you want or not to enable Discord presence.

* `<SHOW_DISCORD_POPUP>`  
Determine if you want or not to display a popup message about the Discord server.

* `<UPDATER_CHANNEL>`
Choose whether you want early access to new features.  
Setting it to RC allows you to receive updates before others but may introduce minor bugs.  
The default is Stable.

</details>

## Scan trough a VPN

When using a VPN, make sure that you scan from your actual VPN interface.  
Additionally, ensure that in the `Settings.ini` file located at `%AppData%\Session-Sniffer\Settings.ini`, the setting `<GUI_INTERFACE_SELECTION_AUTO_CONNECT>` is set to `False` value.

## Scan for a console

In order to scan for a console (PS3/PS4/PS5 and Xbox 360/Xbox One/Xbox Series X), you'll need to follow these steps:

1. Open the `Settings.ini` file located at `%AppData%\Session-Sniffer\Settings.ini`.
2. If not already done, set `<GUI_INTERFACE_SELECTION_AUTO_CONNECT>` to `False` value, so that it forces entering the "Capture Network Interface Selection" screen at script's startup.
3. Enable the `<CAPTURE_ARP_SPOOFING>` setting by setting its value to `True`. (This setting allows you to view all currently connected external devices within your local network in the script's "Capture network interface selection" screen)
4. Ensure that your console is currently running and **connected to internet through your PC's internet connection (Wired / Hotspot)**.
5. Start the script and wait for it to enter the "Capture network interface selection" screen.
6. Then, you'll need to identify the console's IP and MAC Address and select it accordingly.

## Resolving Country, City and ASN / ISP IP Lookup fields

The script relies on the free [MaxMind’s GeoLite2 databases](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) to resolve these informations.  
Upon startup, it automatically attempts to check for updates and downloads the latest version from the [PrxyHunter/GeoLite2](https://github.com/PrxyHunter/GeoLite2) repository.

In the event that this repository is deleted, you will need to manually download the following MaxMind GeoLite2 databases: `GeoLite2-ASN.mmdb`, `GeoLite2-City.mmdb` and `GeoLite2-Country.mmdb`.  
You can obtain copies of these databases by signing up for GeoLite2 on the [MaxMind](https://www.maxmind.com/) official website and downloading them from there.  
Then you will need to place the database files into the existing `GeoLite2 Databases` folder within the script's directory.

Please note that I am not allowed to publicly distribute their databases in my project due to their strict [license](https://www.maxmind.com/en/site-license-overview).  
You must obtain it directly from [MaxMind](https://www.maxmind.com/) website.

## Resolving other IP Lookup fields

The script relies on the free [IP-API website](https://ip-api.com/) to resolve these informations.  
No action is required, as the script handles this process seamlessly.  
It allows up to 1500 IP resolutions per minute.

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
