# GTA/RDR Online Tips and Tricks

- **Session Host Detection**: When the **GTA V** or **RDR2** Feature Set is enabled (**Settings ➔ Open Settings ➔ Capture ➔ General ➔ Feature Set**), Session Sniffer automatically detects the session host, marks them with a crown icon in the **IP Address** column, and tracks current and past hosts under **GTA V / RDR2 ➔ Current Session** and **Session History**. Manually (or without a feature set), when you first join a session, the host is typically the player with the oldest date and time in the **"Last Rejoin"** column of the **connected players list** until host migration occurs.
- The default game port for players is 6672; however, the purpose of the other ports remains unclear.
- **Relay & High-Rate Traffic Detection**: With the **GTA V** Feature Set enabled, dedicated Rockstar/Microsoft relay servers are automatically flagged with a relay icon in the **IP Address** column (configurable under **Settings ➔ Open Settings ➔ GTA V ➔ Session Relays** and **Tools ➔ Detections Manager**, provided **Take-Two Interactive** / **Microsoft** are not blocked under **Third-Party Providers**). When a regular player exhibits unusually high **PPS**, **Bandwidth**, and **BPS** (also highlighted automatically by the **Player High Rate Monitor**), it typically indicates either close in-game proximity/spectating or P2P traffic being routed through that client on behalf of other players.

---

# Obtaining / Resolving Someone's IP Address

## Applies to Any Game or Service Using P2P

- When a player joins your session, their IP address can be obtained from the most recent entry in the **connected players list**, based on their **"Last Rejoin"** column.
- When a player leaves your session, their IP address can be obtained from the most recent entry in the **disconnected players list**, based on their **"Last Seen"** column.
- You can narrow down a specific player's IP across sessions using the built-in **Searchlist** database:
  - Select the unknown candidate players in the **connected players list**, right-click, choose **UserIP ➔ Add Selected ➔ Searchlist** (or **UserIP ➔ Add ➔ Searchlist** for a single player), and enter the target player's in-game username.
  - In future sessions, if **Searchlist** highlights or notifies you that one of those candidate IPs rejoined while that player is in your lobby, you have confirmed which IP belongs to them.
  - Right-click the confirmed player (**UserIP ➔ Move**) to move them to your permanent list (such as `Blacklist`, `Enemylist`, or `Friendlist`), or clean up the remaining unconfirmed candidate IPs directly in **Tools ➔ UserIP Manager**.
- A similar method is to monitor the **"Rejoins"** column to detect when a player has disconnected and rejoined your session. This can help you track a player who was previously seen in another session or has returned to yours.
- You can invite them to your private session; in this case, the only IP address from the **connected players list** displayed will be that of your target.
- Analyzing country information can help identify a player if only one person in the session matches that country in the sniffer.  
  If the country isn't obvious, you can try subtly asking them in a casual way — for example: *"This community is so diverse! Where are you from?"*  
  This approach feels natural and may encourage them to share, helping you confirm which IP belongs to them.

---

## Specific to GTA/RDR Online

- You can identify a specific player's IP by spectating them (using **TV** or the **Orbital Cannon**) or by physically approaching them in-game.  
  Because the game sends more data to render players who are near you or being spectated, their network traffic will reliably spike.  
  - **Automated Method (Recommended):** If you have the **GTA V** or **RDR2** Feature Set enabled, navigate to **GTA V / RDR2 ➔ Player Resolver** and use the **Player Identifier** tab. It will automatically baseline the session's traffic and detect these spikes for you.
  - **Manual Method:** Sort the connected players list by **PPS** (Packets Per Second) and watch for the value to jump when you spectate or approach the target. *(Note: This manual method requires some experience to interpret the data correctly).*
