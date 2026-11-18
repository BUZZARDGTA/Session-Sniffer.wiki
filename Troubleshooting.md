# Scanner is stuck

When the scanner is stuck (no IPs detected), it typically indicates one of the following situations:

- You are not currently in an online session with at least one other player.
- The application configuration may not be set up correctly.  
  Please refer to [Script Settings Configuration](https://github.com/BUZZARDGTA/Session-Sniffer/wiki/Configuration-Guide#script-settings-configuration) for detailed instructions.
- As mentioned just below in [Some players are undetected](#some-players-are-undetected), any of the following may be causing the issue:
  - **In GTA Online**, if you're using a mod menu, you might have the "Force Relay Connection" feature enabled, which is typically found in the "Protections" menu.
  - P2P traffic might be blocked by your firewall, VPN, or even ISP.

# Some players are undetected

- **In GTA Online**, some players may occasionally go undetected, but it's important to note that this issue is not specific to Session Sniffer as the same players may also be undetected by mod menus username IP resolving.  
  This happens because players may be connected through the dedicated game servers (details are not fully known), or they might be connected via someone else's connection as a "relay" (specifics remain unclear).  
  Additionally, on PC, some players may use features like "Force Relay Connections", which are only available through mod menus, to mask their presence by forcing their connection through the dedicated game server.
- Firewalls, VPNs, or even some rare Internet Service Providers (ISPs) can also block Peer-To-Peer (P2P) traffic, resulting in very few or no packets being sniffed from these players.

# Unrelated / False Positive IPs Detected

The display of unrelated IPs can occur in certain scenarios.  
Efforts have been made to minimize this occurrence by optimizing the internal capture filter logic in the source code.  
If you have other Peer-To-Peer (P2P) applications running, such as a BitTorrent client, they may contribute to this issue.  
To mitigate this, it is recommended to close all other P2P applications while using Session Sniffer (or, on PC, set **Capture Scope** under **Settings ➔ Open Settings ➔ Capture ➔ General** to lock packet capture strictly to your target game process).

Additionally, you can enhance filtering using the built-in options in the Settings dialog (**Settings ➔ Open Settings**):
- Enable third-party server exclusions under **Third-Party Providers** (**Settings ➔ Open Settings ➔ Capture ➔ IP Filters**).
- Adjust the **Feature Set** (**Settings ➔ Open Settings ➔ Capture ➔ General**) to match the game or program you are scanning.
- Block unwanted IPs, CIDR subnets, IP ranges, or entire providers using **Custom Blocklist (IPs / Ranges)** and **Filtered ISPs / ASNs** (**Settings ➔ Open Settings ➔ Capture ➔ IP Filters**), or directly by right-clicking any entry in the session table.

Read [📖 Settings Details](https://github.com/BUZZARDGTA/Session-Sniffer/wiki/Configuration-Guide#editing-settings) for more information about these settings.

Furthermore, if you still need low-level packet filtering beyond the built-in blocklists, you can add a custom BPF expression under **Custom Capture Filter** (**Settings ➔ Open Settings ➔ Capture ➔ IP Filters**).
For example:

```
not net 10.0.0.0/24 and not (host 10.0.0.1 or host 10.0.0.2)
```

This capture filter serves as an example and demonstrates various ways to block an IP, multiple IPs, or an IP range/CIDR.
