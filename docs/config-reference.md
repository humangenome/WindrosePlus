# Windrose+ configuration reference

Everyday settings are in `windrose_plus.json`. The `.ini` files change the game's own numbers (player stats, weapons, food, gear, creatures) and are optional. All of them go in your server folder, next to `WindroseServer.exe`.

To use an `.ini` file, copy its `.default.ini` from `windrose_plus\config\` to your server folder, drop `.default` from the name and keep only the lines you want to change.

| File | Purpose |
|------|---------|
| `windrose_plus.json` | Multipliers, password, dashboard, Sea Chart |
| `windrose_plus.ini` | Player stats, talents, co-op scaling, swimming, rest bonuses |
| `windrose_plus.weapons.ini` | Weapon damage, attack power, posture, special effects |
| `windrose_plus.food.ini` | Food buffs, consumables, alchemy items |
| `windrose_plus.gear.ini` | Armor sets, set bonuses, jewelry |
| `windrose_plus.entities.ini` | Creature, enemy and boss stats, on land and at sea |
| `windrose_plus.harvest.ini` | Yield per resource (wood, stone, ore) |

---

## windrose_plus.json

Windrose+ creates this file the first time the server starts. The examples below each show one section: add it to the file you have, don't replace the file with it.

### multipliers

`1.0` = default, `2.0` = double, `0.5` = half. They apply at the next start through `StartWindrosePlusServer.bat`, which builds them into `R5\Content\Paks\WindrosePlus_Multipliers_P.pak`.

Multipliers belong in this file, not in `windrose_plus.ini`: a `[Multipliers]` section there is ignored.

| Key | Default | Description |
|-----|---------|-------------|
| `loot` | `1` | Loot drop quantity from chests / containers / enemies. Equipment drops are excluded so gear can't be duplicated. Use `harvest_yield` for resource nodes. |
| `xp` | `1` | Experience gain. Characters and ships level faster, so talent and stat points come sooner. |
| `craft_efficiency` | `1` | Crafting efficiency. Higher = cheaper recipes (`2.0` = half cost, `0.5` = double cost). The old name `craft_cost` still works and means the same. |
| `cooking_speed` | `1` | Cooking / fermentation / smelting speed (`2.0` = twice as fast). |
| `harvest_yield` | `1` | Resource node yield (berries, ore, wood, herbs). Never less than 1 per drop. For one resource only, such as wood, see [windrose_plus.harvest.ini](#windrose_plusharvestini-per-resource-yield). |
| `stack_size` | `1` | Not applied. Kept so older files still load. |
| `crop_speed` | `1` | Not applied. Kept so older files still load. |
| `weight` | `1` | Not applied. Kept so older files still load. |
| `inventory_size` | `1` | Not applied. Kept so older files still load. |
| `points_per_level` | `1` | Not applied. Kept so older files still load. |

Save-safety notes:

- `inventory_size`, `stack_size` and `weight` are not applied because the change ends up in players' saves, and the game can crash when it checks them.
- `crop_speed` is not applied because the game can crash when it checks crops with another growth time.
- `points_per_level` is not applied because it can leave a character that crashes the server on join (`RewardLevel < CurrentLevel`).
- `xp` can go up but not down. Once a value above `1` has been built, a lower one stops the build and `StartWindrosePlusServer.bat` doesn't start the server, because existing characters could be locked out on their next login. To lower it anyway, back up `SaveProfiles`, then either delete `windrose_plus_data\.windroseplus_multiplier_history.json` or set `WINDROSEPLUS_ALLOW_DOWNGRADE=1` for one build.
- To run Windrose+ without multipliers, type `set WINDROSEPLUS_DISABLE_MULTIPLIER_PAK=1` in a Command Prompt and start `StartWindrosePlusServer.bat` from the same window. It deletes `R5\Content\Paks\WindrosePlus_Multipliers_P.pak` and `windrose_plus_data\.windroseplus_multiplier_history.json`. No multiplier applies while the switch is set, the ones in `windrose_plus.harvest.ini` included.
- To start the server without Windrose+, stop it, rename `R5\Binaries\Win64\dwmapi.dll`, delete or move `R5\Content\Paks\WindrosePlus_Multipliers_P.pak` and all three parts of the CurveTable container (`WindrosePlus_CurveTables_P.pak`, `.utoc`, `.ucas`), then delete `windrose_plus_data\.windroseplus_build.hash` and start `WindroseServer.exe` yourself.
- If another mod's PAK damaged a character's inventory, restore a save backup from before that PAK, check that the character can join, then put PAKs back one at a time. Removing settings from `windrose_plus.json` is not enough: PAK files already in `R5\Content\Paks` still load.

Example:

```json
{
    "multipliers": {
        "loot": 2.0,
        "xp": 3.0,
        "craft_efficiency": 2.0,
        "cooking_speed": 2.0,
        "harvest_yield": 2.0
    }
}
```

### rcon

Remote console. The password is read live: a new one works for the next command and dashboard login, no PAK rebuild needed. Turning RCON on needs a server restart, because the mod starts its command loop when the server starts; turning it off takes effect at once.

| Key | Default | Description |
|-----|---------|-------------|
| `enabled` | `false` | Turns the console on. The file Windrose+ creates has `true`. |
| `port` | `27320` | Not used. RCON goes through the dashboard's HTTP API (`POST /api/rcon`); the key is kept so older config files still load. |
| `password` | `""` | RCON password, also the dashboard login and the `X-RCON-Password` header value for scripts. The file Windrose+ creates has `changeme`. With a blank password or `changeme` the console stays off and the dashboard lets nobody in. |

### query

The status file: the player list and server status written to `windrose_plus_data\server_status.json` and served at `/api/status`, so bots and monitoring tools can read your player count. It does not make the server answer server-browser queries. These apply when the server starts.

| Key | Default | Description |
|-----|---------|-------------|
| `enabled` | `true` | Write the status file. |
| `interval_ms` | `5000` | Poll interval while players are online. |
| `idle_interval_ms` | `30000` | Poll interval while the server is empty. |

### admin

| Key | Default | Description |
|-----|---------|-------------|
| `steam_ids` | `[]` | Not used yet. Every admin command runs through RCON with the password. |

### poiscan

The scan that finds points of interest for the Sea Chart. These apply when the server starts.

| Key | Default | Description |
|-----|---------|-------------|
| `enabled` | `true` | Enable the POI scan. |
| `refresh_seconds` | `14400` | Seconds between rescans (default 4 hours). |

### server

Where the dashboard listens. `http_port` and `bind_ip` apply when you restart the dashboard.

| Key | Default | Description |
|-----|---------|-------------|
| `http_port` | `8780` | The dashboard's port. You can also pass `-Port` to `start_dashboard.bat`. |
| `bind_ip` | `""` | The one IP address to use on a server with several. Empty means every address when the dashboard runs as Administrator, and only the server itself (localhost) when it doesn't. You can also pass `-BindIp` to `start_dashboard.bat`. |
| `trust_loopback` | `false` | Let requests from the server machine itself skip the dashboard login. Only for a reverse proxy on the same machine that does its own login; anything else on the machine (another program, a web page open in a browser there) would get full RCON access. `WINDROSEPLUS_TRUST_LOOPBACK=1` does the same. Before v1.3.18 this was always on. |
| `stop_with_game` | `false` | For a host or control panel that starts the dashboard together with the game: the dashboard stops itself once the game has not been running from its server folder for 10 minutes, so a game that crashed or exited on its own does not leave the dashboard running on its port. It never stops in its first 10 minutes, or while it cannot tell whether the game is running. `WINDROSEPLUS_STOP_WITH_GAME=1` does the same. |

Example:

```json
{
    "server": {
        "http_port": 8780,
        "bind_ip": "192.0.2.10"
    }
}
```

### livemap

The Sea Chart's live data and the public map. `public.enabled` and `public.token` apply right away, the rest when the server starts.

| Key | Default | Description |
|-----|---------|-------------|
| `enabled` | `true` | Write live player and world-position data for the Sea Chart. |
| `player_interval_ms` | `5000` | Player position write interval. |
| `entity_interval_ms` | `30000` | Creature/resource position write interval. |
| `public.enabled` | `false` | Enable the map-only public route at `/public-map`. |
| `public.token` | `""` | Optional share token. If set, visitors must use `/public-map?token=<token>`. |

Example:

```json
{
    "livemap": {
        "enabled": true,
        "public": {
            "enabled": true,
            "token": "change-this-or-leave-blank"
        }
    }
}
```

### catalog

The Sea Chart's item catalog is built on the server from the game's own data files each time the dashboard starts and finds the game files changed (first start, game updates). It takes about a minute at low priority and writes `windrose_plus_data\catalog\v1`; the log is `windrose_plus_data\catalog\build.log`.

| Key | Default | Description |
|-----|---------|-------------|
| `build` | `true` | Set `false` to never build the catalog (the Items panel then stays empty). `WINDROSEPLUS_CATALOG_BUILD=0` does the same. |

```json
{
    "catalog": { "build": true }
}
```

To rebuild it by hand, run this in PowerShell with your own server folder:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "C:\WindroseServer\windrose_plus\tools\WindrosePlus-BuildCatalog.ps1" -GameDir "C:\WindroseServer" -Force
```

