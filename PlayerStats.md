# 📊 Player Stats

The player stats are crucial for determining a player's general level and experience, shaped by
their unique playstyle.
The system incorporates various adjustments based on the player's in-game actions.

## 🖼️ User Interface

Player stats are conveniently accessible in the UI, offering a clear overview of the player's
current level and statistics. Simply click on the stats button within the inventory screen to access
the player stats.

![Player Stats Button](images/stats_button.png)

The player stats screen showcases the player's current level, experience, damage level, and the
experience required to reach the next level.

![Player Stats Screen](images/player_stats.png)

## 🎯 Damage Experience

The player gains experience through diverse actions, contributing to the calculation of their
overall level and experience.

The fundamental experience is computed based on inflicted damage and defeated mobs or players.

### 🔥 Damage Base

The base damage experience is derived from defeated mobs or players, ensuring a fair distribution of
experience.

```math
Damage Base = Killed Mobs * Killed Players
```

### 🌪️ Damage Experience Mob

Experience gained from damaging mobs is determined by the inflicted damage and the number of mobs
killed.

```math
Damage Experience Mob = Dealt Damage * ((Killed Mobs - Player Deaths) / Damage Base)
```

### ⚔️ Damage Experience Player

For player-versus-player scenarios, experience is calculated based on inflicted damage and the
number of players defeated.
This calculation is active only if PvP is enabled.

```math
Damage Experience Player = Dealt Damage * ((Killed Players - Player Deaths) / Damage Base)
```

## 🔧 Damage Adjustments

The preceding calculations influence adjustments to the player's damage output and received hurt
damage, guided by their experience.

* Damage Level ≤ 15: Increase player's damage by x% and decrease hurt damage (damage to the player)
  by y%.
* Damage Level > 15: Decrease player's damage by x% and increase hurt damage by y%.

This ensures that new players have a more forgiving experience, while experienced players face more
challenges, necessitating strategic adaptations and improved equipment.

### 💥 Dealt Damage

Dealt damage is the damage inflicted by the player on mobs or players.
Below level 15, the dealt damage increases by x%, offering a more forgiving experience.
Beyond level 15, the dealt damage decreases by x%, providing a more challenging gameplay.

```math
Player Damage Level < 15
Dealt Damage = 1 + (
    ((16 - Player Damage Level) / 15 (Level) * 50 (Dealt Damage Increase)) / 100
)

Player Damage Level ≥ 15
Dealt Damage = 1 - (
    ((Player Damage Level / 150 (Max Level) * 50 (Dealt Damage Reduction)) / 100
)
```

### 💔 Hurt Damage (Received Damage)

Hurt damage is the damage sustained by the player from mobs or other players.
Below level 15, hurt damage decreases by x%, offering a more forgiving experience.
Beyond level 15, hurt damage increases by x%, intensifying the gameplay challenge.

```math
Player Hurt Damage Level < 15
Hurt Damage = 1 - (
    ((16 - Player Damage Level) / 15 (Level) * 50 (Hurt Damage Reduction)) / 100
)

Player Hurt Damage Level ≥ 15
Hurt Damage = 1 + (
    ((Player Damage Level / 150 (Max Level) * 100 (Hurt Damage Increase)) / 100
)
```