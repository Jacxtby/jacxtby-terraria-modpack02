
```text
      ██╗ █████╗  ██████╗██╗  ██╗████████╗██████╗ ██╗   ██╗
      ██║██╔══██╗██╔════╝╚██╗██╔╝╚══██╔══╝██╔══██╗╚██╗ ██╔╝
      ██║███████║██║      ╚███╔╝    ██║   ██████╔╝ ╚████╔╝ 
 ██   ██║██╔══██║██║      ██╔██╗    ██║   ██╔══██╗  ╚██╔╝  
 ╚█████╔╝██║  ██║╚██████╗██╔╝ ██╗   ██║   ██████╔╝   ██║   
  ╚════╝ ╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝   ╚═╝   ╚═════╝    ╚═╝   
```

# Terraria Modding Setup Guide

Created by **Jacxtby** — Step-by-step installation, backup, and mod list guide for modded Terraria (tModLoader — Calamity + Fargo's Souls + Thorium + Remnants + QoL & Content mods).

---

## 1. Base Game Preparation

1. **Install** Game version **`1.4.6.1` a tModLoader version`2026.9.3.1`)**.
2. **Turn OFF** Automatic Updates:
   - Navigate to `C:\Program Files (x86)\Steam\steamapps\`
   - Right-click `appmanifest_105600.acf` > **Properties** > Check **Read-only** > **Apply** > **OK**.
   - Right-click `appmanifest_1281930.acf` > **Properties** > Check **Read-only** > **Apply** > **OK**.
3. **Create** User data directory in `Documents`:
   - Launch the game once, then exit to generate the default save folder.

---

## 2. Folder Structure & Backups

### 2.1 Create `BACKUP` Folder Structure
Create the following directory tree:
```text
BACKUP/
└── TERRARIA BACKUP/
    ├── STEAM/
    ├── DOCS/
    └── MODS/
```

### 2.2 Backup Vanilla Files & Workshop Content
- **Copy** your clean Game directory -> `BACKUP\TERRARIA BACKUP\STEAM`
- **Copy** your User data directory (`Documents\My Games\Terraria`) -> `BACKUP\TERRARIA BACKUP\DOCS`
- **Copy** the `1281930` folder from `C:\Program Files (x86)\Steam\steamapps\workshop\content` -> `BACKUP\TERRARIA BACKUP\MODS`

### 2.3 Create `MODDING` Folder Structure

Create the following directory tree:
```
MODDING/
└── TERRARIA MODDING/
    └── 1281930/
