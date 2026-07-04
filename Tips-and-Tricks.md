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
  - Add each IP address alongside the corresponding in-game username to the `UserIP Databases\Searchlist.ini` file.
  - In future sessions, if the **Searchlist database** notifies you that this tracked player is in your session, and you see the targeted in-game username, it confirms that the IP address has been successfully recorded.
  - You can then update the `UserIP Databases\Searchlist.ini` file to remove any other IP addresses associated with the targeted in-game username.
- A similar method is to monitor the **"Rejoins"** column to detect when a player has disconnected and rejoined your session. This can help you track a player who was previously seen in another session or has returned to yours.
- You can invite them to your private session; in this case, the only IP address from the **connected players list** displayed will be that of your target.
- Analyzing country information can help identify a player if only one person in the session matches that country in the sniffer.  
  If the country isn't obvious, you can try subtly asking them in a casual way — for example: *"This community is so diverse! Where are you from?"*  
  This approach feels natural and may encourage them to share, helping you confirm which IP belongs to them.

---

## Specific to GTA/RDR Online

- You can check a player's country if they have publicly shared it on their Rockstar Games Social Club profile.
  To do so, visit: [https://socialclub.rockstargames.com/member/Player_Username/](https://socialclub.rockstargames.com/member/Player_Username/) and replace `Player_Username` with their actual username.
- You can sort the connected player list by **PPS** (Packets Per Second) or **PPM** (Packets Per Minute), then spectate them using **TV** or lock onto them with the **Orbital Cannon's auto-targeting** feature.  
  If their **PPS** value increases while being spectated or targeted, it confirms which IP belongs to them.  
  The same principle applies if you're simply near them in-game — their PPS value will spike due to increased data exchange.  
  **Note:** This method is not foolproof and requires some experience to interpret the data correctly and use it effectively.
