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