```

### 2.4 Setup Modding Directory

- **Copy** the `1281930` folder -> `MODDING\TERRARIA MODDING`
- **Copy** downloaded Mods -> `MODDING\TERRARIA MODDING\1281930`

---

## 3. Download & Install Mods (tModLoader)

| **#** | **Mod Name**                           | **Author**                         |
| ----- | -------------------------------------- | ---------------------------------- |
| 1     | Accessories+                           | Destructor_Ben                     |
| 2     | AlchemistNPC Lite                      | Gregg / VVV101 et al.              |
| 3     | Armed Zombies!                         | LevitatingGT                       |
| 4     | Auto Reforge                           | Sad Onion                          |
| 5     | AutoTrash                              | jopojelly                          |
| 6     | Better Boss Health Bar                 | not_UN_Owen maintained by Setnour6 |
| 7     | Better Classes                         | Battle Guy                         |
| 8     | **{VSC Framework} Dialect**            | the pixelated Sign Painter         |
| 9     | Better Zoom                            | NotLeon                            |
| 10    | Bombus Apis                            | SkippZz                            |
| 11    | Terraria Borderlands Mod               | Cche3414                           |
| 12    | Boss Bag Glows in inventory            | -Cyril-                            |
| 13    | Boss Checklist                         | SheepishShepherd & jopojelly       |
| 14    | Boss Cursor                            | Kgoyo                              |
| 15    | Bosses As NPCs                         | Rijam                              |
| 16    | Bosses Drop Bars                       | FaceTheFox                         |
| 17    | Bottomless Potions                     | Firebird                           |
| 18    | Biome Titles                           | Dice & Blooming Dragon             |
| 19    | Calamity Mod                           | The Calamity Dev Team              |
| 20    | Calamity Mod Infernum Mode             | Lucille Karma                      |
| 21    | Calamity - Fargo's Souls DLC           | Javyz et al.                       |
| 22    | Calamity Mod Music                     | The Calamity Dev Team              |
| 23    | Calamity Shop                          | Enrique                            |
| 24    | Calamity's Vanities                    | YuH owned by Hypera                |
| 25    | Can I Shimmer This? [CIST]             | MutantWafflez (Terry)              |
| 26    | Chad's Furniture Ported                | Cabe Bedlam                        |
| 27    | Chest Have More Stuff!                 | phuder123                          |
| 28    | Impact Library                         | Seraph                             |
| 29    | Compatibility Checker                  | JamzOJamz                          |
| 30    | Every Weapon is Craftable              | KimitFrg777                        |
| 31    | Crystilium                             | Graydee & Uzi                      |
| 32    | Echoes of the Ancients                 | RandomZachOfKindness et al.        |
| 33    | Endless Ammo Bags                      | UnVoicingCow                       |
| 34    | More Pylons                            | 承影_chengying                       |
| 35    | Exotic Life Fruits                     | Moker                              |
| 36    | Fargo's Enemy Modifiers                | Fargowilta                         |
| 37    | Fargo's Best of Both Worlds            | Fargowilta                         |
| 38    | Fargo's Loot Bonus                     | Fargowilta                         |
| 39    | Fargo's Music Mod                      | Fargowilta et al.                  |
| 40    | Fargo's Souls Mod                      | Fargowilta et al.                  |
| 41    | Fargo's Mutant Mod                     | Fargowilta et al.                  |
| 42    | Aether's Blessing: QoL                 | BlockCrusader                      |
| 43    | More Sentries                          | GabeHasWon                         |
| 44    | Don't Break Tombstones <br>            | PronoesPro                         |
| 45    | Mod of Headshots                       | onlyenot                           |
| 46    | Industrial Pickaxes                    | Crimsanity                         |
| 47    | Craftable infinite Health/Mana Potions | Maeum                              |
| 48    | Lan's UI Lib                           | Lanboost                           |
| 49    | Lan's Unlimited Buff Slots             | Lanboost                           |
| 50    | Heart Crystal & Life Fruit Glow        | Chev                               |
| 51    | Infinite Minions                       | Volt                               |
| 52    | Loot Beams                             | ChemAtDark                         |
| 53    | Luminance                              | Lucille Karma                      |
| 54    | Magic Builder                          | GabsGoncs                          |
| 55    | Max Stack Plus Extra                   | RighteousRyan & NuovaPrime         |
| 56    | Mechanica                              | MichaelZ                           |
| 57    | LuiAFK Reborn                          | miningcrack & TheBrutalSkull ^-^   |
| 58    | Mod of Redemption                      | Halm & Tied                        |
| 59    | ModLiquidLib                           | Lion8cake                          |
| 60    | More Biome Chests                      | Moo Moo                            |
| 61    | More Endless Ammo                      | HumanGamer                         |
| 62    | More Traps                             | redim_x                            |
| 63    | More Zenith Items                      | NoNumbersAvailable                 |
| 64    | MrPlague's Authentic Races             | MrPlague                           |
| 65    | New Beginnings                         | Team Spirit                        |
| 66    | No More Missing Starter Items          | Guard Boi                          |
| 67    | Angler Shop                            | NotLeon                            |
| 68    | No Pylon Restrictions                  | Jacklz                             |
| 69    | N Terraria Utilities                   | Nakano15                           |
| 70    | The Shop Market                        | Jacklz                             |
| 71    | Ore Excavator                          | CrazyContraption                   |
| 72    | OreProcessing                          | 20jonas02                          |
| 73    | Ore Seeds                              | SuperAndyHero                      |
| 74    | Pacifist Route                         | GabeHasWon & Sivaexo               |
| 75    | Particle Library                       | SnowyStarfall                      |
| 76    | Pets Overhaul                          | Pearlie                            |
| 77    | Pets Overhaul: Calamity Addon          | Pearlie                            |
| 78    | Plentiful Ores                         | valkyrienyanko                     |
| 79    | Presents and Goodie Bags               | HenryKado                          |
| 80    | Recipe Browser                         | jopojelly                          |
| 81    | Remnants                               | lazywombat                         |
| 82    | Remnants: Reconfigured                 | King                               |
| 83    | Seasonal Event Toggle                  | MythicPhoenixx                     |
| 84    | absoluteAquarian Utilities             | absoluteAquarian                   |
| 85    | Shorter Respawn Time                   | jopojelly                          |
| 86    | Fargo's Fallen Stars                   | Fargowilta                         |
| 87    | The Stars Above                        | PaperLuigi                         |
| 88    | Starter Bags                           | RHM                                |
| 89    | Starter Class                          | Rafadesuyo                         |
| 90    | Stataria                               | KQE                                |
| 91    | Stockable Shops                        | GabeHasWon                         |
| 92    | Structure Helper                       | ScalarVector                       |
| 93    | Subworld Library                       | John Snail                         |
| 94    | Sunflower Lord                         | PATJUST                            |
| 95    | Teach The Angler to Fish               | i aquito                           |
| 96    | Terminal Cheat Mod                     | LofkaMod                           |
| 97    | More Terra Weapons                     | not_UN_Owen                        |
| 98    | The Clicker Class                      | DivermanSam et al.                 |
| 99    | Thorium Mod                            | DivermanSam & the Goons            |
| 100   | Tianic's Custom Races                  | Tianic                             |
| 101   | Tile Functions Library                 | Snek                               |
| 102   | Torch God Tweaks                       | direwolf420                        |
| 103   | TY's Yoyo Redux                        | Typhlosionater & stormytuna        |
| 104   | LuiAFK Reborn DLC                      | LuiAFK Reborn DLC Team             |
| 105   | Unlimited Crystals                     | BlinDeex                           |
| 106   | Useful NPCs                            | Gortart & Lonely Star              |
| 107   | Borderlands Death System               | Bordereal Studio                   |
| 108   | Where's My Items                       | jopojelly & alienmist325           |
| 109   | Wing Slot                              | abluescarab                        |
| 110   | Wing Slot Extra                        | Aitherix                           |
| 111   | WiK's Weapon Scaling                   | WIK & Suweeka                      |
| 112   | Wombat's General Improvements          | Wombat                             |
| 113   | TerraPlayerBot                         | liyunfan1223                       |
