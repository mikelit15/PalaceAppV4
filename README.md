# Palace V4

Host a table of Palace for two to four people on a local network. Each player runs the Windows desktop app and sees their own hand. The host deals the cards and sends turn and pile updates to the other windows.

![Three-player Palace table with opponents across the top and left, the host's cards at the bottom, and an eight of diamonds on the pile](docs/screenshots/table.png)

*A three-player hand in progress. The draw deck has 24 cards left, and Player 1 is up.*

## Run the app

Each player needs Python 3.11 for Windows and a copy of this repository. From its root, run these commands in PowerShell.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install PySide6==6.7.3 pyqtdarktheme==2.1.0
.\.venv\Scripts\python.exe main.py
```

The menu opens with **Play Online**. Use that button to reach the host and join screens. The separate **Play** button has no action in [main.py](main.py), and **Rules** only prints a message to the terminal. The offline computer opponents are in [Palace V2](https://github.com/mikelit15/PalaceAppV2).

## Host a hand

1. Choose **Play Online**, then **Host Game**. The lobby listens on TCP port `12345`. Enter a nickname if you want one.
2. Give the other players the host computer's LAN IPv4 address. Each guest chooses **Play Online**, then **Join Game**, enters the host address and a nickname, and clicks **Join Lobby**. To try both roles on one computer, open another copy and use `127.0.0.1`.
3. Wait until everyone is in the lobby before clicking **Start Game**. The player count includes the host. You can start with two players and seat up to four.
4. Everyone selects three of their six hand cards and clicks **Confirm**. Those cards stay face up on the table. Once everyone confirms, the center of the table shows whose turn it is.

On your turn, select a card, then click **Place**. You can play several cards of the same rank together. A two resets the rank and a ten clears the pile. After a seven, the next player can go low. Use **Pick Up Pile** when you cannot play. The first player to use up their hand, face-up cards, and face-down cards wins.

If a guest cannot join, check that the host has opened **Host Game**, that TCP port `12345` is free on that computer, and that its firewall allows the connection from the local network. For missing artwork, launch from the repository root so Qt can load the [card images](palaceData/cards).
