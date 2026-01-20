# EvenMoreFish Server Configuration

Welcome to our community-driven fishing configuration! This repository contains all the custom fish, baits, competitions, and rarities for our server's fishing system.

## Get Creative!

We want YOUR ideas! Whether it's a mythical sea creature, a funny item disguised as a fish, or an innovative bait combination - if you can imagine it, you can add it.

## How to Contribute

**Important: ONE addition per Pull Request!**

This keeps things organized and makes it easier to review and discuss each idea individually.

### What You Can Add

- **New Fish** - The main attraction! Add unique catches to any rarity tier
- **Baits** - Create special lures that attract specific fish or rarities
- **Competitions** - Design fishing tournaments with unique rules and rewards
- **Configuration Ideas** - Suggest improvements to existing settings

### Contribution Process

1. **Fork** this repository
2. **Create a new branch** for your addition (e.g., `add-rainbow-squid`)
3. **Add your creation** to the appropriate folder
4. **Submit a Pull Request** with a clear description of your idea
5. **Discuss and refine** with the community

## Adding New Fish

Fish are organized by rarity in the `rarities/` folder:
- `Junk.yml` - Common trash items
- `Common.yml` - Regular catches
- `Rare.yml` - Uncommon finds
- `Epic.yml` - Impressive catches
- `Legendary.yml` - Ultra-rare treasures
- `Mythical.yml` - The rarest of the rare

### Fish Customization Options

#### 1. **Standard Minecraft Materials**

Use any Minecraft item as your fish:

```yaml
Starfish:
  item:
    material: NETHER_STAR

Shiny Pickle:
  item:
    material: SEA_PICKLE
    glowing: true

Breaded Fish Fillet:
  item:
    material: BREAD
```

**Popular materials for aquatic themes:**
- `TROPICAL_FISH`, `SALMON`, `COD`, `PUFFERFISH`
- `NAUTILUS_SHELL`, `HEART_OF_THE_SEA`, `PRISMARINE_SHARD`
- `SEA_PICKLE`, `KELP`, `SEAGRASS`
- `TROPICAL_FISH_BUCKET`, `AXOLOTL_BUCKET`
- `GLOW_INK_SAC`, `INK_SAC`
- `TRIDENT`, `CONDUIT`
- `TURTLE_EGG`, `TURTLE_HELMET`
- Any other Minecraft item! (Get creative: `SPONGE`, `NETHER_STAR`, `FEATHER`, etc.)

[Full Material List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

#### 2. **Custom Player Heads**

The most visually impressive option! Use custom textured heads from minecraft-heads.com:

```yaml
Blue Axolotl:
  item:
    head-64: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNzU5NTgxOTM1OWM3ZWQ5ZTk3OWJkNTNhNDliMjg2MTYyMDIzMmQ2YTg3ZWVkNzA2ODdjY2QwYmYwZDNjZThmMyJ9fX0=
```

**How to get custom heads:**

1. Browse [minecraft-heads.com](https://minecraft-heads.com/) (591+ fish designs!)
2. Search categories: Fish, Animals, Decoration, Food & Drinks, Alphabet, Blocks, etc.
3. Find your perfect head design
4. Click "Value" to get the base64 texture code
5. Copy the long string and paste it as `head-64` in your fish config

**Alternative head sources:**
- [SkinMC Heads Database](https://skinmc.net/heads)
- [Head Database Plugin](https://www.spigotmc.org/resources/head-database.14280/)
- [MinecraftHeads Archive](https://minecraft-heads.com/wiki/heads/heads-categories)

**Special head options:**
```yaml
Player Head:
  item:
    own-head: true  # Uses the player's own head who caught it!
    glowing: true

Anemone:
  item:
    multiple-head-64:  # Randomly picks from multiple designs!
      - eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
      - eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...
```

#### 3. **Custom Model Data**

If your server has custom resource packs:

```yaml
Flower Fish:
  item:
    material: OXEYE_DAISY
    custom-model-data: 1020304
```

### Additional Fish Properties

Make your fish unique with these features:

```yaml
Rainbow Trout:
  item:
    material: SALMON
    displayname: '&#ff5555R&#ff7436a&#ff9317i&#ffb208n&#ffd127b&#fff046o&#e0ff55w'
    glowing: true  # Adds enchantment glint
    lore:
      - '&7&oA magnificent rainbow-colored fish'
      - '&6&oShimmers with all colors of the spectrum'

  # Potion effects when caught (EFFECT:STRENGTH:DURATION)
  effect: WATER_BREATHING:2:30

  # Custom size range
  size:
    minSize: 50
    maxSize: 150

  # Only catchable in specific biomes
  requirements:
    biome:
      - RIVER
      - OCEAN
      - COLD_OCEAN

  # Special events when eaten/used
  eat-event:
    - MONEY:100
  interact-event:
    - HEALTH:5
```

## Adding Baits

Create baits in the `baits/` folder. Baits can attract specific fish or entire rarities:

```yaml
id: shinyLure
format: <yellow>{name}</yellow>
can-be-caught: true
catch-weight: 50
max-baits: 10

item:
  material: NAUTILUS_SHELL
  displayname: "<gold>Shiny Lure"
  lore:
    - "<gray>Attracts legendary fish!"

# Attract specific fish
fish:
  Legendary:
    - "Wumpus"
    - "Golden Frog"

# Or entire rarities
rarities:
  - "Epic"
  - "Legendary"
```

## Adding Competitions

Create competition configs in the `competitions/` folder. Check existing examples for formatting!

## Configuration Documentation

Full plugin documentation: [EvenMoreFish Docs](https://evenmorefish.github.io/EvenMoreFish/)

## Inspiration & Ideas

**Themed Collections:**
- Mythological sea creatures (Kraken, Leviathan, Mermaids)
- Real rare fish species (Coelacanth, Goblin Shark, Barreleye)
- Pop culture references (Nemo, Dory, Spongebob characters)
- Seasonal fish (Holiday-themed catches)
- Biome-specific fish (Desert fish, Mountain fish, Nether fish!)
- Treasure items (Sunken coins, Ancient relics, Messages in bottles)

**Creative Material Uses:**
- `CLOCK` - Timekeeper Fish (freezes time when caught?)
- `COMPASS` - Navigator Fish (points to treasure?)
- `DIAMOND` - Crystal Fish
- `EMERALD` - Jade Fish
- `GHAST_TEAR` - Ghost Fish
- `PHANTOM_MEMBRANE` - Phantom Ray
- `RABBIT_FOOT` - Lucky Fish (grants luck effect?)

**Pro Tips:**
- Use `glowing: true` to make rare fish stand out
- Gradient color codes (`&#rrggbb`) create beautiful names
- Multiple heads create variety (same fish, different colors!)
- Special effects and events make fish interactive
- Biome requirements add exploration incentive
- Custom sizes can tell stories (tiny shrimp vs. massive whales)

## Need Help?

- Check the [example files](./rarities/_example.yml) in each folder
- Review existing fish for configuration examples
- Ask questions in your Pull Request - we're here to help!
- Read the [official plugin docs](https://evenmorefish.github.io/EvenMoreFish/)

---

**Ready to add something awesome? Create your fish and submit a PR!**
