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
