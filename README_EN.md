# 14km-StoreRobbery – FasterMP Edition v0.2.1 Beta

**Native FasterMP Luau port — external Inventory / Jobs integration, NO built-in wallet, NO built-in job database.**

This is an **integration-ready beta**, not a drop-in plug-and-play integration with every inventory or dispatch. It has not yet been tested on a live FasterMP server. The included adapter contract must be implemented for your installed resources. Until then the server will refuse robberies and exchanges rather than grant fake or duplicate money.

## 1. What is included?

- Cashier mouse lockpick NUI and safe dial NUI, followed by a collection progress bar.
- Cashier requires a `lockpick` inventory item; safe needs no lockpick.
- Configurable Dirty Cash Roll item rewards; configurable exchange of rolls for the `money` item.
- Owner/admin `/sredit` editor for cashier, safe, and **one exchange location**. Exchange is a location marker, **not an NPC ped model** (ped spawning is unverified here).
- Five-minute shared store cooldown after success; no cooldown for a failed attempt. Optional cashier-first safe access.
- Built-in police temporary map marks and `/srrespond`; optional external dispatch provider.
- Built-in `target` input action (proximity) or optional external Target provider.
- Resource-local persistent **store locations, exchange location and store cooldowns only**, via FasterMP `store.set`. No stored player money, inventory, jobs, grades or duty flags.

## 2. Files you edit

| File | Purpose |
|---|---|
| `shared/config.luau` | Every gameplay option, item IDs and the names of integration provider resources/functions. |
| Your inventory provider resource | Implement 5 exported functions using FasterMP `provide`: `HealthCheck`, `HasItem`, `GetItemCount`, `GrantRobbery`, `Exchange`. |
| Your jobs provider resource | Implement `HealthCheck` and `GetJob`. |
| Your dispatch resource (optional) | Implement `HealthCheck` and `SendRobbery`, set dispatch mode `external`. |
| Your Target resource (optional) | Implement `RegisterRobberyPoints` on the **client**; set target mode `external`. |
| `ui/*.css` | Optional visual customization. |

**Important:** An empty `Resource` in `Config.Integrations.Inventory` or `.Jobs` intentionally disables robbery/exchange. The resource contains NO internal test inventory/role mode.

## 3. Install

1. Extract the folder `14km-StoreRobbery-FasterMP` into your FasterMP server's `resources/` directory, with `resource.toml` directly inside that folder.
2. Make sure your inventory and jobs resources are started and expose the bridge functions in section 4.
3. Edit `shared/config.luau` (example values below). Register the item IDs `lockpick`, `dirty_cash_roll`, and `money` in YOUR actual inventory. Your inventory is responsible for the item images and limits.
4. In your FasterMP server console: `refresh` then `start 14km-StoreRobbery-FasterMP`. See the startup line `FasterMP robbery external integrations: READY`.
5. As an authorized admin, use `/sredit` to configure cashier and safe points and the single exchange location. If you use an external owner permission provider, configure that first.
6. Test on a **private** server, with an inventory-backed player who has a lockpick and a second player with the police job.

Example configuration:

```lua
Config.Integrations.Inventory.Resource = "my_inventory"
Config.Integrations.Jobs.Resource = "my_jobs"
Config.Integrations.Dispatch.Mode = "builtin" -- or "external"
Config.Integrations.Target.Mode = "builtin" -- or "external"
Config.Rewards.item = "dirty_cash_roll"
Config.Items.lockpick = "lockpick"
Config.Items.dirtyCash = "dirty_cash_roll"
Config.Items.cash = "money"
```

The provider resource names are **examples**; replace them with the EXACT running resource folder names.

## 4. Provider API contract: Mandatory Inventory

Native FasterMP resources use `provide("FunctionName", function(...) ... end)` in the providing resource, and `call("resource_name", "FunctionName", ...)` in the consuming resource. Calls are **synchronous on the same side**, and cannot yield. `server.luau` calls the providers through `bridge/integrations.luau`. No networking from a client can directly add money.

Your **existing inventory server resource** must export:

