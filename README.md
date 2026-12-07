# LPG dealer games

Two browser games about being a Premier LPG Dealer. Each one is a single HTML file: open it in any browser, no install needed.

## 🚚 LPG Lorry Rush (`lpg-lorry-rush/index.html`)
A driving game. You are the **green** company's lorry, racing **blue**, **yellow** and **red** rival lorries around town for 3 minutes. All four companies start with **RM10,000**.

- Customers post requests (💬). Drive to their door before the rivals get there.
- When you arrive, pick an offer within 5 seconds: **Standard price**, **Discount**, or **Trade marketing** (free safety check, promo banner and loyalty card, which keeps the customer loyal).
- Every order has a quantity (for example 4×C50). You need at least that many on board to make the sale.
- Bubbles: **YOUR ORDER** (green) = your own customer needs gas, deliver before the timer runs out · **NEW** (white) = customer with no supplier · **GRAB IT!** (orange) = customer unhappy with their supplier, anyone can win them. If you're late with YOUR ORDER, it turns into GRAB IT!
- The **My Customers' Orders** bar lists your waiting orders with time left and whether you have the stock. Tap one to drive there.
- Your lorry holds 50 cylinders. When you run low, park at the LPG terminal and buy more with your cash. Rival lorries buy there with their own cash too.
- The **My Lorry** bar shows your current cash and stock. The team bar shows every company's cash, customers and stock.
- Cylinder colours: **C14** green (subsidised, households only), **C14C** purple, **C50** white, **F14** silver.
- Final score = cash + stock left on the lorry (at terminal price) + RM100 per customer.
- Sound: a cash-register ching on every sale, coin jackpot on new deals, engine noise, and background music that speeds up in the last 30 seconds. Press M or 🔊 to mute.
- Controls: arrow keys / WASD, tap the map to auto-drive, keys 1–3 to choose offers.
- Mobile friendly: phones held upright get a tall town map, phones held sideways get the info on the left and the map on the right. The whole map always fits the screen, and the offer panel slides up from the bottom. Drive by tapping the map.

## ⛽ LPG Dealer Wars (`lpg-dealer-wars/index.html`)
A turn-based strategy game: a 30-day campaign with truck capacity, upgrades, events and a subsidised-C14 compliance mechanic.

## Customers and products
| Customer | Products |
|---|---|
| 🏠 Household | C14 (subsidised) |
| 🍜 Restaurant | C14C, C50 |
| ☕ Lobby / Café | C14C |
| 🏨 Hotel | C50, C14C (Dealer Wars also uses Bulk LPG) |
| 🏬 Hospitality Mall | C50, C14C (Dealer Wars also uses Bulk LPG) |
| 🏭 Manufacturing | F14, C50 (Dealer Wars also uses Bulk LPG) |

Prices and numbers in the games are simplified for play and are not real prices.

## ✖️ Times Table Quest (`times-tables/index.html`)
A times tables game for children, covering 2× to 12×, in a blocky world.

- Pick a player name (several children can share one device; scores are saved per name in the browser).
- Every table card on the home page plays a looping sneak peek of its game and lists the table's 12 answers (×7: 7, 14, 21 … 84). Every game lasts 70 seconds.
- Pick a table. First the **Learn** page: all 12 facts, a memory tip, a block picture of each fact (7 × 8 = 7 rows of 8 blocks), "Hide answers" to test yourself, and "Read it to me".
- Then play that table's game against the clock. Each table has its own game:

| Table | Game | Time | How to play |
|---|---|---|---|
| 2, 8 | Block Jump | 70s | Jump and bump the block with the right answer |
| 3, 9 | Gem Mine | 70s | Tap the stone with the right answer |
| 4, 11 | Jelly Defence | 70s | Tap the jelly cube with the right answer before it reaches your house |
| 5, 10 | Tower Climb | 70s | Tap the answers in order (5, 10, 15...) to build a tower |
| 6, 12 | Lava Bridge | 70s | Pick the right block to build a bridge over lava |
| 7 | Sky Catch | 70s | Move the cart to catch the falling right answer |
| 2–12 | Mixed challenge | 70s | A random game with all tables mixed |

- Wrong answers show the correct fact, come back again later in the round, and are listed under "Practise these" at the end.
- Music and sound: every game has its own background tune (it speeds up in the last 10 seconds) and its own sound effects: coin bumps in Block Jump, pickaxe clinks in Gem Mine, splats and boings in Jelly Defence, a rising scale as the tower grows, wood thunks and lava sizzles on the bridge, and a bell when the cart catches. Each correct answer plays a different sound from that game's own set, pitched a little higher as the streak grows, with a cheer at 3, 5, 8, 10, 15 and 20 in a row. A calm tune plays on the menus. Music and sounds can be turned off separately.
- Screen size: during a game the play area fills the whole screen (iPad Pro 11", tablets and phones, upright or sideways). A Full screen button hides the browser bars where the browser allows it.
- Top 5 scores with names for every table, and 1 to 3 stars.
- **Power board** on the home page: each player's power is their own best score on every table added up, so beating your own best on any table raises it. Levels: Wood (0), Stone (20), Iron (60), Gold (120), Diamond (180), Legend (250). The results screen shows the power gained and any level-up.
