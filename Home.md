<html><head></head><body><h1>Notch Currency Mod - Complete Wiki</h1>
<p><strong>Version:</strong> 1.0.0<br>
<strong>Minecraft Version:</strong> 1.20.1<br>
<strong>Mod Loader:</strong> Fabric<br>
<strong>Dependencies:</strong> Fabric API, EasyNPC (optional, for shopkeeper NPCs)</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#currency-system">Currency System</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#atm-system">ATM System</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#player-shops">Player Shops</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#auction-house">Auction House</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#player-trading">Player Trading</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#world-events">World Events</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#admin-commands">Admin Commands</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#configuration">Configuration</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#recipes">Recipes</a></li>
<li><a href="https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>Overview</h2>
<p>Notch Currency is a comprehensive economy mod for Minecraft that adds:</p>
<ul>
<li><strong>Physical Currency</strong> - Notch Coins that can be held, stored, and traded</li>
<li><strong>Virtual Balance</strong> - Digital currency stored per-player, accessible via ATMs</li>
<li><strong>Player Shops</strong> - NPC-based storefronts where players can sell items</li>
<li><strong>Auction House</strong> - Server-wide marketplace for buying/selling items</li>
<li><strong>Player Trading</strong> - Secure face-to-face trading between players</li>
<li><strong>World Events</strong> - Balloon crates and Golden Caches that spawn valuable loot</li>
</ul>
<hr>
<h2>Getting Started</h2>
<h3>First Steps</h3>
<ol>
<li>
<p><strong>Obtain Coins</strong> - Coins can be found by:</p>
<ul>
<li>Killing bosses (Ender Dragon, Wither, Elder Guardian)</li>
<li>Popping balloon crates that spawn daily</li>
<li>Finding Golden Caches in the world</li>
<li>Trading with other players</li>
<li>Selling items in the Auction House</li>
</ul>
</li>
<li>
<p><strong>Deposit Coins</strong> - Use an ATM to convert physical coins to virtual balance</p>
<ul>
<li>Craft an ATM or find one placed by admins</li>
<li>Right-click to open</li>
<li>Place coins in the deposit slot</li>
<li>Your balance is now digital and safe!</li>
</ul>
</li>
<li>
<p><strong>Start Selling</strong> - Create a player shop:</p>
<ul>
<li>Craft a Merchant License</li>
<li>Spawn or find an EasyNPC villager</li>
<li>Right-click the NPC with the license to claim it</li>
<li>Stock your shop and start earning!</li>
</ul>
</li>
</ol>
<hr>
<h2>Currency System</h2>
<h3>Notch Coins</h3>
<p>The primary currency of the mod. Notch Coins exist in two forms:</p>

Type | Description
-- | --
Physical Coins | Item in your inventory, can be dropped, stored in chests, traded
Virtual Balance | Stored digitally per-player, used for purchases, shown in HUD


