![logo](assets/bump_final.svg)
# Automatic Versioning

Move up with bump!  
The sweet spot is when **b**anal **u**pdates **m**ove **p**rogramatically. Stop messing around with versioning and automate it away!


## Why?

I got tired of bespoke scripts and tons of regex parsing that differentiated slightly from repo to repo just to bump versions. So I created `bump` to be _dead simple_ and **without opinion**. Everyone wants to version differently and that's okay. With a sprinkling of convention and a large helping of automation this tool allows you to never have to worry about versions again!

## Features:

- **Declarative**: Human readable and modifiable `bump.toml`
- **Composable**: Construct _your own_ version — e.g. `PRODUCT.RELEASE.HOTFIX`, or mix calendar and custom keys
- **Flexible**: Multiple **BUMPFILE**s let you version several things in one repo
- **Integrated**: `bump print` and `bump emit` feed the version into source, build scripts, and other tools
- **Build-friendly**: `emit` and `update` leave a file in place when its bytes already match, so the modification time stays put and incremental builds stay fast
- **Compatible**: `bump print --semver` outputs the first three base components for SemVer-aware tools
- **Automatic**: Designed with continuous integration in mind

## Installation

**Linux, macOS, or WSL:**

```bash
curl -fsSL https://raw.githubusercontent.com/krakjn/bump/main/install/get_bump.sh | sh
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/krakjn/bump/main/install/get_bump.ps1 | iex
```

## Quick Start

```bash
bump init          # creates bump.toml with SemVer defaults
bump print         # v0.1.0
bump patch         # 0.1.0 -> 0.1.1
bump print --full  # prefix + base + phase + suffix + timestamp (needs git for suffix)
```

Pass a path to use a non-default **BUMPFILE** on any command: `bump patch lib/bump.toml`. (can be renamed)

## Bumpfile

`bump init` writes a **BUMPFILE** (default `bump.toml`). You can rename it or keep several in one repo.

| Section | Purpose |
|---------|---------|
| `prefix` | Literal prefix prepended to the composed version |
| `[base]` | Version numbers — keys and TOML order define cascade behavior |
| `[phase]` | Pre-release phase name and distance (e.g. `-alpha.1`) |
| `[suffix]` | Git metadata appended at print time (`git_sha` or `branch`) |
| `[timestamp]` | Last-bump timestamp stored in the file and shown with `--with timestamp` |
| `[label]` | Where an ephemeral `--label` value is injected at print time |

**Base keys** are yours to define. TOML order is cascade order: bumping a key increments it and zeroes everything after it.

- **SemVer**: `major`, `minor`, `patch` (defaults from `bump init`)
- **CalVer**: `year`, `month`, `day` — these sync to the current UTC date on every bump
- **Custom**: any names you want, e.g. `alpha`, `beta`, `gamma`

Date keys print zero-padded (`2026.02.05`); other keys print as integers.

## Commands

Subcommands for base keys (`major`, `year`, `alpha`, …) are generated from your bumpfile. Run `bump --help` in a repo to see the list for that file.

### Print

Prints the composed version **without a trailing newline**. Aliases: `p`

Default output is `[prefix][base][phase]`. Compose with flags:

```bash
bump print [BUMPFILE]
bump p --only base                             # every base key, no prefix or phase
bump print --without prefix
bump print --with suffix
bump print --with timestamp
bump print --full                              # all components
bump print --semver                            # first three base keys, no prefix or phase
bump print --label DEV                         # inject at [label].position
bump print --without prefix --with suffix      # flags stack
```

`--with` / `--without` / `--only` accept: `prefix`, `base`, `phase`, `suffix`, `timestamp`.

Suffix output (`--with suffix`, `--full`) requires a git repository.

### Bump

```bash
# SemVer (updates BUMPFILE)
bump major     # 1.0.0 -> 2.0.0
bump minor     # 1.0.0 -> 1.1.0
bump patch     # 1.0.0 -> 1.0.1

# CalVer — date keys collapse to `bump date` (not year/month/day subcommands)
bump date      # sync year/month/day to UTC; already today → increment phase

# Custom keys cascade by TOML order
bump alpha     # increments alpha, zeroes keys listed after it

# Conditional bump (monorepo): skip if the bumpfile directory did not change
bump patch --if-changed-from main lib/bump.toml
bump patch --if-changed-from HEAD~1 lib/bump.toml

# Phase workflow
bump phase alpha   # 1.1.0 -> 1.1.0-alpha.1
bump phase         # increment distance, e.g. 1.1.0-alpha.2
bump phase beta    # switch phase, e.g. 1.1.0-beta.1
```

Formal base bumps (`major`, `patch`, `alpha`, …) always clear phase.

`bump date` is the exception: if date keys are already today's UTC values, it increments phase instead. Other base commands still refresh date keys as a side effect, but they clear phase rather than incrementing it.

### Metadata

```bash
bump meta --prefix v2-
bump meta --suffix branch
bump meta --prefix v- --suffix git_sha
```

Suffix modes: `git_sha` (7-char commit SHA) or `branch`.

### Emit

**PRO TIP**: Add generated version files to `.gitignore` to avoid "behind by one" issues.

```bash
# Language templates → files
bump emit c -o version.h [BUMPFILE]
bump emit go -o version.go
bump emit java -o Version.java
bump emit csharp -o Version.cs
bump emit python -o version.py

# Multiple outputs
bump emit c -o version.h -o include/version.h

# Structured markup (json/toml/yaml): nested under version; --case ignored
bump emit json
bump emit toml -o version.toml
bump emit yaml

# Language/raw: --prefix and --case shape identifier names
bump emit c --prefix "MYLIB_" --case uppercase -o version.h
# → #define MYLIB_VERSION_STRING "…"
bump emit raw --prefix "app_" --case camel
# → app_versionString="…"
```