| Function | Signature | Required return | What it must do |
|---|---|---|---|
| `HealthCheck` | `()` | `true` | Confirm provider is initialized and the underlying inventory store is usable. |
| `HasItem` | `(playerId, itemName, quantity)` | `true` or `false` | Read item quantity securely from inventory; no client claims. |
| `GetItemCount` | `(playerId, itemName)` | Nonnegative integer | Read the real quantity. Required when opening the exchange menu. |
| `GrantRobbery` | `(playerId, rewardItem, amount, requiredItem, requiredQuantity, consumeRequired, receiptId)` | `true` ONLY if committed; otherwise `false, "reason"` | **Atomic, idempotent transaction**: check required lockpick and capacity, optionally consume lockpick, add reward and persist receipt in one transaction. An empty required item means no lockpick check (safe). |
| `Exchange` | `(playerId, fromItem, fromQuantity, toItem, toQuantity, receiptId)` | `true` ONLY if committed; otherwise `false, "reason"` | **Atomic, idempotent transaction**: remove rolls and add cash; persist receipt in the same commit. |

`receiptId` is a unique, server-generated string. The inventory provider MUST remember completed receipts durably: if an identical receipt is repeated, return `true` without adding items again. On `false`, **neither side may change**. If your inventory API supports only two separate operations `RemoveItem` and `AddItem` without a transaction or robust rollback, **do not expose a fake atomic provider**; implement a real transaction at the inventory/database layer first.

**Contract example** (not working without replacing the placeholders): `examples/PROVIDER_CONTRACT.luau.txt`. The example is documentation, NOT included in the manifest and NOT started as a provider. Copy the relevant functions into your actual inventory resource and connect them to its verified API.

For player identity, `playerId` is the online FasterMP ID; your inventory adapter should resolve that ID to its own persistent identifier. Use the same data that your inventory normally uses — do not create a separate robbery wallet.

### Inventory behavior

- On cashier start, `HasItem(id, lockpick, 1)` must return true.
- On cashier completion, `GrantRobbery` re-checks item ownership and may consume the lockpick if `Config.Cashier.consumeLockpick = true`.
- On safe completion, `requiredItem=""`, `requiredQuantity=0`.
- The server sends the success message and applies store cooldown **only after** the inventory provider returns `true`.
- If the provider fails, the attempt is cancelled without reward/cooldown. Providers must guarantee that `false` means *no partial change*.
- Exchange UI reads real Dirty Cash Roll count via `GetItemCount` on the server. Exchange runs through `Exchange` on the server; it never maintains local player balances.

## 5. Provider API contract: Mandatory Jobs

Your **existing jobs server resource** must export:

```lua
provide("HealthCheck", function() return true end)
provide("GetJob", function(playerId)
  -- Replace this placeholder with an authoritative server-side job query.
  return { name = "civilian", duty = false }
end)
```

The result MUST have a string `name` and boolean `duty`. E.g. `{name="police", duty=true}`, `{name="sheriff", duty=false}`. Map other names in `Config.Police.jobNames`. The script counts **only on-duty** officers when `Config.Police.onDutyOnly=true`; only authorized police receive built-in reports and may use `/srrespond`. If the player has no valid job, the bridge treats them as ineligible for police privileges.

Do not set every player to `police` in this function! The displayed example `civilian` is safe only as a placeholder while you implement the real lookup. The `HealthCheck` should not return true until the provider really has the required data.

## 6. Dispatch options

**Built-in** (default): `Config.Integrations.Dispatch.Mode = "builtin"`. The server checks police jobs from the Jobs provider and sends temporary in-game marks only to on-duty police/sheriff. No automatic GPS navigation; `/srrespond` responds to the newest active report. Marker styles follow the FasterMP native map API, not ZEX's custom sprite.

**External**: add the following to your dispatch provider server resource:

```lua
provide("HealthCheck", function() return true end)
provide("SendRobbery", function(report)
  -- Forward to your actual dispatch resource (this is a placeholder).
  -- report = {id, storeId, kind, label, coords={x,y,z}, expires}
  return false, "not connected"
end)
```

Then set:

```lua
Config.Integrations.Dispatch.Mode = "external"
Config.Integrations.Dispatch.Resource = "my_dispatch"
Config.Integrations.Dispatch.HealthCheck = "HealthCheck"
Config.Integrations.Dispatch.Send = "SendRobbery"
```

