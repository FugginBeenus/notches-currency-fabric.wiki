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