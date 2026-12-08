# baseLab

[![CI (main)](https://github.com/DSA-NO/baseLab/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/DSA-NO/baseLab/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush)

This project is a small Geant4 application for testing geometry, materials, and particle generation in a simple setup.

## Start Here (new users)

Use this as the default onboarding path. It simulates a clean shell, clones from GitHub, installs micromamba if needed, and runs the app.

```bash
env -i HOME="$HOME" USER="$USER" TERM="${TERM:-xterm-256color}" LANG="${LANG:-C.UTF-8}" PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin" bash --noprofile --norc

git clone https://github.com/DSA-NO/baseLab.git
cd baseLab
./scripts/install-micromamba.sh
export PATH="$HOME/.local/bin:$PATH"
./scripts/run-micromamba.sh build
./scripts/run-micromamba.sh run
```

This catches onboarding issues such as missing shell init, stale local Geant4 settings, or path-dependent macro/runtime assumptions.

## Quick start (already cloned)

If you already have the repository checked out, use this shorter path:

```bash
cd baseLab
./scripts/install-micromamba.sh
export PATH="$HOME/.local/bin:$PATH"
./scripts/run-micromamba.sh build
./scripts/run-micromamba.sh run
```

On Linux x86-64, this creates `geant4-baseLab` from `environment-linux-64.lock` or checks that an existing environment matches it, then builds and runs the app in batch mode. Other platforms use `environment.yml` without lock verification.

### Locked environment maintenance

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

If you want an interactive shell inside the environment:

```bash
./scripts/run-micromamba.sh shell
```

You can also pass a macro directly:

```bash
./scripts/run-micromamba.sh run -b run.mac
```

There are also simple smoke-test macro examples:

```bash
./scripts/run-micromamba.sh run -b run-simple.mac
./scripts/run-micromamba.sh run -v vis-simple.mac
```

The default run macro now uses composed source presets:

- `macros/source-co60.mac`: canonical Co-60 source preset
- `macros/source.mac`: compatibility alias that executes `source-co60.mac`

For a quick visualization run:

```bash
./scripts/run-micromamba.sh run -v init_vis.mac
```

Use `-p option4|livermore|penelope` to select the EM sub-model. For example:

```bash
./scripts/run-micromamba.sh run -p livermore -b run.mac
```

Use `-r on|off` to enable or disable radioactive decay physics. For example:

```bash
./scripts/run-micromamba.sh run -r on -b run.mac
```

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

Output file naming:

- default tag (unset): `baseLab-default.root`
- custom tag: `baseLab-<tag>.root`

Each run writes its ROOT file under `output/<UTC-timestamp>/` in the baseLab project directory. A numeric suffix is added if the timestamp already exists, so repeated or concurrent runs do not overwrite each other. The full output path is printed as `Output path:`. Set `LAB_OUTPUT_DIR` to use a different parent directory; a relative path is resolved from the directory where the application starts, before it switches to the macro directory. If the build's source directory no longer exists, the default is `output/` in the startup directory. The `output/` folder is included in the repository, but generated results are Git-ignored and are not automatically deleted.

### Read output with Uproot

NumPy and Uproot are in the lab environment; full ROOT is not required. The `analysis/` folder is reserved for future analysis tools. The path below is illustrative: replace it with the reported `Output path:` from your run.

```bash
./scripts/run-micromamba.sh exec python - output/2026-01-01T120000Z/baseLab-run-simple.root <<'PY'
import sys
import uproot

with uproot.open(sys.argv[1]) as root_file:
    scores = root_file["sample"]
    print("Trees:", root_file.keys(cycle=False))
    print("Events:", scores.num_entries)
    print("First doses (Geant4 internal units):", scores["Dose"].array(entry_stop=5, library="np"))
    print("Events per run/worker:", root_file["runinfo"]["Events"].array(library="np"))
PY
```

The `exec` mode creates or verifies the environment, then runs the command without rebuilding. Relative paths are resolved from the directory where the command is invoked.

The example reads only five doses, not a whole large output file. CI runs CTest and verifies a small generated ROOT file with Uproot.

Allowed `tag` characters are letters, digits, `-`, and `_`.

The `runinfo` ntuple uses the standardized schema:

- `Tag`
- `Source`
- `Geometry`
- `Region`
- `DepthCm`
- `EMModel`
- `RadioactiveDecay`
- `Events`
- `ThreadId`
- `Geant4Version` (version used to build the application)
- `RandomEngine` (engine used by the scoring thread)
- `RandomState` (Geant4 serialized engine state at the beginning of that run or worker run)

Policy: `runinfo` stores one row per run in sequential mode, and one row per worker in MT mode. Use `ThreadId` to identify worker provenance.

Each `score_statistics` row describes one quantity (`Dose`, `Edep`, or charged `TrackL`) per worker, or the whole run in sequential mode. `Region` is -1 for the sample; columns are `ThreadId`, `Region`, `Quantity`, `Events`, `Mean`, `M2`, `StdDev`, and `StdErr`. Every event is included, including zero scores. `M2` is the sum of squared deviations from the mean; `StdDev = sqrt(M2/(Events-1))` is the sample standard deviation and `StdErr = StdDev/sqrt(Events)` estimates the uncertainty of the per-event mean for independent events. For fewer than two events, `StdDev` and `StdErr` are NaN. Scores use Geant4 internal units; `M2` uses their squares.

For MT output, do not average worker standard deviations or errors. For each quantity, combine worker counts, means, and M2 using `N = sum(n_i)`, `mean = sum(n_i*mean_i)/N`, and `M2 = sum(M2_i + n_i*(mean_i-mean)^2)`, ignoring empty workers. Then calculate the run-level standard deviation and standard error as above. The console also prints the combined statistics. These are statistical uncertainties only, not systematic uncertainties or validation of the physics model.

`RandomState` records Geant4's serialized engine state at the beginning of each sequential run or MT worker run; it does not change seed selection. It is not a per-event seed log, and worker states do not by themselves guarantee exact replay of a multithreaded run. Run configuration, Geant4/CLHEP versions, thread count, and event scheduling can also affect reproducibility.

At end-of-run, each worker writes its data for merging, and the master finalizes the output. A concise "Run complete" summary line is printed with events, output file, and key metadata.

When radioactive decay is enabled (`-r on`), baseLab globally applies a long-decay-time threshold (`/process/had/rdm/thresholdForVeryLongDecayTime 1e+60 year`) at run start so long-lived ions (for example Cs-137) can decay within simulated events.

## Harmonized macro lifecycle and ownership

The three labs follow a shared macro lifecycle even though each one emphasizes a slightly different startup style.

1. Physical geometry setup comes first. Raw detector dimensions, materials, shell thickness, cut values, and axis/orientation are detector-owned state and belong in a dedicated detector messenger / construction layer.
2. Scenario and placement setup comes next. depth, position, or preset commands are orchestration-level steps: they determine how the detector sits in context and keep output metadata consistent with the active run.
3. Source setup follows. Source preset macros define only the particle identity and emission spectrum; they do not initialize the run or fire beamOn.
4. Field setup follows. Field macros define beam size, direction, SSD, and the geometry of the irradiation pattern.
5. Initialization happens once a complete scenario is assembled. `/run/initialize` freezes the geometry and source/field configuration for the run.
6. Visualization, scoring, and execution happen after initialization. Viewer commands, scorers, and `/run/beamOn` are run only after the detector and source state have been established.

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

- **`vis-*.mac`** (visualization entry points): Interactive visualization runs executable via `./scripts/run-micromamba.sh run -v vis-*.mac`. These macros are identical to `run-*.mac` equivalents but include `/vis/open OGL` and reduced event counts for responsiveness. Examples: `vis-simple.mac`, `vis.mac`.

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

## AI Usage

AI-assisted development is used in this project.
All commits are reviewed by humans.

## Acknowledgements

- This repository is released under the MIT License. See LICENSE.
- This project uses Geant4 and follows the Geant4 license terms: http://cern.ch/geant4/license
- Parts of this code and documentation workflow were developed with assistance from GitHub Copilot in VS Code.
