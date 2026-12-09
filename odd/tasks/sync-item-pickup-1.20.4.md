# Sync item pickup and animations into 1.20.4

Objective: bring the 1.20.1 work since the last sync (item pickup and the riskofrain_items carrier integration, melee wind-ups and walk animations, carried item brightness, Wisp render scale, the Forge dev mixin fix, sounds without streaming) into the 1.20.4 branch, on Fabric and NeoForge.
Branch: `1.20.4-sync-item-pickup` (from `origin/1.20.4` at `4ec62d2`, merging `origin/1.20.1`, no fast-forward); push, PR and the target branch are the user's decisions. Delivery: ask-on-risk. Test runner: none; checks are `./gradlew build`, `:fabric:runServer` / `:neoforge:runServer` and in-game manual tests.

## Specs

User request (2026-12-08): "Hecho el merge, arrancá con el punto 6" (changelog retargeted to 1.20.4), after the branch strategy of the port: "Las features nuevas van incluso a la 1.20.1" and merged forward.

- S1. Every 1.20.1 feature behaves the same on 1.20.4 with Fabric and NeoForge: item pickup, carriers, melee animations, walk animations, sounds.
- S2. riskofrain_items 2.1.0 or newer stays an optional dependency: compile-only, never bundled; Fabric `suggests`, NeoForge `type="optional"` with `[2.1.0,)`. Without it the mobs boot and work as before.
- S3. No `forge/` directory remains; the dev items jar is loaded from `neoforge/libs/` (git-ignored) in the dev runs.
- S4. The production jars reference only the mobs mixin config.
- S5. The changelog top section targets 1.20.4 (Fabric & NeoForge) and keeps the new Unreleased entries.

## Tasks

| ID | Specs | Route | Status | Evidence / commit |
|----|-------|-------|--------|-------------------|
| T1 | S1, S3, S5 | single writer | done | Merge of `origin/1.20.1`; conflicts in `CHANGELOG.md`, `neoforge/build.gradle`, `neoforge/src/main/resources/META-INF/mods.toml`; README, `.gitignore` and the `common/build.gradle` message translated from forge to neoforge. |
| T2 | S1 | single writer | done | `getPerceivedTargetDistanceSquareForMeleeAttack` was back in the new melee reach checks (Beetle, Lemurian, Stone Golem); replaced by `distanceToSqr(target)`. Build green. |
| T3 | S2, S4 | single writer | done | Items jars built from the `1.20.4` branch of riskofrain_items and copied to `fabric/libs/` and `neoforge/libs/`. Production manifest has no `MixinConfigs`; mods.toml and fabric.mod.json list items as optional. |
| T4 | S1, S2 | single writer | done | Fabric and NeoForge dedicated servers reach `Done`; a Lemurian picks up a dropped crowbar (`riskofrain_items:CarriedItems` filled); Beetle and Stone Golem melee hit a wandering trader; both boot without the items jar. |

## Log

- L1 (2026-12-08): The Loom `neoForge {}` extension (architectury-loom 1.10) has no `mixinConfig`, unlike `forge {}`, so the dev mixin fix from `forge/build.gradle` was dropped: the `loom` block and the jar manifest override are not needed. NeoForge dev runs load the items mixin config from the `[[mixins]]` of the items jar mods.toml (no mixin error, items mixins apply), and the production manifest has no `MixinConfigs` at all.
- L2 (2026-12-08): The `forge:display_test` extension of the 1.20.1 mods.toml was not carried over: the 1.20.4 mods.toml never had it.
- L3 (2026-12-08): No mobs mixin changed on 1.20.1 since the last sync (only `MinecraftServerMixin`, already on 1.20.4), so no mixin target needed rechecking.
- L4 (2026-12-08): `common/build.gradle` still reads the compile-time items jar from `fabric/libs/`; a missing jar fails the configuration, so the no-items boot test pointed it temporarily at a copy outside the repo and restored it.
- L5 (2026-12-08): Smoke results. Fabric: Lemurian carried the crowbar, Beetle took a wandering trader from 20 to 10, Stone Golem killed it. NeoForge: Lemurian carried the crowbar, trader 20 to 7.5 (Beetle) and 20 to 6.0 (Stone Golem). Boot without items: Done on both, only the world notes the missing items pack or mod. Old 1.20.1 forge run files were moved out of the repo to `../riskofrain_mobs-forge-1.20.1-local`.
- L6 (2026-12-09): User in-game tests on 1.20.4 with riskofrain_items 2.1.0: NeoForge "Todo ok en NeoForge", Fabric "Todo ok en Fabric también".