### events

| Key | Default | Description |
|-----|---------|-------------|
| `poll_ms` | `100` | How often the event bus polls registered event sources (`API.registerEventSource`, e.g. a native mod's Lua side), in milliseconds; at least 50. While nobody is online it polls every 500 ms. Without a registered source nothing is polled. Read when the server starts. |

```json
{
    "events": { "poll_ms": 100 }
}
```

### debug

| Key | Default | Description |
|-----|---------|-------------|
| `log_level` | `"info"` | How much the mod writes to the UE4SS log: `debug`, `info`, `warn` or `error`. Read when the server starts. |
| `show_player_ids` | `false` | Shows players' network addresses and account IDs in the answers of `wp.probe_player`, `wp.peek`, `wp.gm`, `wp.props`, `wp.discover` and `wp.settings`. Leave it off unless you are debugging: anyone who can use the console would see them. Takes effect from the next console command. |

```json
{
    "debug": { "log_level": "info", "show_player_ids": false }
}
```

---

## windrose_plus.harvest.ini (per-resource yield)

Optional file. Each value multiplies `multipliers.harvest_yield` from
`windrose_plus.json` for one resource:

```text
final_yield = harvest_yield * <per-resource value>
```

`1.0` means `harvest_yield` only. This file makes wood drop 5x and leaves
everything else alone:

```ini
[Resources]
Wood = 5.0
```

Combined example (`harvest_yield = 2.0` in `windrose_plus.json` + this file):

```ini
[Resources]
Wood        = 3.0   ; wood drops 2.0 * 3.0 = 6x
Stone       = 1.0   ; stone drops 2.0 * 1.0 = 2x (just harvest_yield)
CopperOre   = 0.5   ; copper drops 2.0 * 0.5 = 1x (back to vanilla)
```

### [Resources]

Keys are the resource names in the game's files, such as `Wood` in
`DA_DID_Resource_Wood_T01`. Upper and lower case don't matter.

| Key | Default | Where it applies |
|-----|---------|------------------|
| `Wood` | `1.0` | Trees |
| `Bark` | `1.0` | Higher-tier trees |
| `FiberPlant` | `1.0` | Grasses, agave, hemp, flax bushes |
| `Stone` | `1.0` | Stone outcrops |
| `Clay` | `1.0` | Clay deposits |
| `Sulfur` | `1.0` | Sulfur outcrops |
| `CopperOre` | `1.0` | Copper on the surface and in copper caves |
| `Iron` | `1.0` | Iron in iron caverns |
| `Coal` | `1.0` | Charcoal from burnt trees and logs. The game shows the item as Charcoal; its files call it Coal. |
| `Hardwood` | `1.0` | Divi logs and stumps |
| `Salt` | `1.0` | Salt deposits |
| `Fat` | `1.0` | Animal fat from a few gathered containers. Creature drops are not affected. |

A name that matches nothing in the game's files has no effect, and the build
names it in a warning. Resources that are not in this list use `harvest_yield`
only. Changes apply at the next start through `StartWindrosePlusServer.bat`.

---

## windrose_plus.ini

This file and `.weapons`, `.food`, `.gear` and `.entities` change the game's CurveTables. `StartWindrosePlusServer.bat` builds them into three files in `R5\Content\Paks`: `WindrosePlus_CurveTables_P.utoc`, `.ucas` and `.pak`. The files can't be replaced while the server is running, so stop the server fully and start it again; `wp.reload` doesn't apply them. Needs Windrose+ v1.3.16 or newer: before that, these settings had no effect in the game.

### [Server] and [Multipliers]

Not used. Older files can still have these two sections, and nothing in them applies. Put the port, the RCON password and the status settings in `windrose_plus.json` under [`server`](#server), [`rcon`](#rcon) and [`query`](#query), and multipliers under [`multipliers`](#multipliers).

### [PlayerStats]

Player base attributes. Values are absolute, not multipliers. CurveTable: `CT_CharactersAttributes`.

| Key | Default | Raw Name | Description |
|-----|---------|----------|-------------|
| `MaxHealth` | `320` | Hero_MaxHealth | Maximum health points |
| `MaxStamina` | `150` | Hero_MaxStamina | Maximum stamina |
| `StaminaRegRate` | `40` | Hero_StaminaRegRate | Stamina regeneration rate |
| `MaxPosture` | `40` | Hero_MaxPosture | Maximum posture (stagger bar) |
| `PostureRegRate` | `20` | Hero_PostureRegRate | Posture regeneration rate |
| `Armor` | `0` | Hero_Armor | Base armor value |
| `DefencePwr` | `90` | Hero_DefencePwr | Base defense power |
| `StaggerDefence` | `3` | Hero_StaggerDefence | Stagger defense |
| `MaxWeight` | `99999` | Hero_MaxWeight | Maximum carry weight |
| `PassHPReg` | `0` | Hero_PassHPReg | Passive health regen per tick |
| `CorruptionStatusBuildupResistMax` | `0.65` | Hero_CorruptionStatusBuildupResistMax | Max corruption resistance (0-1) |

### [Talents]

Talent tree values for all 4 specializations. DmgMod values are percentages as decimals (0.03 = 3%). CurveTable: `CT_TalentData`.

#### Crusher (Heavy Melee)

| Key | Default | Description |
|-----|---------|-------------|
| `Crusher_Berserk_DmgMod` | `0.03` | Berserk damage modifier per stack |
| `Crusher_Berserk_HPRatioForOneStack` | `0.15` | HP ratio threshold for one berserk stack |
| `Crusher_Berserk_LowerHPRatioLimit` | `0` | Lower HP ratio limit for berserk |
| `Crusher_Berserk_ModForOneStack` | `1` | Modifier value for one berserk stack |
| `Crusher_Berserk_UpperHPRatioLimit` | `1` | Upper HP ratio limit for berserk |
| `Crusher_ChargedAttackDamage_DmgMod` | `0.04` | Charged attack damage bonus |
| `Crusher_CrudeDamage_DmgMod` | `0.03` | Crude damage bonus |
| `Crusher_DamageForDeathNearby_DmgMod` | `0.06` | Damage bonus when enemies die nearby |
| `Crusher_DamageForDeathNearby_Duration` | `60` | Duration of death-nearby buff (seconds) |
| `Crusher_DamageForDeathNearby_RadiusInMeters_UI` | `8` | Radius for death detection (meters) |
| `Crusher_DamageForMultipleTargets_Duration` | `30` | Multi-target buff duration (seconds) |
| `Crusher_DamageForMultipleTargets_MaxStack_UI` | `3` | Max stacks for multi-target buff |
| `Crusher_DamageForMultipleTargets_ModPerStack` | `0.05` | Damage bonus per stack |
| `Crusher_DamageForMultipleTargets_RequiredTargets_UI` | `2` | Targets needed to trigger |
| `Crusher_DamageResistInAttack_DmgResist` | `0.1` | Damage resistance while attacking |
| `Crusher_DamageResistWithTwoHandedWpn` | `0.05` | Damage resistance with two-handed weapons |
| `Crusher_HeavyAttackPostureDmgBuff_PostDmgMod` | `0.1` | Heavy attack posture damage bonus |
| `Crusher_InterruptResistInAttack_DmgResist` | `0.1` | Interrupt resistance while attacking |
| `Crusher_TemporalHPHealBuff_DmgDealConvMod` | `0.4` | Damage-to-temp-HP conversion rate |
| `Crusher_TwoHandedDamage_DmgMod` | `0.05` | Two-handed weapon damage bonus |
| `Crusher_TwoHandedMeleeCritChance` | `0.04` | Two-handed melee crit chance |
| `Crusher_TwoHandedStaminaReduced_StamMod` | `-0.1` | Two-handed stamina cost reduction |

#### Fencer (Light Melee)

| Key | Default | Description |
|-----|---------|-------------|
| `Fencer_ConsecutiveMeleeHitsBonus_DamageMod` | `0.03` | Damage bonus per consecutive hit |
| `Fencer_ConsecutiveMeleeHitsBonus_Duration` | `10` | Consecutive hits buff duration (seconds) |
| `Fencer_ConsecutiveMeleeHitsBonus_MaxStack_UI` | `5` | Max stacks for consecutive hits |
| `Fencer_CritChanceForPerfectBlock_CritChanceAdd` | `0.05` | Crit chance bonus after perfect block |
| `Fencer_CritChanceForPerfectBlock_Duration` | `12` | Perfect block crit buff duration (seconds) |
| `Fencer_DamageForBlock_DmgMod` | `0.01` | Damage bonus per block |
| `Fencer_DamageForSoloEnemy_DmgMod` | `0.06` | Damage bonus vs single enemy |
| `Fencer_HealForKill_Duration` | `20` | Heal-on-kill buff duration (seconds) |
| `Fencer_HealForKill_HealPerTick` | `10` | HP healed per tick on kill |
| `Fencer_HealForKill_TickPeriod` | `1` | Seconds between heal ticks |
| `Fencer_LessStaminaForDash_StamMod` | `-0.15` | Dash stamina cost reduction |
| `Fencer_OneHandedDamage_DmgMod` | `0.04` | One-handed weapon damage bonus |
| `Fencer_OneHandedMeleeCritChance` | `0.03` | One-handed melee crit chance |
| `Fencer_ParryWindowBonus_AddTime` | `0.02` | Extra parry window time (seconds) |
| `Fencer_PassiveReloadBoostForPerfectBlock_TimeRatio` | `0.15` | Passive reload boost after perfect block |
| `Fencer_PassiveReloadBoostForPerfectDodge_TimeRatio` | `0.25` | Passive reload boost after perfect dodge |
| `Fencer_RestoreForKill_PostureRestored` | `20` | Posture restored on kill |
| `Fencer_RestoreForKill_StaminaRestored` | `0.2` | Stamina restored on kill (ratio) |

#### Marksman (Ranged)

| Key | Default | Description |
|-----|---------|-------------|
| `Marksman_ActiveReloadSpeedBonus_PlayRateMod` | `0.1` | Active reload speed bonus |
| `Marksman_ConsecutiveRangeHitsBonus_DamageMod` | `0.05` | Damage bonus per consecutive ranged hit |
| `Marksman_ConsecutiveRangeHitsBonus_Duration` | `25` | Consecutive ranged hits buff duration (seconds) |
| `Marksman_ConsecutiveRangeHitsBonus_MaxStack_UI` | `4` | Max stacks for consecutive ranged hits |
| `Marksman_DamageForAimingState_DmgModPerStack` | `0.03` | Damage bonus per aiming stack |
| `Marksman_DamageForAimingState_MaxStack_UI` | `4` | Max stacks while aiming |
| `Marksman_DamageForAimingState_TickTime_UI` | `2` | Seconds per aiming stack |
| `Marksman_DamageForDistance_DmgModPer10m` | `0.01` | Damage bonus per 10m distance |
| `Marksman_DamageForPointBlank_DmgMod` | `0.04` | Point-blank damage bonus |
| `Marksman_Overpenetration_DmgDecreasePerHit` | `0.5` | Damage falloff per target penetrated |
| `Marksman_PassiveReloadBonus_TimeMod` | `-0.05` | Passive reload time reduction |
| `Marksman_PierceDamage` | `0.03` | Pierce damage bonus |
| `Marksman_RangeArmorPenBonus_AddPen` | `8` | Armor penetration bonus |
| `Marksman_RangeCritDamageBonus_CritDmgMod` | `0.05` | Ranged crit damage bonus |
| `Marksman_RangeDamageBonus_DmgMod` | `0.05` | Ranged damage bonus |
| `Marksman_RangeDamageToOutOfPosture_DmgMod` | `0.03` | Damage bonus vs posture-broken targets |
| `Marksman_ReloadForKill_ChanceTo` | `0.15` | Chance to instant-reload on kill |
| `Marksman_ScatterReductionBonus_ScatMod` | `-0.08` | Scatter/spread reduction |
| `Marksman_TempHPRestoreBonusForRange_ConvRateMod` | `0.1` | Ranged damage to temp HP conversion |

#### ToughGuy (Tank/Survival)

| Key | Default | Description |
|-----|---------|-------------|
| `ToughGuy_DamageResistForHP_HPRatioForOneStack` | `0.15` | HP ratio per damage resist stack |
| `ToughGuy_DamageResistForHP_LowerHPRatioLimit` | `0` | Lower HP limit for resist scaling |
| `ToughGuy_DamageResistForHP_Mod` | `0.04` | Damage resist modifier per stack |
| `ToughGuy_DamageResistForHP_ModForOneStack` | `1` | Modifier for one stack |
| `ToughGuy_DamageResistForHP_UpperHPRatioLimit` | `1` | Upper HP limit for resist scaling |
| `ToughGuy_HealEffectivness_HealMod` | `0.1` | Healing effectiveness bonus |
| `Toughguy_BlockPostureConsumptionBonus_Mod` | `-0.15` | Block posture cost reduction |
| `Toughguy_DamageForManyEnemies_Mod` | `0.04` | Damage bonus vs multiple enemies |
| `Toughguy_ElementalDamageResist_Mod` | `0.02` | Elemental damage resistance |
| `Toughguy_ExtraHP_Add` | `120` | Flat bonus HP |
| `Toughguy_GlobalDamageResist_Mod` | `0.06` | Global damage resistance |
| `Toughguy_PhysicalMeleeDamageResist_Mod` | `0.02` | Physical melee damage resistance |
| `Toughguy_PhysicalRangeDamageResist_Mod` | `0.04` | Physical ranged damage resistance |
| `Toughguy_ResistForManyEnemies_Mod` | `0.08` | Resistance bonus vs multiple enemies |
| `Toughguy_SaveOnLowHP_Cooldown` | `960` | Low HP save cooldown (seconds) |
| `Toughguy_SaveOnLowHP_HpPercentRestored` | `0.3` | HP restored on low-HP save (30%) |
| `Toughguy_SaveOnLowHP_HpPercentTrigger` | `0.1` | HP threshold to trigger save (10%) |
| `Toughguy_StaminaBonus_Add` | `20` | Flat bonus stamina |
| `Toughguy_TempHPForDamageRecivedBonus_Mod` | `0.25` | Damage-taken to temp HP conversion |

Note: The game uses mixed casing (`ToughGuy_` vs `Toughguy_`). Both prefixes are in the same `[Talents]` section. Use the exact casing shown.

### [CoopScaling]

Difficulty scaling per additional player. `0.0` = no scaling. CurveTable: `CT_Mob_StatCorrection_CoopBased`.

| Key | Default | Description |
|-----|---------|-------------|
| `HealthModifier` | `0` | Enemy health bonus per extra player |
| `ShipHealthModifier` | `0` | Ship enemy health bonus per extra player |

### [RestEffects]

Bonuses while resting at campfire or bed. CurveTable: `CT_RestGameplayEffectCurves`.

| Key | Default | Description |
|-----|---------|-------------|
| `PassiveHealthRegen` | `3` | HP regen per tick while resting |
| `StaminaRegen` | `1` | Stamina regen multiplier while resting |
| `StaminaRegenFlat` | `80` | Flat stamina regen while resting |
| `ExtraStamina` | `0` | Bonus stamina while resting |

### [Swimming]

Swimming damage and stamina drain. CurveTable: `CT_OtherGEValues`.

| Key | Default | Description |
|-----|---------|-------------|
| `Swimming_HealthDamage_Amount_Flat` | `12` | Flat HP loss per tick |
| `Swimming_HealthDamage_Amount_Percent` | `0.02` | % of max HP lost per tick |
| `Swimming_HealthDamage_TickPeriod` | `1` | Seconds between HP drain ticks |
| `Swimming_StaminaConsumption_Amount` | `-1.5` | Stamina drain per tick |
| `Swimming_StaminaConsumption_TickPeriod` | `0.2` | Seconds between stamina drain ticks |

### [SharedCombatEffects]

Bleed and weakness effects shared across all weapons. CurveTable: `CT_OtherGEValues`.

| Key | Default | Description |
|-----|---------|-------------|
| `Weapon_Shared_Bleed_DPS` | `25` | Bleed damage per tick |
| `Weapon_Shared_Bleed_Duration` | `14` | Bleed duration (seconds) |
| `Weapon_Shared_Bleed_Period` | `1.5` | Seconds between bleed ticks |
| `Weapon_Shared_Bleed_TotalDamage_UI` | `350` | Total bleed damage (UI display) |
| `Weapon_Shared_Weakness_Duration` | `14` | Weakness duration (seconds) |
| `Weapon_Shared_Weakness_Value` | `0.15` | Weakness effect strength |

### [Hearth]

Hearth/campfire proximity effects. CurveTable: `CT_OtherGEValues`.

| Key | Default | Description |
|-----|---------|-------------|
| `Hearth_PassiveHealthRegen` | `20` | HP regen per tick near hearth |
| `Hero_PassiveHealthRegen_TickPeriod` | `0.5` | Seconds between HP regen ticks |

---

## windrose_plus.weapons.ini

The weapons, food, gear and entities files each work on their own, without a `windrose_plus.ini`.

Weapon damage, attack power, posture and special effects. CurveTable: `CT_Weapon_GE_Values`.

**25 sections, 294 settings.**

### Sections

`Ammo`, `Axe`, `Blunderbuss`, `Club`, `Greatsword`, `Halberd`, `MainHand_Axe1h`, `MainHand_Club`, `MainHand_Fistis`, `MainHand_Pickaxe`, `MainHand_Rapier`, `MainHand_Saber`, `Musket`, `OffHand_Pistol`, `Pickaxe`, `Pistol`, `Rapier`, `Saber`, `Shovel`, `Torch`, `TwoHand_Axe2h`, `TwoHand_Halberd`, `TwoHand_Machete`, `TwoHand_Musket`, `TwoHand_Shovel`

### Key names

`{Weapon}_{Variant}_{Stat}`, where the variant is a tier (`T00` to `T03`) or a name such as `Dragonbreath`, `Reliable` or `Blank`. Attack power per weapon and level is in the `MainHand_`, `OffHand_` and `TwoHand_` sections, as `Weapon_MainHand_Axe1h_T01_Crude_AttackPower`.

### Common stats per weapon

- `BaseDamage`: base damage (125 to 600)
- `AttackPower`: attack power of one weapon at one level
- `MaxPostureAdd`: posture bonus
- `WpnCritChanceAdd`, `WpnCritDamageMod`: crit chance and crit damage, on the weapons that have them
- Keys ending in `_UI` or `_UI_Effect1`: the number shown in an item's text

### Example entries

```ini
[Axe]
Axe_T00_BaseDamage = 240
Axe_T01_BaseDamage = 255
Axe_T02_BaseDamage = 255
Axe_T03_BaseDamage = 255

[Blunderbuss]
Blunderbuss_Blank_BaseDamage = 150
Blunderbuss_Dragonbreath_BaseDamage = 160
Blunderbuss_Dragonbreath_FireBlastProcChance = 0.6
Blunderbuss_Reliable_BaseDamage = 180
```

---

## windrose_plus.food.ini

Food, consumable and alchemy stats. Durations are in seconds. Attribute buffs are absolute values.

**16 sections, 519 settings.**

To check that a change was built, look for `Patched ... values (verified)` when `StartWindrosePlusServer.bat` runs. The exact values are in `windrose_plus_data\.windroseplus_curvetables_manifest.json` and at `/api/pak-status`.

### Sections

**Cooked food** (CurveTable: `CT_Food_GE_Values`): `Food_Dough`, `Food_Drink`, `Food_Raw`, `Food_RumBottle`, `Food_Second`, `Food_Skewer`, `Food_Soup`, `Food_Sweet`

**Consumables** (CurveTable: `CT_Consumables_GE_Values`): `Consumables_FoodTier1`, `Consumables_FoodTier2`, `Consumables_FoodTier3`, `Consumables_Other`

**Alchemy** (CurveTable: `CT_Alchemy_GE_Values`): `Alchemy_Bandages`, `Alchemy_Elixirs`, `Alchemy_Oils`, `Alchemy_Potions`

### Key names

`{Category}_{ItemName}_{Tier}_{Stat}`, such as `Food_Dough_BurritoBeans_T03_Duration`.

### Common stats per food item

- `Duration`: how long the buff lasts, in seconds (900 or 1800 for most food)
- `MaxHealth`: max health buff (37.5 or 160 for most food)
- `MaxStamina`, `StaminaRegenRate`: stamina buffs (0 in the game)
- `Strength`, `Agility`, `Precision`, `Mastery`, `Vitality`, `Endurance`, `Mobility`, `Fortitude`: attribute buffs, on the items that have them

### Example entries

```ini
[Food_Dough]
Food_Dough_BurritoBeans_T03_Duration = 1800
Food_Dough_BurritoBeans_T03_Fortitude = 20
Food_Dough_BurritoBeans_T03_MaxHealth = 160
Food_Dough_BurritoMeat_T02_Duration = 1800
Food_Dough_BurritoMeat_T02_Mastery = 10
Food_Dough_CornCasabe_T02_Duration = 900
```

---

## windrose_plus.gear.ini

Armor sets, set bonuses and jewelry effects. CurveTable: `CT_Armor_GE_Values`, and `CT_JewelryGEValues` for `Necklaces` and `Rings`.

**18 sections, 110 settings.**

### Sections

**Armor sets**: `Armor_Bandit`, `Armor_Brigant`, `Armor_Conquistador`, `Armor_ConquistadorLegacy`, `Armor_Flibustier`, `Armor_Mercenary`, `Armor_Pikeman`, `Armor_Starter`, `Armor_Vanilla`

**Set bonuses**: `Bandit_SetBonus`, `Conquistador_SetBonus`, `Flibustier_SetBonus`, `Mercenary_SetBonus`, `Pikeman_SetBonus`, `Vanilla_SetBonus`

**Jewelry**: `Jewelry`, `Necklaces`, `Rings`

### Key names

Armor: `Armor_{Set}_{Slot}_Armor`, where the slot is `Feet`, `Hands`, `Head`, `Legs`, `Torso`.

### Example entries

```ini
[Armor_Bandit]
Armor_Bandit_Feet_Armor = 0
Armor_Bandit_Hands_Armor = 0
Armor_Bandit_Head_Armor = 0
Armor_Bandit_Legs_Armor = 0
Armor_Bandit_Torso_Armor = 0
```

---

## windrose_plus.entities.ini

Stats of creatures, enemies and bosses, on land and at sea. CurveTable: `CT_CharactersAttributes` for land and `CT_ShipAttributes` for the `Naval_` sections. Values are absolute.

**91 sections (73 land, 18 naval), 1,401 settings.**

### Land entities (73)

Creatures: `AlphaWolf`, `Boar`, `BoarCharger`, `BoarF`, `BoarFriendLvl2`, `BoarMega`, `Crab`, `Crab_Drowned`, `Crocodile`, `CrocodileCorrupted`, `CrocodileFriend`, `CrocodileWhite`, `Deer`, `Dodo`, `DodoF`, `GoatBig`, `GoatF`, `GoatM`, `Heron`, `Jaguar`, `Wolf`, `Wolf_Ashen`, `Wolf_Ashen_Alpha`

NPCs: `BlackBeard_Heavy_Hooker`, `BlackBeard_Heavy_Marauder`, `BlackBeard_Regular_*` (5 types), `EnglishOfficer`, `EnglishSoldier_*` (2 types), `SenkamatiCorrupted_*` (6 types)

Bosses: `BossIsrael_{1-3}pl_{Easy,Normal,Hard}` (9 variants), `BossToad_{1-3}pl_{Easy,Normal,Hard}` (9 variants), `Boss_Boatswain_{1-3}pl_{Easy,Normal,Hard}` (9 variants)

Other: `Boneman`, `Boneman_Range`, `Drowned_Armored`, `Drowned_Naked`, `Drowned_Spitter`, `Dummy`, `Zombie`

### Naval entities (18)

`Naval_Boar`, `Naval_Crab`, `Naval_Crocodile`, `Naval_CrocodileWhite`, `Naval_Deer`, `Naval_Dodo`, `Naval_DodoF`, `Naval_Dummy`, `Naval_EnglishOfficer`, `Naval_EnglishSoldier_Halberd`, `Naval_EnglishSoldier_Saber`, `Naval_FeralFist`, `Naval_FeralMace`, `Naval_FeralMachete`, `Naval_FeralSaber`, `Naval_Hero`, `Naval_Jaguar`, `Naval_Mosquitos`

### Common stats per entity

Most land entities have these. Some have more, such as weaknesses (`PierceWkn`, `SlashWkn`) or a boss's resistances, and `Naval_` sections have fewer; `windrose_plus\config\windrose_plus.entities.default.ini` lists every one.

| Key | Example (AlphaWolf) | Description |
|-----|---------------------|-------------|
| `Armor` | `25` | Armor value |
| `AttackPwr` | `240` | Attack power |
| `DefencePwr` | `240` | Defense power |
| `Health` | `2240` | Current health |
| `MaxHealth` | `2240` | Maximum health |
| `MaxPosture` | `80` | Maximum posture |
| `MaxStamina` | `100` | Maximum stamina |
| `Posture` | `0` | Starting posture |
| `PostureRegRate` | `10` | Posture regen rate |
| `Stagger` | `0` | Starting stagger |
| `StaggerDefence` | `3` | Stagger defense |
| `Stamina` | `100` | Current stamina |
| `StaminaRegRate` | `75` | Stamina regen rate |

In the game's files the name is `{EntityName}_{Stat}`, such as `AlphaWolf_Armor`.

### Bosses

Bosses have separate sections per player count and difficulty: `BossToad_2pl_Hard` is the toad for two players on Hard.
