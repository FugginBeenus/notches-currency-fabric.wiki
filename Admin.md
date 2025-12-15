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
