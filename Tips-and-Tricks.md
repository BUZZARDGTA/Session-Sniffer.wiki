# GTA/RDR Online Tips and Tricks

- When you join a session, the host is typically the player with the oldest date and time in the **"Last Rejoin"** column of the **connected players list**. However, this becomes inaccurate if the host disconnects.
- The default game port for players is 6672; however, the purpose of the other ports remains unclear.
- When a player exhibits unusually high PPS, Bandwidth, and BPS, it typically indicates that the player is acting as a network relay. In practical terms, this means that network traffic from one or more other players is being routed through that player, effectively causing two or more players to be connected via a single client.

---

# Obtaining / Resolving Someone's IP Address

## Applies to Any Game or Service Using P2P

- When a player joins your session, their IP address can be obtained from the most recent entry in the **connected players list**, based on their **"Last Rejoin"** column.
- When a player leaves your session, their IP address can be obtained from the most recent entry in the **disconnected players list**, based on their **"Last Seen"** column.
- You can track a player by saving all IP addresses from the **connected players list** during your current session.
  - Add each IP address alongside the corresponding in-game username to the `UserIP Databases\Searchlist.json` file.
  - In future sessions, if the **Searchlist database** notifies you that this tracked player is in your session, and you see the targeted in-game username, it confirms that the IP address has been successfully recorded.
  - You can then update the `UserIP Databases\Searchlist.json` file to remove any other IP addresses associated with the targeted in-game username.
- A similar method is to monitor the **"Rejoins"** column to detect when a player has disconnected and rejoined your session. This can help you track a player who was previously seen in another session or has returned to yours.
- You can invite them to your private session; in this case, the only IP address from the **connected players list** displayed will be that of your target.
- Analyzing country information can help identify a player if only one person in the session matches that country in the sniffer.  
  If the country isn't obvious, you can try subtly asking them in a casual way — for example: *"This community is so diverse! Where are you from?"*  
  This approach feels natural and may encourage them to share, helping you confirm which IP belongs to them.

---

## Specific to GTA/RDR Online

- You can check a player's country if they have publicly shared it on their Rockstar Games Social Club profile.
  To do so, visit: [https://socialclub.rockstargames.com/member/Player_Username/](https://socialclub.rockstargames.com/member/Player_Username/) and replace `Player_Username` with their actual username.
- You can identify a specific player's IP by spectating them (using **TV** or the **Orbital Cannon**) or by physically approaching them in-game.  
  Because the game sends more data to render players who are near you or being spectated, their network traffic will reliably spike.  
  - **Automated Method (Recommended):** If you have the **GTA V** or **RDR2** Feature Set enabled, navigate to **Toolbar ➔ GTA V / RDR2 ➔ Player Resolver** and use the **Player Identifier** tab. It will automatically baseline the session's traffic and detect these spikes for you.
  - **Manual Method:** Sort the connected players list by **PPS** (Packets Per Second) and watch for the value to jump when you spectate or approach the target. *(Note: This manual method requires some experience to interpret the data correctly).*