Formats: `raw`, `c`, `java`, `csharp`, `go`, `python`, `json`, `toml`, `yaml`.

`--case`: `snake` | `camel` | `pascal` | `uppercase` (default) for language/raw identifiers; ignored for json/toml/yaml.

When an output file already matches the bytes emit would write, bump leaves it in place and prints `current version already written to <path>` on stderr. The modification time stays the same, so Make, Ninja, Cargo, and other timestamp-based builds skip dependents and stay fast. Each `-o` path is checked on its own. A missing file, or one whose bytes differ, is still written.

### Git integration

```bash
bump init [--force] [BUMPFILE]

# Annotated tag for the current version (conventional commit message by default)
bump tag [BUMPFILE]
bump tag -m "Custom message" [BUMPFILE]
```

### Update package manifests

Update version at `PATH`. [Supported: `Cargo.toml`, `pyproject.toml`, `build.zig.zon`]

```bash
bump update Cargo.toml [BUMPFILE]
bump update pyproject.toml [BUMPFILE]
bump update build.zig.zon [BUMPFILE]
```

When the manifest already matches the bytes update would write, bump leaves it in place and prints `current version already written`. The modification time stays the same, so a build watching that file stays fast until the version changes.

## GitHub Actions

The composite action `action.yml` installs bump for the job's OS/arch:

```yaml
- uses: krakjn/bump@v9
```

Pass a custom token to avoid unauthenticated GitHub API rate limits:

```yaml
- uses: krakjn/bump@v9
  with:
    token: ${{ secrets.YOUR_TOKEN_HERE }}
```

## Tips and Tricks

Print output has **no trailing newline** — safe for `$(bump p)`, Make variables, and CMake `OUTPUT_VARIABLE`.

### Shell substitution

```bash
# In-place replace a placeholder
sed -i "s|REPLACE_ME|$(bump print --without prefix)|g" somefile

# Commit message with live version
git commit -m "chore(release): $(bump p)"

# Export for downstream tools
export APP_VERSION="$(bump print --semver)"
```

### CMake

```cmake
execute_process(
  COMMAND bump print --semver
  WORKING_DIRECTORY ${CMAKE_CURRENT_LIST_DIR}/
  OUTPUT_VARIABLE VERSION)
project("your-app" VERSION ${VERSION} LANGUAGES CXX C)
```

CMake expects numeric `MAJOR.MINOR.PATCH`. `--semver` prints the first three base keys with no prefix or phase.

### Makefile

```makefile
VERSION := $(shell bump print --without prefix)
FULL    := $(shell bump print --full)

build: emit
	cargo build

emit:
	bump emit c --prefix MYAPP_ -o include/version.h
```

### CI build metadata

Inject run info without persisting it — labels are print-time only:

```bash
bump print --label "-${GITHUB_RUN_NUMBER}"
bump print --full --label "+ci"
bump print --without prefix --with suffix   # base+phase+git sha, no v prefix
```

### SemVer-aware tooling

With a longer base such as `v1.2.3.4-beta.1`:

```bash
bump print --only base    # 1.2.3.4 — every base key
bump print --semver       # 1.2.3 — first three base keys
```

Both leave off the prefix and the phase. `--semver --only base` prints the same string as `--semver`; `--only base` does not restore the later keys.

`bump update Cargo.toml` strips the prefix automatically; use `--semver` when hand-wiring other tools.

### Emit at build time

Prefer emitting during CI/build over committing generated headers. A matching file is left in place, so its modification time stays the same and incremental builds stay fast. Add outputs to `.gitignore`:

```gitignore
version.h
version.json
```

```bash
bump emit c -o version.h
bump emit json | jq .version.string
bump emit raw --prefix "APP_" --case snake
```

### Multiple bumpfiles

Default is `bump.toml` in the current directory. Pass a path last on any command:

```bash
bump patch lib/bump.toml
bump print app/bump.toml
bump tag lib/bump.toml
```

Run `bump --help` from each directory (or with each bumpfile path) to see that file's base-key subcommands.

### Monorepo selective bumps

Skip unchanged modules in CI — exits 0 with a warning when nothing changed:

```bash
bump patch --if-changed-from origin/main packages/foo/bump.toml
```

### Docker

```bash
docker build --build-arg VERSION="$(bump print --without prefix)" .
```

```dockerfile
ARG VERSION=dev
LABEL org.opencontainers.image.version="${VERSION}"
```

### Pre-release iteration

Use phases for rc/beta cycles; promote with a formal base bump (which clears phase):

```bash
bump phase rc      # 1.0.0 -> 1.0.0-rc.1
bump phase         # 1.0.0-rc.2
bump minor         # 1.0.0-rc.2 -> 1.1.0 (phase cleared)
```

## Documentation

- **[Site](https://krakjn.github.io/bump/)** — install, latest downloads, and docs
- **[Usage](https://krakjn.github.io/bump/usage/)** — command reference
- **[Workflow Guide](https://krakjn.github.io/bump/workflow/)** — release pipelines, phases, labels, monorepo patterns, and CI examples
- **[Breaking Changes](https://krakjn.github.io/bump/breaking-changes/)** — migration notes between major versions

## Development

Requires Rust 1.85+.

```bash
cargo test          # unit tests
./tests/run.sh      # integration test suites (builds debug binary if needed)
```

## [MIT License](./LICENSE)
