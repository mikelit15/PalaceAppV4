# Palace V4

V4 lets two to four people play Palace across a local network. Each player sees the table from their own seat. The host deals and keeps track of the pile, so a guest selecting **Place** changes the same game that everyone else is watching.

The opening deal changes with the number of seats. With two players most of the deck remains available to draw. With four players each seat still takes nine cards, leaving only 16 in the middle. A larger table also introduces a choice of playing direction, determined by the face-up cards people choose to save.

![Three-player Palace table with opponents across the top and left, the host's cards at the bottom, and an eight of diamonds on the pile](docs/screenshots/table.png)

*A three-player hand in progress. The draw deck has 24 cards left, and Player 1 is up.*

## Around the table

Under **Play Online**, the host chooses **Host Game** and guests join using the host's LAN IPv4 address. Once everyone is seated, the host starts the game. Each player chooses three of six hand cards to leave face up. On their turn they can place one or more cards of the same rank, or pick up the pile. A two resets the rank, a ten clears the pile, and a seven sets an upper limit of seven for ordinary cards on the next play. The first to empty their hand, face-up cards, and face-down cards wins.

## The first turn and the last cards

The host shuffles a single 52-card deck. Everyone gets three face-down cards and six to sort into a hand of three and a face-up row of three. **Confirm** locks that choice. The host waits for every player, totals the ranks of each face-up row, and gives the first turn to the lowest total. With more than two seats, it compares the opening player's two neighbors to choose the direction of play.

Players can put down matching ranks together and draw back to three while the deck lasts. Four cards of one rank on top of the pile clear it, as does a ten. A player who takes the pile keeps those cards in hand. Once the deck has gone and a hand is empty, the exposed cards come into play. The bottom cards then have to be played blind. An unsuccessful blind play can leave the player holding the pile just as they seemed close to winning.

## Joining a third seat

![V4 guest form filled with a loopback address and sample nickname before joining](docs/screenshots/joining-as-fern.png)

*A guest preparing to join in a same-computer session. On separate computers the address field takes the host's LAN address.*

For a three-person hand, one player selects **Host Game**, then waits while the other two use **Join Game**. A guest supplies a nickname and address. The host sees the incoming seats and can start as soon as one guest is present. Waiting for the third before pressing **Start Game** makes a three-player deal: nine cards per player leave 25 cards in the stock. Each guest keeps the same seat index during the deal, even though opponents appear at different positions relative to each guest's own hand.

At the table, compare the host's view with a guest's after all three players confirm their face-up choices. The same cards are exposed to everyone. A player who drew replacements can inspect the new ranks locally, while the others can follow the size of that hand and the falling stock count. If a guest chooses to leave a three-player game, the remaining two switch to the two-seat layout. A guest leaving the last pair ends the game. That distinction matters when deciding between leaving and requesting another deal at the end of a hand. [Lobby, seating and departure handling](main.py)

## How a move reaches the other seats

The Python host accepts sockets on TCP port `12345`. It sends JSON messages for changes to the shared table, while background threads listen for guest actions. PySide6 renders the Qt lobby, clickable cards, and player-specific table layout. Every copy uses the same local card artwork. In this edition the working menu entry is **Play Online**. **Play** has no handler and **Rules** prints a terminal message. [Application entry point](main.py) · [Card artwork](palaceData/cards) · [Offline game in V2](https://github.com/mikelit15/PalaceAppV2)

## Seats, rematches, and departures

The table has separate layouts for two, three, and four players. Your own cards stay along the bottom, with additional opponents filling the sides. The middle shows the draw count and pile. After a win, **Play Again** counts the players who want another hand before the host deals again.

A guest leaving a larger game triggers a message to the other windows and a layout change for the remaining seats. If one of the last two players leaves, the game closes. The host is also the server, so closing the host ends the shared session. [Lobby, seat layout, and disconnect handlers](main.py)

## Run locally

On Windows with Python 3.11, install `PySide6==6.7.3` and `pyqtdarktheme==2.1.0`, then run `python main.py` from the repository root on each computer. Two copies on one computer can use `127.0.0.1`. [Setup and connection checks](https://github.com/mikelit15/PalaceAppV4/blob/686780de6f98a6b5cbd08232e297cbb7ed5346d2/README.md#run-the-app)