<hr>
<h2>Recipes</h2>
<h3>ATM</h3>
<pre><code>┌───┬───┬───┐
│ I │ I │ I │
├───┼───┼───┤
│ I │ E │ I │
├───┼───┼───┤
│ I │ G │ I │
└───┴───┴───┘
I = Iron Ingot
E = Emerald  
G = Gold Block
</code></pre>
<h3>Merchant License</h3>
<pre><code>┌───┬───┬───┐
│ P │ P │ P │
├───┼───┼───┤
│ P │ E │ P │
├───┼───┼───┤
│ P │ G │ P │
└───┴───┴───┘
P = Paper
E = Emerald
G = Gold Ingot
</code></pre>
<h3>Shopkeeper Spawn Egg</h3>
<pre><code>┌───┬───┬───┐
│   │ I │   │
├───┼───┼───┤
│   │ N │   │
├───┼───┼───┤
│   │ B │   │
└───┴───┴───┘
I = Iron Ingot
N = Notch Coin
B = Glass Bottle
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Common Issues</h3>
<h4>"My shopkeeper NPC disappeared but my shop still exists"</h4>
<ol>
<li>Use <code>/shop admin list</code> to find your shop ID</li>
<li>Spawn or find a new EasyNPC</li>
<li>Use <code>/shop linknpc &lt;shopId&gt;</code> while looking at the NPC</li>
<li>Shop is now linked to the new NPC</li>
</ol>
<h4>"My NPC link broke after server restart"</h4>
<p>This was a known bug that has been fixed. If it happens:</p>
<ol>
<li>Run <code>/shop admin list</code> to see affected shops (shows "No NPC")</li>
<li>Re-link NPCs using <code>/shop linknpc &lt;id&gt;</code></li>
</ol>
<h4>"Balloons aren't despawning"</h4>
<p>Balloons use world time for despawn (5 minutes). If chunks are unloaded, they still despawn correctly when reloaded.</p>
<h4>"I can't withdraw from ATM"</h4>
<p>Make sure you have balance to withdraw. The ATM gives physical coin items, so you need inventory space.</p>
<h4>"Shop shows wrong stock"</h4>
<p>Stock is tracked per-listing. Each listing has 3 item slots that are independent. Make sure you're looking at the correct listing row.</p>
<h3>Getting Help</h3>
<ul>
<li>Check server logs for <code>[NotchCurrency]</code> messages</li>
<li>Use <code>/shop admin info &lt;id&gt;</code> for detailed shop diagnostics</li>
<li>Balloon debug messages appear in console every 30 seconds</li>
</ul>
<hr>
<h2>Credits</h2>
<p><strong>Notch Currency</strong> by FugginBeenus</p>
<p>Built with:</p>
<ul>
<li>Fabric API</li>
<li>EasyNPC (optional dependency)</li>
</ul>
<hr>
<h2>Changelog</h2>
<h3>Version 1.0.0</h3>
<ul>
<li>Initial release</li>
<li>Currency system with physical coins and virtual balance</li>
<li>ATM for deposits/withdrawals</li>
<li>Player shops with NPC shopkeepers</li>
<li>Auction House with categories and bidding</li>
<li>Player-to-player trading</li>
<li>Balloon crates and Golden Caches</li>
<li>Boss loot integration</li>
<li>Comprehensive admin tools</li>
</ul></body></html># Notch Currency Mod - Complete Wiki

**Version:** 1.0.0  
**Minecraft Version:** 1.20.1  
**Mod Loader:** Fabric  
**Dependencies:** Fabric API, EasyNPC (optional, for shopkeeper NPCs)

---

## Table of Contents

