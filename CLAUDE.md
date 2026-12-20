# CLAUDE.md: BPR Christmas fork of MCA Reborn

This repository is a **private-server fork** of MCA Reborn (Minecraft Comes Alive), made for a small creative-mode Christmas server called **"A Very BPR Christmas"**. It adds Christmas-themed villager jobs and activities. The owner knows modded Minecraft well but is new to building mods. Explain each step briefly, and **check with the owner before anything irreversible**: pushing, force-pushing, deleting, installing software, or publishing.

## Context

- **Upstream:** https://github.com/Luke100000/minecraft-comes-alive (remote `upstream`, fetch-only; its push URL is deliberately invalid).
- **Fork:** https://github.com/veixqq/minecraft-comes-alive (remote `origin`). Public, under GPL-3.0.
- **Working branch:** `bpr-christmas`, based on the tag **`7.8.4+1.21.1`** (commit `a499ca9f0`).
  - The live server ran 7.8.2. 7.8.3 and 7.8.4 change no saved data and add no data fixers; they're pathfinding, rendering and relationship fixes.
  - The tag `8.1.7+1.21.1` is **mislabelled**. It's on the `26.1.2` branch and targets Minecraft 26.1.2 with Java 25. Never base work on it.
- **Target:** Minecraft 1.21.1, NeoForge 21.1.268, Java 21 (Temurin: `C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot`).
- **Only the NeoForge build matters.** The project is multi-loader (`common/`, `neoforge/`, `fabric/`). Shared code goes in `common/`; keep the Fabric module compiling, but don't test on it.
- **Client:** Modrinth app instance `C:\Users\Tabris\AppData\Roaming\ModrinthApp\profiles\A Very BPR Christmas`. The dev copy for testing is "BPR MCA Dev".
- **Server:** hosted on WinterNode, same NeoForge version. Files are uploaded over SFTP (WinSCP); there's no shell access.
- **Other mods in the pack:** Create 6.0.10, Sinytra Connector plus Forgified Fabric API (Axiom runs through Connector), Lithium, ModernFix, FerriteCore, Distant Horizons 3.3.3, and Iris + Sodium on clients.
- **Performance baseline:** 20 TPS, median tick 3–7 ms. **MCA villagers already take about 32% of server tick time.**

## Codebase map

- Java root: `common/src/main/java/net/conczin/mca/` (mod id `mca`).
- Chores: `entity/ai/brain/tasks/chore/` (`AbstractChoreTask`, `ChoppingTask`, `FishingTask`, `HarvestingTask`, `HuntingTask`).
- Brain: `entity/ai/brain/VillagerBrain.java` and the tasks under `entity/ai/brain/tasks/`.
- Saved data and data fixers: `server/world/data/` and `datafix/McaDataFixers.java`.
- Data files: `common/src/main/resources/data/mca/`. Subfolders: `dialogues`, `gifts`, `building_types`, `mca_names`, `skins`, `hair_layers`, `tasks`, `tags`, `loot_table`, `recipe`, `advancement`.
- **Our code goes in `net.conczin.mca.bpr`**, under `common/src/main/java/net/conczin/mca/bpr/`.

## Project rules (always)

### Additive only
- New code goes in its own package: `net.conczin.mca.bpr`.
- Touch MCA's existing files only where hooking in is unavoidable.
- Mark every change to an existing upstream file with a `// BPR:` comment (`# BPR:` in properties or TOML; for JSON, which has no comments, note it in `BPR-CHANGELOG.md`). This keeps upstream merges easy.

### Save compatibility is critical
The live world has MCA villagers in it.
- Never rename or remove existing saved-data fields, registry IDs or data formats.
- New saved data must have safe defaults, so villagers saved before the change load correctly. Read every new NBT key with a fallback, for example `tag.contains(key) ? … : default`.
- Store new data under its own namespaced key (for example a `bpr` sub-compound), so removing the fork later leaves the world loadable. Unknown NBT is ignored; unknown blocks and items get dropped, so warn the owner before a feature adds blocks that players will place.
- Never add or bump MCA's data fixer schema.

### Performance budget
- New behaviours run on cooldowns or timers (every N ticks with random jitter), never every tick.
- No large-area block scans. Keep searches small, bounded and cached.
- Prefer one villager doing something occasionally over every villager doing it all the time.
- **Measure each feature's cost** (spark profiler, or timing in a dev world with many villagers) and report it to the owner.

### Both sides must match
- The server and every client need the **identical jar**.
- Version builds as `<base>-bpr.N`, for example `7.8.4+1.21.1-bpr.1`. Bump N for every build the owner deploys.
- **How versioning works here:** `build.gradle` takes the version from `git tag --points-at HEAD`; with no tag it falls back to `1.21.1-SNAPSHOT`. To make a release build, commit, run `git tag 7.8.4+1.21.1-bpr.N`, then build. The jar comes out as `neoforge/build/libs/mca-neoforge-7.8.4+1.21.1-bpr.N.jar`. Never put two tags on the same commit, because the version string would break.
- Never hand over a `-SNAPSHOT` jar for deployment.

### Licence
Keep the GPL-3.0 headers and the `LICENSE` file. The fork stays public on GitHub.

### Git
- Make small, focused commits on `bpr-christmas`.
- **Never push to upstream.** Never force-push without asking.
- Ask before pushing commits or tags to `origin`.

### Data first
If something can be done with MCA's data files (dialogue, gifts, building types, names, clothing) instead of code, do that.

## Building

Java 21 must be on PATH. If a shell started before Temurin was installed, set it first:

```powershell
$env:JAVA_HOME = [Environment]::GetEnvironmentVariable('JAVA_HOME','Machine').TrimEnd('\'); $env:Path = "$env:JAVA_HOME\bin;$env:Path"
```

- Full build: `.\gradlew.bat build`. The NeoForge jar appears in `neoforge/build/libs/`.
- NeoForge only: `.\gradlew.bat :neoforge:build`.
- Dev client: `.\gradlew.bat :neoforge:runClient`.

## Testing and delivery, for every feature

1. Test with `runClient` in a **new test world**.
2. Test in a **copy** of the Modrinth instance ("BPR MCA Dev"), with the full modpack plus the new jar, on a **copy** of the world. Check that existing villagers load and behave normally.
3. Give the owner a deploy checklist:
   - the exact jar to upload;
   - remove the old MCA jar from the `mods/` folder on the server **and** every client;
   - **back up the server world first**;
   - what to watch for in the logs.
4. Record every change and build number in `BPR-CHANGELOG.md`.