The external provider becomes responsible for notifications/marks (built-in notifications are not sent in external mode). The external `SendRobbery` must return `true` after accepting the report. `/srrespond` still uses the internal recent reports and only marks the position in FasterMP's map. External dispatch must implement its own desired interface; there is **no universal dispatch API**.

## 7. Target options

**Native (default):** `Config.Integrations.Target.Mode="native"`. On FasterMP builds supporting the server-side `target.add` API, cashier, safe and exchange locations become native ALT target actions, server-owned and validated again at robbery/exchange time. If the host does not expose `target.add`, the proximity prompt is used automatically.

**Built-in:** `Config.Integrations.Target.Mode="builtin"`. While near an editable cashier/safe/exchange location, press the FasterMP `target` input action; this is a basic proximity prompt, **not a third-party targeting eye**.

**External**: your client-side target resource must expose `RegisterRobberyPoints(points, onSelect)` using `provide`. The array `points` has entries `{storeId, kind, label, coords={x,y,z}}` with `kind` equal to `cashier`, `safe`, or `exchange` (exchange uses no storeId). `onSelect(storeId,kind)` must be invoked **only from a player interaction**. Each registration **replaces** previously registered points from this resource; do not duplicate them on updates. Example:

```lua
provide("RegisterRobberyPoints", function(points, onSelect)
  -- Replace this with your target system registration and cleanup.
  -- On cashier selection: onSelect(point.storeId, "cashier")
  -- On safe selection: onSelect(point.storeId, "safe")
  -- On exchange selection: onSelect(nil, "exchange")
  return false, "not implemented"
end)
```

Then configure:

```lua
Config.Integrations.Target.Mode = "external"
Config.Integrations.Target.Resource = "my_target"
Config.Integrations.Target.Register = "RegisterRobberyPoints"
```

This is a **client-side** `call`, unlike inventory/jobs/dispatch on the server. Keep the target client resource running; FasterMP callable function references become invalid if the providing resource stops. On the server, robbery/exchange distance, session, timing and rewards are still validated independently of any Target provider.

## 8. Owner permission options

Default `Config.Integrations.Permissions.Mode="fastermp_admin"` uses FasterMP's server `is_admin` check, not a ZEX `owner` job rank. If you require a custom **owner-only** rank, use `Mode="external"`, select your resource and implement `provide("IsOwner", function(playerId) ... return true/false end)` server-side. Only `/sredit` and editor changes use this check. No client-only security check is trusted.

## 9. Configuration reference

In `shared/config.luau`:

- `Brand`, `Language` (`en`/`ar`), `UI.sound`, `UI.reducedMotion` — appearance.
- `Stores` — default cashier/safe coordinates. `/sredit` saves edited stores through FasterMP resource storage.
- `InteractionDistance`, `ChallengeSeconds`, `MinChallengeSeconds`, `Collection.cashier`, `Collection.safe` — interaction, minigame and collection timing.
- `RequireCashierBeforeSafe`, `SafeUnlockSeconds`, `CooldownSeconds` — access rules and success cooldown.
- `Cashier.requireLockpick`, `Cashier.consumeLockpick` — lockpick requirement and consumption.
- `Rewards.item`, `Rewards.cashierMin/max`, `Rewards.safeMin/max` — item IDs and quantities.
- `Items.lockpick`, `Items.dirtyCash`, `Items.cash` — exact IDs in your actual Inventory.
- `Police.minimum`, `Police.onDutyOnly`, `Police.blockPolice`, `Police.blipSeconds`, `Police.jobNames` — police requirements and notification access.
- `Exchange.enabled`, `Exchange.rollValue`, `Exchange.feePercent`, `Exchange.maxTransaction` — money exchange.
- `Animation.safeDict` and `Animation.safeClip` — optional compatible animation (not confirmed on every FasterMP build).
- `Integrations.Inventory`, `.Jobs`, `.Permissions`, `.Dispatch`, `.Target` — external provider names/methods/modes.

## 10. Commands

- `/sredit` — robbery locations and exchange editor (FasterMP admin or configured owner provider).
- `/srrespond` — police-only marker for most recent active robbery report. Requires on-duty authorized job from the Jobs provider.

**Removed:** `/srrole`, `/srduty`, `/srinventory`, `/srgive`. Those belonged to the old internal test economy and jobs, which are now entirely removed.

