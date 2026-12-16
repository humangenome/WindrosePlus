# Storage hook research

Chest locking is not possible with Windrose+ today. Mods can see that a storage changed, but nothing tells them who is opening it or lets them refuse. A full dump of the game's classes confirmed it: opening, taking and moving items run in compiled game logic with no function a mod can call ([#56](https://github.com/HumanGenome/WindrosePlus/issues/56)).

The notes below are for modders who want to look again after a game update.

## Findings

Dedicated-server UE4SS can register many R5 hooks successfully, including `/Script/R5.*` functions and at least one Blueprint path under `/Game/...GC_InteractNotification...:OnExecute`.

Some Blueprint/game functions are not hookable during initial mod load. In one storage test, `GC_InteractNotification:OnExecute` first failed with `UFunction::Func: 0x0`, then registered after a delayed rescan. Mods should use `WindrosePlus.API.registerHookWhenAvailable` when probing functions that may appear during or after world load.

Client UI, HUD, HFSM, and inventory view-model classes appear quiet on dedicated servers. Hooks such as `R5HUD:LaunchHFSM`, `R5HUD:TriggerHFSM`, `R5SC_Default:GetViewModel`, and `R5BaseInventoryVM:*` registered but did not fire during storage testing. Server-side mods should not expect the client inventory UI path to execute on the dedicated server.

The reliable server-side storage signals found so far are:

```text
/Script/R5.R5BuildingCenterStorageComponent:OnInventoryViewChanged
/Script/R5.R5ProximityStorageComponent:OnStorageComponentChanged
```

`R5BuildingCenterStorageComponent:GetOuter()` resolves to the actual `BP_BuildingBlock_BuildingCenterT01_C` actor, including world location. That makes it useful for mapping storage centers to world/building actors.

`R5ProximityStorageComponent` lives under `BP_R5PlayerState_C`, so proximity storage changes can be associated with a player-state object.

Observed storage callbacks had `arg_count = 0` and did not expose item, quantity, player, or action payloads. They should be treated as observer/update notifications, not as "can this player access this storage?" or "can this item move?" authorization hooks.

## Tools for looking further

Use delayed registration for probes that may not be hookable at initial mod load:

```lua
local API = WindrosePlus.API

API.registerHookWhenAvailable(
    "/Script/R5.R5BuildingCenterStorageComponent:OnInventoryViewChanged",
    function(context)
        API.log("debug", "StorageProbe", "building center inventory view changed")
    end,
    { intervalMs = 5000, maxAttempts = 24, logSource = "StorageProbe" }
)
```

These debug commands look for functions that run before an item is opened or moved. The dashboard refuses `wp.peek`; run it from a tool on the server through the command files in `windrose_plus_data\rcon`.

```text
wp.inspect R5BuildingCenterStorageComponent
wp.inspect R5ProximityStorageComponent
wp.fields R5BuildingCenterStorageComponent storage
wp.fields R5ProximityStorageComponent storage
wp.methods R5BuildingCenterStorageComponent access
wp.methods R5BuildingCenterStorageComponent transfer
wp.methods R5ProximityStorageComponent request
wp.peek R5ProximityStorageComponent <field_from_wp_fields>
```

For objects that hang or are unsafe to read from Lua, use the read-only
`WindroseNativeProbe` mod, a separate download on the
[release page](https://github.com/HumanGenome/WindrosePlus/releases):

```text
wp.nativeprobe
```

It writes `windrose_plus_data/native_probe.json` with a complete lightweight
`classIndex`, priority-ordered class/property/function details, and selected
live-object summaries without calling gameplay UFunctions or mutating UObject
state.

Useful filter families to try with `wp.fields` and `wp.methods`:

```text
Can
Try
Request
Server
Open
Access
Use
Interact
Add
Remove
Transfer
Inventory
Storage
Owner
Player
Permission
Lock
```

Current asset-scan candidates worth probing first:

```text
/Game/Gameplay/Character/Player/GameplayAbilities/Interaction/GA_InteractionOption_CollectAllInventory
/Game/Gameplay/Character/Player/GameplayAbilities/Interaction/GA_InteractionOption_CollectFromInventory
/Game/Gameplay/Interaction/Options/DA_InteractOption_CollectAllInventory_CanMoveAllItemsToInstigator
/Script/R5.R5Requirement_CanAddItemFromInventoryItem
/Script/R5.R5BLInventoryView
/Game/UI/System/BP_QuestObserverStorage_SC
/Game/UI/System/HFSM/OverlayUI/ShipMeta/BP_HFSM_ShipInventory
```

Treat the UI/HFSM paths as lower-confidence on a dedicated server. The
gameplay ability and requirement paths are the better candidates for a
pre-transfer gate, but they still need live proof that they fire before state
changes and expose enough context to deny the action.

If a candidate hook fires before storage open or item transfer, the next proof should log:

```text
function path
argument count
argument class/full name values
Context/GetOuter() chain
player-state or controller association
whether returning/overriding can deny the action
```

## What not to build on

Do not ship chest locking based only on `OnInventoryViewChanged` or `OnStorageComponentChanged`. Those callbacks are useful telemetry, but they appear to fire after state/view changes and do not carry enough payload to enforce access safely.

Do not depend on HUD, HFSM, or client inventory view-model hooks for dedicated-server authority. Those paths may be client-only even when UE4SS can register the hook.

Do not change inventory data from these callbacks. Inventory changes end up in players' saves, and a bad one can crash the game.
