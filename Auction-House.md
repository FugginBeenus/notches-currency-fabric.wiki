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