## 11. Step-by-step acceptance test

1. Start the resource with both mandatory providers **unconfigured**. Console must say `NOT READY`, and robberies must refuse to begin. This is intentional.
2. Configure Inventory and Jobs resource names; implement their `provide` functions. Restart them, then restart StoreRobbery. Console should say `READY`.
3. Give the player a lockpick using **your real inventory**, NOT a robbery command.
4. Use `/sredit` to create and enable a store and set cashier/safe points. Set one exchange location.
5. Try the cashier with no lockpick (must refuse); then with one (must allow lockpick minigame).
6. Fail a minigame (no cooldown). Succeed (reward must appear in your real Inventory, never in a local wallet).
7. Try the safe (no lockpick required; optionally cashier-first). Confirm separate reward and cooldown.
8. Exchange rolls: original rolls must be removed and `money` credited in the **same real Inventory** transaction. Try with no rolls and with insufficient inventory space.
9. Two players try the same register simultaneously: only one active attempt. Repeat a completed receipt in your inventory adapter test to verify no duplicate reward.
10. Give another player an on-duty `police` or `sheriff` job through **your job system**; confirm only that player sees a temporary built-in mark and can use `/srrespond`. Verify a civilian cannot use it.
11. Restart the resource: stores, exchange location and store locks should survive; item balances and jobs should remain solely in the external providers.
12. If using external Target/Dispatch, repeat the tests with those modes enabled. Do not assume APIs without verifying the provider.

## FasterMP references

- https://fastermp.app/docs/scripting
- https://fastermp.app/docs/scripting/manifest
- https://fastermp.app/docs/scripting/shared (server-wide `emit` and `call`/`provide`)
- https://fastermp.app/docs/scripting/all/shared (`call`, `provide` exact semantics)

**Compatibility warning:** This resource has been statically validated and mock-tested, but **has not been executed on a live FasterMP server** in this environment. Changes to an unknown third-party Inventory/Jobs API cannot be automatically validated until the specific provider and version are supplied.


## FasterMP API audit and v0.2.1 changes

Compared against the FasterMP official scripting reference on 29 December 2026:
- The `resource.toml` manifest, Luau scripts, native NUI API, `net.on/emit`, `store.get/set`, `map.marks`, `input.action_pressed`, `call/provide`, `anim.play`, `npc.create` and `target.add` have documented signatures.
- Cashier-first safe permissions are now **consumed after the first successful safe robbery**, so a player cannot bypass store-wide cooldown repeatedly while the right is active. Failed attempts retain the right until it expires.
- A single stationary exchange NPC is requested via `npc.create` at the location set in `/sredit`. It has no scenario or animation. The model defaults to `g_m_m_fap_02`, which is a GTA V name and **is not confirmed to exist in FasterMP's GTA VI ped list**. If creation fails, the server logs a warning and the exchange location remains interactive using a native zone or the built-in prompt. Set `Config.ExchangeNpc.model` to a valid FasterMP ped model name/hash for your installation.
- Native FasterMP ALT-target actions are now supported with `Target.Mode="native"`, using `target.add` for store points and the exchange NPC or location. Native targets are recreated after store/NPC edits and cleaned up when the resource stops. The proximity prompt remains the fallback on hosts missing the newer API.
- This audit verifies documented API compatibility **but not execution on a real FasterMP server**. Inventory and Jobs provider implementations are still REQUIRED; none are bundled. Test the entire transaction lifecycle against those real external resources before a public release.

### Update-specific configuration

```lua
Config.ExchangeNpc = { enabled = true, model = "g_m_m_fap_02" }
Config.Integrations.Target.Mode = "native" -- native | builtin | external
```

Native models vary between platforms and builds. The NPC will not walk or animate; its visible appearance depends on the game supporting the configured ped. If the target API is unavailable, clients fall back to pressing their `target` input action near the interaction points.

### Security limitation: client minigames

As with other client-side minigames, the success event is provided by the client's UI and cannot be cryptographically proven by the server. The server enforces proximity, minimum duration, session token, item checks and idempotent provider transactions. Do not interpret these checks as foolproof anti-cheat. Owners should set realistic rewards and monitor inventory-provider transaction logs.
