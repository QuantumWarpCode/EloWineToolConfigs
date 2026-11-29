# EloWineToolConfigs

Path-free, shareable configuration records for EloWineTool. Nothing in this repository stores personal paths, private launcher database IDs, account IDs, credentials, secrets or real library data. Public Steam app IDs used as match keys are intentional. EloWineTool resolves local configs when a record is inspected or applied.

## Known launcher configs

`known-configs/*.json` uses the `elowinetool-known-config` v1 format. Each record describes:

- `launcher`: which local launcher adapter to use. `lutris` and `steam` are implemented.
- `match`: generic match lists. Every supplied group must match; entries inside a group are alternatives. Names are compared exactly, ignoring case only. Lutris supports `names`, `slugs` and `runners`; Steam supports `names` and `appids`.
- `settings`: portable settings for that launcher. Lutris supports `wine_version`, `dxvk`, `vkd3d`, `fsync`, `esync` and `env`; Steam supports `compat_tool`. Lutris `env` keys are merged into the target runner-options section, preserving unrelated variables.

Importing is inert and stores only the record in EloWineTool's local state. Both `info` and `apply` resolve local configs; applying previews the diff, backs up each file and requires confirmation. The same workflow is available in the CLI (`ewt known-configs ...`) and the GUI (**Config → Known configs**).

```sh
ewt known-configs import known-configs/lutris-ea-app-stable-proton.json --dry-run
ewt known-configs import known-configs/lutris-ea-app-stable-proton.json --yes
ewt known-configs info lutris-ea-app-stable-proton
ewt known-configs apply lutris-ea-app-stable-proton --dry-run
ewt known-configs apply lutris-ea-app-stable-proton --yes

ewt known-configs import known-configs/steam-civ-vi-proton-experimental.json --dry-run
ewt known-configs import known-configs/steam-civ-vi-proton-experimental.json --yes
ewt known-configs info steam-civ-vi-proton-experimental
ewt known-configs apply steam-civ-vi-proton-experimental --dry-run
ewt known-configs apply steam-civ-vi-proton-experimental --yes
```

### Included records

- `lutris-ea-app-stable-proton`: pins the shared EA App, Need for Speed Unbound, Need for Speed Hot Pursuit Remastered and Need for Speed Most Wanted Lutris entries to `GE-Proton11-14-x86_64` after the EA background service regression in GE-Proton11-15. Both trademarked and plain game names are accepted, along with each game's path-free Lutris slug.
- `steam-civ-vi-proton-experimental`: forces Steam to run app 289070 with `proton_experimental` instead of the outdated native Linux binary.
