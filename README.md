# Palace V4

V4 lets two to four people play Palace across a local network. Each player sees the table from their own seat. The host deals and keeps track of the pile, so a guest selecting **Place** changes the same game that everyone else is watching.

![Three-player Palace table with opponents across the top and left, the host's cards at the bottom, and an eight of diamonds on the pile](docs/screenshots/table.png)

*A three-player hand in progress. The draw deck has 24 cards left, and Player 1 is up.*

## Around the table

Under **Play Online**, the host chooses **Host Game** and guests join using the host's LAN IPv4 address. Once everyone is seated, the host starts the game. Each player chooses three of six hand cards to leave face up. On their turn they can place one or more cards of the same rank, or pick up the pile. A two resets the rank, a ten clears the pile, and a seven sets an upper limit of seven for ordinary cards on the next play. The first to empty their hand, face-up cards, and face-down cards wins.

## How a move reaches the other seats

The Python host accepts sockets on TCP port `12345`. It sends JSON messages for changes to the shared table, while background threads listen for guest actions. PySide6 renders the Qt lobby, clickable cards, and player-specific table layout. Every copy uses the same local card artwork. In this edition the working menu entry is **Play Online**. **Play** has no handler and **Rules** prints a terminal message. [Application entry point](main.py) · [Card artwork](palaceData/cards) · [Offline game in V2](https://github.com/mikelit15/PalaceAppV2)

## Run locally

On Windows with Python 3.11, install `PySide6==6.7.3` and `pyqtdarktheme==2.1.0`, then run `python main.py` from the repository root on each computer. Two copies on one computer can use `127.0.0.1`. [Setup and connection checks](https://github.com/mikelit15/PalaceAppV4/blob/686780de6f98a6b5cbd08232e297cbb7ed5346d2/README.md#run-the-app)
