# baseLab Reference

Advanced environment, macro, and application details. For setup and first runs, see [README.md](README.md).

## Locked environment maintenance

`environment.yml` declares the dependencies; `environment-linux-64.lock` records the exact conda packages used locally and in Linux CI. The run script stops if the manifest or installed conda packages do not match the lock. Check without building with `./scripts/run-micromamba.sh check`.

To replace a mismatched environment, first save anything you need from it. These commands remove the entire named environment, including packages you added:

```bash
micromamba env remove -n geant4-baseLab
./scripts/run-micromamba.sh setup
```

After intentionally changing `environment.yml`, regenerate the lock on Linux x86-64 using a fresh temporary solve. Review and commit both files:

```bash
tmp="$(mktemp -d)"
micromamba create -y -p "$tmp/env" -f environment.yml
{
  printf '# Generated from environment.yml for linux-64.\n'
  printf '# environment.yml sha256: %s\n' "$(sha256sum environment.yml | awk '{print $1}')"
  printf '@EXPLICIT\n'
  micromamba list -p "$tmp/env" --explicit --md5 | grep '^https\?://'
} > "$tmp/environment-linux-64.lock"
mv "$tmp/environment-linux-64.lock" environment-linux-64.lock
micromamba env remove -y -p "$tmp/env"
rmdir "$tmp"
```

Run these commands in a shell with `set -e` and `set -o pipefail` so a failed solve or export does not replace the lock. Lock verification checks conda package records, not changes made by pip or manual edits inside an environment.

Builds, runs and `exec` commands use `scripts/run-isolated.sh` to clear inherited compiler, library, Geant4 dataset, ROOT, CMake and Python paths before activating the lab environment. Operating-system libraries are still required. An interactive shell or a direct `micromamba run` can reintroduce settings from the user's shell.

## Sample shell and end-cap tuning

The base sample geometry uses a cylindrical shell with a dedicated end-cap scorer. The shell material is used for the wall, and the end cap is a separate thin `G4Tubs` sensitive volume that is scored independently from the shell body.

Example geometry commands before `/run/initialize`:

```tcl
/baseLab/geometry/sampleSkinThickness 0.25 mm
/baseLab/geometry/sampleEndCapArea 1 cm2
/baseLab/geometry/sampleEndCapThickness 0.25 mm
```

Use the canonical `/baseLab/geometry/*` namespace for all new geometry examples and macros. This keeps the detector configuration consistent with the shared project convention and avoids mixing lab-specific legacy naming in example scripts.

The end-cap radius is computed from the target area. If that radius would exceed the shell radius, the code falls back to half the shell radius for a safe, bounded cap volume.

## Output metadata and file naming

baseLab exposes output metadata commands under `/baseLab/output/`.

Set metadata in a macro before `/run/beamOn`:

```tcl
/baseLab/output/tag ref-6mv-depth5
/baseLab/output/source 6mv
/baseLab/output/geometry waterbox
/baseLab/output/region sample
/baseLab/output/depth 5 cm
```

Allowed source labels are: `unspecified`, `co60`, `cs137`, `6mv`, `10mv`.
Legacy aliases like `linac-6mv`, `linac-10mv`, `cs-137`, and `cobalt-60` are accepted and canonicalized.

Allowed `tag` characters are letters, digits, `-`, and `_`. See [ANALYSIS.md](ANALYSIS.md) for output locations and data schemas.

When radioactive decay is enabled (`-r on`), baseLab applies a long-decay-time threshold (`/process/had/rdm/thresholdForVeryLongDecayTime 1e+60 year`) at run start so long-lived ions can decay within simulated events.

## Harmonized macro lifecycle and ownership

The three labs follow a shared macro lifecycle even though each one emphasizes a slightly different startup style.

1. Physical geometry setup comes first. Raw detector dimensions, materials, shell thickness, cut values, and axis/orientation are detector-owned state and belong in a dedicated detector messenger / construction layer.
2. Scenario and placement setup comes next. depth, position, or preset commands are orchestration-level steps: they determine how the detector sits in context and keep output metadata consistent with the active run.
3. Source setup follows. Source preset macros define only the particle identity and emission spectrum; they do not initialize the run or fire beamOn.
4. Field setup follows. Field macros define beam size, direction, SSD, and the geometry of the irradiation pattern.
5. Initialize the configured detector with `/run/initialize`. Source and field presets may be applied afterward, as in the example run macros.
6. Configure any visualization and source/field settings before `/run/beamOn`.

This gives us the best of both patterns: doseLab keeps its modular scenario-first structure, while the newer labs remain simpler and easier to inspect in visual mode. The key rule is that raw geometry remains detector-owned, scenario/output metadata remains orchestration-owned, and source/field/scoring/vis remain native Geant4 subsystems.

## Cross-lab macro contract

The three labs follow one shared macro structure contract so geometry differences do not fragment workflow conventions.

CLI contract (all labs):

- `-b <macro>` batch mode
- `-v <macro>` visual mode
- `-t <N>` threads (MT builds)
- `-p option4|livermore|penelope` EM model selection
- `-r on|off` radioactive decay physics toggle

Namespace contract:

- geometry commands stay under a lab prefix, for example `/baseLab/geometry/*`
- output metadata commands stay under `/.../output/*`
- scenario/preset commands (when present) stay under `/.../scenario/*`

Macro naming conventions:

- **`run-*.mac`** (batch entry points): Direct simulation runs executable via `./scripts/run-micromamba.sh run -b run-*.mac`. These macros set output metadata, configure the detector, then call `/run/initialize`, load source/field presets, and execute `/run/beamOn`. They are designed for reproducible standalone execution. Examples: `run.mac`, `run-simple.mac`, `run-decay-cs137.mac`.

- **Visualization macros**: Use `vis-simple.mac` as an interactive entry point. `vis.mac` configures an already-open viewer and is composed by the entry point.

- **`source-*.mac`** (source presets): Particle identity, energy, and spectrum definitions. These macros never call `/run/initialize` or `/run/beamOn`; they are composed into run macros. Examples: `source-co60.mac`, `source-6mv.mac`, `source-10mv.mac`, `source-cs137.mac`.

Source composition contract:

- run macros compose source via `/control/execute source-<preset>.mac`
- source preset macros set source identity and spectrum only
- source preset macros must not call `/run/initialize` or `/run/beamOn`
- optional compatibility alias macro is `source.mac`

Shared source preset catalog (required naming):

- `source-co60.mac`
- `source-6mv.mac`
- `source-10mv.mac`
- `source.mac` (alias macro pointing to the default preset for quick runs)

Decay-enabled example preset:

- `source-cs137.mac` (run with `-r on`; Cs-137 decays via Ba-137m)

Small decay example run macro:

- `run-decay-cs137.mac`
- run with: `./scripts/run-micromamba.sh run -r on -b run-decay-cs137.mac`

Nested macro path robustness:

- add `/control/macroPath .:macros:../macros` before nested `/control/execute` in composed run macros
- this keeps behavior consistent for repo-root and build-directory invocation styles