1. [[Overview](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#overview)](#overview)
2. [[Getting Started](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#getting-started)](#getting-started)
3. [[Currency System](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#currency-system)](#currency-system)
4. [[ATM System](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#atm-system)](#atm-system)
5. [[Player Shops](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#player-shops)](#player-shops)
6. [[Auction House](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#auction-house)](#auction-house)
7. [[Player Trading](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#player-trading)](#player-trading)
8. [[World Events](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#world-events)](#world-events)
9. [[Admin Commands](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#admin-commands)](#admin-commands)
10. [[Configuration](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#configuration)](#configuration)
11. [[Recipes](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#recipes)](#recipes)
12. [[Troubleshooting](https://claude.ai/chat/1eb6ecb1-9110-4bde-9581-a475162b0c15#troubleshooting)](#troubleshooting)

---

## Overview

Notch Currency is a comprehensive economy mod for Minecraft that adds:

- **Physical Currency** - Notch Coins that can be held, stored, and traded
- **Virtual Balance** - Digital currency stored per-player, accessible via ATMs
- **Player Shops** - NPC-based storefronts where players can sell items
- **Auction House** - Server-wide marketplace for buying/selling items
- **Player Trading** - Secure face-to-face trading between players
- **World Events** - Balloon crates and Golden Caches that spawn valuable loot

---

## Getting Started

### First Steps

1. **Obtain Coins** - Coins can be found by:
   - Killing bosses (Ender Dragon, Wither, Elder Guardian)
   - Popping balloon crates that spawn daily
   - Finding Golden Caches in the world
   - Trading with other players
   - Selling items in the Auction House

2. **Deposit Coins** - Use an ATM to convert physical coins to virtual balance
   - Craft an ATM or find one placed by admins
   - Right-click to open
   - Place coins in the deposit slot
   - Your balance is now digital and safe!

3. **Start Selling** - Create a player shop:
   - Craft a Merchant License
   - Spawn or find an EasyNPC villager
   - Right-click the NPC with the license to claim it
   - Stock your shop and start earning!

---

## Currency System

### Notch Coins

The primary currency of the mod. Notch Coins exist in two forms:

| Type | Description |
|------|-------------|
| **Physical Coins** | Item in your inventory, can be dropped, stored in chests, traded |
| **Virtual Balance** | Stored digitally per-player, used for purchases, shown in HUD |

### Balance Commands

| Command | Description |
|---------|-------------|
| `/balance` or `/bal` | View your current virtual balance |
| `/pay <player> <amount>` | Send coins to another player |

### Converting Between Forms

- **Physical → Virtual**: Deposit coins at an ATM
- **Virtual → Physical**: Withdraw coins from an ATM

---

## ATM System

ATMs allow players to manage their virtual balance.

### Crafting

```
┌───┬───┬───┐
│ I │ I │ I │
├───┼───┼───┤
│ I │ E │ I │
├───┼───┼───┤
│ I │ G │ I │
└───┴───┴───┘
I = Iron Ingot
E = Emerald
G = Gold Block
```

### Using the ATM

1. **Right-click** the ATM block to open the interface
2. **Deposit**: Place Notch Coins in the deposit slot → Click deposit button
3. **Withdraw**: Enter amount → Click withdraw button → Receive physical coins
4. Your balance is displayed in the interface and on the HUD

### Features

- Deposits are instant and safe
- Withdrawals give physical coin items
- Balance persists through death and server restarts
- HUD display shows current balance (can be toggled)

---

## Player Shops

Player shops allow you to set up NPC-based storefronts to sell items to other players.

### Requirements

- **EasyNPC mod** (optional but recommended for full functionality)
- **Merchant License** (crafted item)
- **Shopkeeper Spawn Egg** (optional, to spawn your own NPC)

### Creating a Shop

#### Method 1: Claim an Existing NPC

1. Craft a **Merchant License**
2. Find any EasyNPC villager/humanoid
3. **Right-click** the NPC with the license
4. The NPC is now YOUR shopkeeper!
5. Particles and sounds confirm the claim

#### Method 2: Spawn Your Own NPC

1. Craft a **Shopkeeper Spawn Egg**
2. Use it to spawn a humanoid NPC
3. The NPC is automatically linked to a new shop for you

### Managing Your Shop

**As the owner**, right-click your shopkeeper to open the **Management GUI**:

#### Stocking Items

1. Open management GUI
2. Place items in the **Item Stock** slots (3 slots per listing)
3. Enter a **price** in the price field
4. Items are now listed for sale!

#### Pricing System

- Each listing has 3 item slots that work **additively**
- Price is for the TOTAL of all items in those slots
- Example: 1 Diamond + 1 Emerald = 100 coins (sold together as a bundle)

#### Withdrawing Earnings

- Coins from sales go to your **Shop Balance** (shown in GUI)
- Click the **withdrawal button** to transfer to your virtual balance
- Barter items (if customers paid with items) are also withdrawable

### Shop Commands

| Command | Description |
|---------|-------------|
| `/shop create <name>` | Create a new shop |
| `/shop list` | List all your shops |
| `/shop open <id>` | Open shop management GUI |
| `/shop browse` | List all open shops on server |
| `/shop visit <id>` | Browse another player's shop |
| `/shop toggle <id>` | Open/close your shop |
| `/shop delete <id>` | Delete your shop (returns items) |
| `/shop claim <id>` | Claim items from destroyed shopkeeper |

### Customizing Your Shopkeeper

Right-click your shopkeeper and access the **Settings** button to customize:

#### Look Tab
- Choose from **12 preset skins** (villager-themed)
- Enter a **custom skin URL** (direct PNG link)
- Fetch a **player's skin** by username
- **Live preview** shows changes before applying

#### Name Tab
- Set **NPC display name** (shown above head)
- Set **Shop name** (shown in listings)

#### Dialog Tab
- Set greeting messages (one per line)
- When customers interact, a **random line** is displayed
- Great for roleplay and personality!

### Shop Features

- **Offline Sales**: Your shop works even when you're offline
- **Stock Tracking**: Shows when items are low or out of stock
- **Sound Effects**: Purchase sounds, low stock warnings
- **NPC AI**: Shopkeepers look at nearby players

### What Happens When Your Shopkeeper Dies?

If your NPC shopkeeper is killed:

1. All stock items are stored safely
2. Your pending balance is preserved
3. Use `/shop claim <id>` to recover everything
4. You can link a new NPC to the same shop

---

## Auction House

A server-wide marketplace for buying and selling items.

### Opening the Auction House

| Command | Description |
|---------|-------------|
| `/ah` | Open the Auction House GUI |
| `/ah browse` | List all active auctions (text) |

### Listing Items

1. Hold the item you want to sell
2. Run `/ah list <price>` - Creates a buy-now listing
3. Run `/ah list <price> <days>` - Creates a timed auction (1-7 days)
4. Item is removed from inventory and listed

**Or use the GUI:**
1. Open `/ah`
2. Click the **list item** button
3. Place item and set price

### Buying Items

**GUI Method:**
1. Open `/ah`
2. Browse listings by category
3. Click an item to purchase
4. Coins are deducted, item goes to inventory

**Command Method:**
- `/ah buy <listing-id>` - Instant purchase

### Bidding (Timed Auctions)

- `/ah bid <listing-id> <amount>` - Place a bid
- Bid amount is **reserved** (deducted immediately)
- If outbid, your coins are **refunded**
- Winner receives item when auction ends

### Claiming Winnings

If you win an auction or sell an item:
- `/ah claim` - Shows all pending claims
- `/ah claim <id>` - Claim specific item/coins
- Coins go to your virtual balance
- Items go to your inventory

### Categories

The Auction House organizes items into categories:
- Weapons
- Tools
- Armor
- Food
- Building Blocks
- Redstone
- Miscellaneous

### Fees & Taxes

Configurable by server admins:
- **Listing Fee**: Flat fee to create a listing (default: 0)
- **Sale Tax**: Percentage taken from successful sales (default: 0%)

---

## Player Trading

Secure face-to-face trading between two players.

### Starting a Trade

1. `/trade <playername>` - Send trade request
2. Target player sees clickable **[ACCEPT]** / **[DECLINE]** buttons
3. Both players must be within **10 blocks**

### Trade Interface

Once accepted, both players see a trade window:

| Your Offer | Their Offer |
|------------|-------------|
| Your items | Their items |
| Your coins | Their coins |

### Making an Offer

1. Place items in your offer slots
2. Enter coin amount to offer
3. Click **Ready** when satisfied
4. Both players must click Ready to complete

### Trade Rules

- **5 minute timeout** - Trade auto-cancels if inactive
- **Distance limit** - Moving 10+ blocks apart cancels trade
- **Verification** - Both parties must confirm
- **Safe exchange** - Items/coins swap atomically
- **Cancel anytime** - Press ESC or close window

### Commands

| Command | Description |
|---------|-------------|
| `/trade <player>` | Invite player to trade |
| `/trade accept <player>` | Accept trade invitation |
| `/trade decline <player>` | Decline trade invitation |

---

## World Events

### Balloon Crates

Floating balloon crates spawn daily in a configured area.

#### How They Work

1. Balloons spawn at dawn (configurable)
2. They float and bob in the air with particles
3. **Attack them** (melee or ranged) to pop!
4. Loot rains down when popped
5. Balloons despawn after **5 minutes** if not popped

#### Balloon Loot

| Item | Weight | Amount |
|------|--------|--------|
| Notch Coins | 6 | 10-45 |
| Nothing | 7 | - |
| Emeralds | 2 | 1-3 |
| Gold Ingots | 2 | 1-5 |

#### Admin Commands

| Command | Description |
|---------|-------------|
| `/balloon spawn` | Spawn balloon at your location |
| `/balloon spawn <x> <y> <z>` | Spawn at coordinates |
| `/balloon setArea <x> <y> <z> <radius>` | Set spawn area |
| `/balloon setYRange <min> <max>` | Set altitude range |
| `/balloon setCount <n>` | Balloons per day |
| `/balloon announce on/off` | Toggle spawn announcements |

### Golden Caches

Rare treasure blocks that spawn in the world.

#### Features

- **Glowing** block (light level 12)
- Contains **valuable loot**
- Spawns rarely based on config
- Announced server-wide when spawned

#### Golden Cache Loot

| Item | Rolls | Amount |
|------|-------|--------|
| Notch Coins | 2-3 | 64 each |
| Notch Coins (bonus) | 1-2 | 16-64 |
| Diamonds | 3 | 2-6 |
| Emeralds | 3 | 4-12 |
| Netherite Ingot | rare | 1-2 |
| Enchanted Golden Apple | rare | 1 |

#### Admin Commands

| Command | Description |
|---------|-------------|
| `/cache spawn <radius>` | Spawn near you within radius |
| `/cache spawn_at <x> <y> <z>` | Spawn at exact location |
| `/cache announce <true/false>` | Toggle announcements |

### Boss Loot

Bosses drop Notch Coins when killed:

| Boss | Coin Drop |
|------|-----------|
| Ender Dragon | Configurable |
| Wither | Configurable |
| Elder Guardian | Configurable |

---

## Admin Commands

All admin commands require **permission level 2** (op).

### Currency Administration

| Command | Description |
|---------|-------------|
| `/givnotches <amount>` | Give yourself Notch Coins |

### Shop Administration

| Command | Description |
|---------|-------------|
| `/shop admin list` | List ALL shops on server |
| `/shop admin info <id>` | Detailed shop information |
| `/shop admin delete <id>` | Force delete any shop |
| `/shop admin transfer <id> <player>` | Transfer shop ownership |
| `/shop admin cleanup` | Clean up orphaned NPC links |
| `/shop linknpc <shopId>` | Link looked-at NPC to shop |

### Shop Admin Info Shows

- Shop name and ID
- Owner name and UUID
- Open/closed status
- Linked NPC status
- Number of listings
- Pending balance
- Total revenue
- Total transactions

---

## Configuration

Configuration file: `config/notchcurrency.json`

### Balloon Settings

```json
{
  "balloon": {
    "centerX": 0,
    "centerY": 80,
    "centerZ": 0,
    "radius": 25,
    "minY": 110,
    "maxY": 150,
    "perDay": 3,
    "announce": true,
    "windowStart": 1000,
    "windowEnd": 2000
  }
}
```

| Setting | Description |
|---------|-------------|
| `centerX/Y/Z` | Center of spawn area |
| `radius` | Horizontal spawn radius |
| `minY/maxY` | Altitude range for spawning |
| `perDay` | Number of balloons per day |
| `announce` | Broadcast when balloons spawn |
| `windowStart/End` | Time of day (ticks) for spawning |

### Golden Cache Settings

```json
{
  "cache": {
    "announce": true,
    "cooldownMinutes": 60,
    "currencyStacksMin": 1,
    "currencyStacksMax": 3,
    "currencyPerStackMin": 100,
    "currencyPerStackMax": 250
  }
}
```

### Auction Settings

```json
{
  "auctionListingFeeFlat": 0,
  "auctionSaleTaxPercent": 0
}
```

| Setting | Description |
|---------|-------------|
| `auctionListingFeeFlat` | Flat fee to create listing |
| `auctionSaleTaxPercent` | Percentage tax on sales (0-100) |

---

## Recipes

### ATM

```
┌───┬───┬───┐
│ I │ I │ I │
├───┼───┼───┤
│ I │ E │ I │
├───┼───┼───┤
│ I │ G │ I │
└───┴───┴───┘
I = Iron Ingot
E = Emerald  
G = Gold Block
```

### Merchant License

```
┌───┬───┬───┐
│ P │ P │ P │
├───┼───┼───┤
│ P │ E │ P │
├───┼───┼───┤
│ P │ G │ P │
└───┴───┴───┘
P = Paper
E = Emerald
G = Gold Ingot
```

### Shopkeeper Spawn Egg

```
┌───┬───┬───┐
│   │ I │   │
├───┼───┼───┤
│   │ N │   │
├───┼───┼───┤
│   │ B │   │
└───┴───┴───┘
I = Iron Ingot
N = Notch Coin
B = Glass Bottle
```

---

## Troubleshooting

### Common Issues

#### "My shopkeeper NPC disappeared but my shop still exists"

1. Use `/shop admin list` to find your shop ID
2. Spawn or find a new EasyNPC
3. Use `/shop linknpc <shopId>` while looking at the NPC
4. Shop is now linked to the new NPC

#### "My NPC link broke after server restart"

This was a known bug that has been fixed. If it happens:
1. Run `/shop admin list` to see affected shops (shows "No NPC")
2. Re-link NPCs using `/shop linknpc <id>`

#### "Balloons aren't despawning"

Balloons use world time for despawn (5 minutes). If chunks are unloaded, they still despawn correctly when reloaded.

#### "I can't withdraw from ATM"

Make sure you have balance to withdraw. The ATM gives physical coin items, so you need inventory space.

#### "Shop shows wrong stock"

Stock is tracked per-listing. Each listing has 3 item slots that are independent. Make sure you're looking at the correct listing row.

### Getting Help

- Check server logs for `[NotchCurrency]` messages
- Use `/shop admin info <id>` for detailed shop diagnostics
- Balloon debug messages appear in console every 30 seconds

---

## Credits

**Notch Currency** by FugginBeenus

Built with:
- Fabric API
- EasyNPC (optional dependency)

---

## Changelog

### Version 1.0.0
- Initial release
- Currency system with physical coins and virtual balance
- ATM for deposits/withdrawals
- Player shops with NPC shopkeepers
- Auction House with categories and bidding
- Player-to-player trading
- Balloon crates and Golden Caches
- Boss loot integration
- Comprehensive admin tools