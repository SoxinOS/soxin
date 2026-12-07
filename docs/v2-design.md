<!--
SPDX-FileCopyrightText: 2026 Wael Nasreddine
SPDX-License-Identifier: MIT
-->

# Soxin v2: design and decisions

Soxin v2 is a public framework for running a fleet of machines. A private
fleet flake (hosts, profiles, private modules, secrets) consumes it, and the
framework never references any consumer: dependencies point one way,
private -> public.

This file records the decisions taken while building v2 and why.

## Scope of the v2 branch

- **v2 is now `main`.** It was developed on a `v2` branch and replaced v1 on
  `main` once every fleet ran on it; v1's last state lives on the `v1` branch.
- **v2 is branched from `main`, and v1 stays there untouched.** The worktree's
  own branch carried one extra v1 fix that is not on `main`; v2 starts from
  `main` as asked.
- **The v2 tree holds the framework only.** v1's `lib/`, `modules/`, `pkgs/`,
  `template/` and `rfcs/` are removed from the v2 branch (they live on in
  `main` and in history). They were built around `mkSoxinModule` and
  flake-utils-plus and would need porting; porting modules is a later task.
  Kept: `LICENSE`, `.envrc`, `.gitignore` (rewritten), `README.md` (rewritten).

## Built on Clan

- **Soxin is a layer on Clan's flake-parts module.** Clan discovers the NixOS
  and nix-darwin machines in `machines/<name>/` and builds them, with its
  own core modules added to each. Soxin's own `nixosSystem`/`darwinSystem`
  builders are gone; what remains is what Clan lacks: channels whose overlays
  see every channel, standalone home-manager hosts, profiles and modules by
  kind, sops-nix as an opt-in, pinned inputs, module
  outputs and the evaluation checks. `flakeModules.default` imports Clan's module, so a fleet
  imports Soxin's only.
- **Clan follows Soxin's nixpkgs** (`clan-core.inputs.nixpkgs.follows`), and
  a fleet points Soxin's at its own pin. Clan tracks nixpkgs-unstable; following
  it would move every package of a fleet on the release branches.
- **A machine's Soxin settings stay in `host.nix`**, now in
  `machines/<name>/host.nix`. Its `kind` becomes Clan's `machineClass` in the
  inventory (`nixos` by default, as in Clan). Clan imports the machine's
  `configuration.nix` itself, so `host.nix` does not list it. Standalone
  home-manager hosts live in `homes/<name>/host.nix`, where `kind` defaults to
  `home-manager`. `fleet.root` is Clan's directory.
- **Per-kind special arguments go through Clan's constructors.** Clan builds
  machines with `nixpkgs.lib.nixosSystem` and `nix-darwin.lib.darwinSystem`,
  taking both from the flake's inputs, and passes one set of special
  arguments to every machine. Soxin imports Clan's flake module with those
  two inputs replaced by the fleet's nixpkgs and nix-darwin with the two
  functions wrapped, adding `fleet.specialArgs` per kind. So modules can
  use them in `imports`, and Clan's own evaluations of a
  machine (vars, its CLI) see the same arguments. Per-host arguments
  (`hostName`, `channels`, a host's `specialArgs`) cannot take that route, as
  the constructor does not know the machine; they are module arguments in
  machines and cannot be used in `imports`. Standalone homes still get them
  as special arguments.
- **Per-host channels give packages, not modules.** A machine's
  `nixpkgs.pkgs` is its channel's package set, but Clan builds every machine
  from one nixpkgs, the default channel's, so a machine on another channel no
  longer gets that channel's NixOS modules.
- **Clan needs a name**; Soxin defaults `clan.meta.name` to `"fleet"` and a
  fleet sets its own.
- **Clan's per-system packages** (`perSystem.clan.pkgs`) are the default
  channel, overlays included.
- **Machines deploy with Clan's CLI.** deploy-rs node generation and the
  deploy-schema check are gone; a machine sets
  `clan.core.networking.targetHost`. Standalone homes are not deployed by
  the framework.
- **The builder wrappers live in `modules/fleet/clan-builders.nix`**, and the
  `clan-builder-wrapper` check fails if Clan builds a machine without them,
  which is what happens if Clan stops reading `inputs.nixpkgs` and
  `inputs.nix-darwin`. Each wrapped build carries a `soxinBuilder` special
  argument the check reads.
- **Every piece is a module of its own** (`flakeModules.channels`,
  `profiles`, `hosts`, `homes`, `machines`, `checks`; `default` imports
  them). Each has a `key`, so importing several declares options once.
- **Pinned inputs and module outputs come back, as opt-ins.**
  `fleet.pinInputs.registry` puts every flake input into the machines' Nix
  registry; `fleet.pinInputs.nixPath` links every input to
  `/etc/nix/inputs/<name>` and points NIX_PATH there, as v1 did by default.
  `fleet.exportModules` exposes `nixosModules`, `darwinModules` and
  `homeModules`, each with `default` (the fleet's modules) and
  `profile-<name>`.
- **No channel patches, no NUR.** A fleet points a channel at a patched
  nixpkgs, and adds NUR as an overlay itself.
- **`mode` is gone.** v1 passed `mode` (`"NixOS"`, `"nix-darwin"`,
  `"home-manager"`) so one module could serve every kind. A module that
  differs by kind is now one file per kind, which each kind imports; it went
  once the operator's fleet was split, without a deprecation period.

## The module library

- **Small and supported.** A public module implies support, so the library
  holds only what is useful to others and worth supporting: the shared
  settings programs read (`soxin.settings.users`, `soxin.settings.keyboard`,
  `soxin.settings.theme`) and two hardware modules (`soxin.hardware.yubikey`,
  `soxin.hardware.serial_console`). Fleets keep their other modules.
- **No `mode`.** Each module is `modules/library/<area>/<name>/` with an
  `options.nix` and a `nixos.nix`, `darwin.nix` and `home.nix`, each importing
  the options, so configuration shared by every kind can still set them.
  v1's option names are kept (`soxin.settings.keyboard.layouts`,
  `soxin.settings.theme`, `soxin.themes`).
- **Generic core only.** Values a fleet chooses (a user name, default
  groups, a primary group, a shell, password defaults) are options with
  neutral defaults; users are only created with `enable`, and keyboard
  settings only apply once a layout is set.
- **Delivered by path.** `flakeModules.library` (in `default`) imports the
  library on every host before the fleet's modules, and it is not part of a
  fleet's exported modules. The flake's `nixosModules`, `darwinModules` and
  `homeModules` give the same files by path, so a configuration that imports
  a module both ways declares it once.

## The framework

- **flake-parts module first, `lib.mkFleet` second.** The module
  (`flakeModules.default`, also `flakeModules.fleet`) is the real interface, so
  a fleet can add its own packages, dev shells and checks with ordinary
  flake-parts modules. `lib.mkFleet` is a wrapper that calls
  `flake-parts.lib.mkFlake` with the module imported and passes every other
  argument to the `fleet` options; its `imports` argument takes extra
  flake-parts modules.
- **The name `mkFleet` is kept.** It says what it builds (a fleet's flake
  outputs), is distinct from v1's `mkFlake` so the two cannot be confused while
  consumers migrate, and matches the `fleet` option namespace.
- **Options are the source of truth; the directory only fills them.**
  `fleet.hosts`, `fleet.profiles` and `fleet.modules` are ordinary options.
  `fleet.root` (with `homesDir`, `profilesDir`, `modulesDir`) discovers values
  for them, so a fleet can also declare hosts inline, mix both, or override
  one discovered value. Errors from a host file point at that file, because a
  host file is imported as a module of the host submodule.
- **A host is `<dir>/<name>/host.nix`, not `default.nix`.** `default.nix` reads
  as "a NixOS module" to most people; `host.nix` is clearly the host's
  declaration, and the directory is free for `configuration.nix`,
  `hardware-configuration.nix`, `home.nix` and so on. A directory under
  `machines/` or `homes/` without `host.nix` is an error rather than silently
  skipped.
- **`host.nix` is a module.** It can be an attribute set or a function taking
  `inputs` and `name` (as in `examples/fleet/homes/example-devbox`), and its
  options are typed: `kind` is an enum of `nixos`, `darwin`, `home-manager`.
- **Profiles and the fleet's modules are split by kind by file name**:
  `nixos.nix`, `darwin.nix`, `home.nix` (or `nixos/`, `darwin/`, `home/`
  directories). There is no "common to all kinds" file: NixOS, nix-darwin and
  home-manager options differ, and v1's habit of switching on `mode` inside
  one module made those modules hard to read. `home.nix` reaches both
  standalone home-manager hosts and home-manager inside NixOS and nix-darwin
  hosts (via `home-manager.sharedModules`), so a profile like `workstation`
  can carry user settings once.
- **Profiles are taken by name** (`profiles = [ "server" ]`), plus
  `fleet.defaultProfiles` for every host (v1's "core" profile). An unknown name
  is an error naming the host and the profile.
- **Channels.** `fleet.channels.<name> = { input; config; overlays; }`.
  `overlays` is a function from every channel of the same system to a list of
  overlays, so `nixpkgs` can take packages from `nixpkgs-unstable` (v1's
  `overlaysBuilder`). Channels are instantiated once per system and shared by
  all hosts of that system. `fleet.channelsConfig` and `fleet.sharedOverlays`
  apply to every channel. A `nixpkgs` channel defaults to `inputs.nixpkgs`.
  A machine's NixOS and nix-darwin modules come from the default channel (see
  Built on Clan). Channel patches (v1 via
  flake-utils-plus) are not supported; see open questions.
- **Packages are passed in, not configured inside.** Hosts get
  `nixpkgs.pkgs` set to their channel's instance. This is what lets the
  overlays and config live in one place for the whole fleet; the price is that
  `nixpkgs.config` and `nixpkgs.overlays` inside host modules have no effect.
- **The frameworks come from the fleet when it has them.**
  `fleet.inputs.{home-manager,nix-darwin,sops-nix}` default to the
  fleet's input of the same name, else to the one Soxin pins. A fleet thus
  controls those versions simply by having the input, without `follows`
  gymnastics, and a fleet that does not care gets working defaults. The flake
  inputs are fetched lazily, so a fleet without darwin hosts never fetches
  nix-darwin.
- **Module arguments.** Every module gets `inputs`, `soxin`, `hostName` and
  `channels`. `fleet.specialArgs.{global,nixos,darwin,home}` and a host's
  `specialArgs` add more (e.g. nixos-hardware, nixos-wsl). Later ones win:
  framework arguments, then global, then per kind, then per host. In
  machines, the per-host ones are module arguments (see Built on Clan).
- **home-manager inside NixOS and nix-darwin is on by default**
  (`fleet.homeManager.enable`), with `useGlobalPkgs` and `useUserPackages`
  defaulted to true as in v1. Standalone home-manager hosts are
  `kind = "home-manager"`.
- **sops-nix is opt-in** (`fleet.sops.enable`) and adds the module to NixOS,
  nix-darwin and home-manager (standalone and inside systems) at once.
  Secrets files themselves stay in the fleet.
- **Checks build nothing heavy.** `host-<name>` per host evaluates the host
  down to its toplevel (or activation package) derivation and writes its path
  to a file, so `nix flake check` on any machine evaluates every host.
- **perSystem `pkgs` is the default channel**, overlays included, so a fleet's
  own perSystem modules see the same packages as its hosts.
- **Systems.** Soxin and `mkFleet` default to `x86_64-linux`, `aarch64-linux`
  and `aarch64-darwin`. `x86_64-darwin` is left out as nixpkgs is phasing it
  out; a fleet can still pass `systems`, and a host's own system is always
  supported regardless.
- **Pinned to the 26.11 releases** (nixpkgs `nixos-26.11`, home-manager
  `release-26.11`, nix-darwin `nix-darwin-26.11`), with sops-nix,
  flake-parts and Clan following Soxin's nixpkgs, and Clan following Soxin's
  flake-parts, nix-darwin and sops-nix.
- **Not carried over from v1:** NUR in every channel (a fleet adds it as an
  overlay if it wants it), the Soxin package set and overlay, the generated
  dev shell and the pre-commit-hooks input. These are fleet choices, not
  framework mechanism. Registry and NIX_PATH pinning came back as an opt-in.

## The example fleet

- `examples/fleet` has one NixOS machine (`example-server`) and one
  nix-darwin machine (`example-laptop`), both in Clan's `machines/` with a
  `targetHost`, one standalone home-manager host (`example-devbox`, in
  `homes/`), three profiles, the fleet's own modules, two channels with an
  overlay taking a package from unstable, sops enabled, pinned inputs,
  exported modules and a global special argument. Users and addresses are made up
  (`alice`, `example.com`).
- **The fleet's settings are in `fleet.nix`, apart from `flake.nix`.** The
  example's `flake.nix` is what a consumer writes (and the flake template). Its
  inputs point at the published Soxin, which a check cannot use, so Soxin's
  checks import `fleet.nix` and evaluate it with Soxin's own inputs, with
  Soxin itself as `soxin` and Soxin's nixpkgs standing in for unstable (no
  second nixpkgs to fetch). Every example check appears as `example-<check>`.
- **The example carries a `flake.lock`** that locks the published Soxin, so
  `nix flake init -t github:SoxinOS/soxin` gives a fleet that evaluates as
  it is. The `example` job in `check.yml` runs `nix flake check` on the
  example with that lock, on Linux and macOS, so the template is checked
  against the published framework and not only against this checkout.
  Because the lock names a published commit, a change that makes the example
  use something v2 does not have yet lands in two steps: the framework
  first, then the example with its lock moved to the new v2
  (`nix flake update soxin` in `examples/fleet`).

## Parity

- **`apps.parity` compares derivations, never builds.** It evaluates each
  host's `drvPath` in a baseline flake and a target flake and runs nix-diff
  (`--json --environment`). Its output is a list of causes: environment
  variables, inputs, sources, builder, arguments or platform of one
  derivation whose value changed beyond store hashes. Differences that only
  follow from a rebuilt store path below them are skipped, since the walk
  reaches their cause anyway. A host whose derivations differ without a
  cause found is reported as differing.
- **Accepted differences belong to the fleet.** The app takes their TOML file
  as `--accepted`; each entry names a derivation (glob), optionally the kind
  of difference, the key, the hosts and a regular expression every changed
  line must match, and must give a reason. Entries that match nothing are
  reported, so the list does not rot.
- **A baseline can be a built system.** `--baseline-drv NAME=PATH` takes a
  derivation or a store path (its deriver is used), for comparing with
  `/run/current-system`.
- **Tests.** A `parity` check runs the app's reading of nix-diff output and
  of accepted entries against a made-up nix-diff document.

## The guard

- **One tool, `soxin-guard`** (Python, standard library only), exposed as
  `packages.guard` and `apps.guard`. It checks:
  - inputs: every `flake.lock` node (`locked` and `original`) and every `url`
    and `type` in every `flake.nix`. github, gitlab and sourcehut references
    pass unless they name a `host` that is not public; git, tarball, file and
    hg inputs must be https URLs on a known public forge; `path`, `indirect`
    (registry) and unknown types fail, as do `git+file`, `git+ssh`, `ssh` and
    scp-like remotes. `--allow-host` adds a forge.
  - secrets: file names (`*.sops.*`, `.sops.yaml`, `*.age`, `*.pem`, `*.key`,
    ssh key names, `.env`, `.netrc`, ...) and contents (private key blocks,
    age secret keys, sops-encrypted values, age-encrypted files).
  - `hosts/` and `machines/` directories anywhere except under `examples/`.
  - the planning directory of a spec-driven workflow (its `designs/`
    directory), anywhere: planning notes are kept in a private branch and
    the public branch is cut without them. The tool's name is assembled from
    pieces in the guard and its fixtures, so a denylist may contain it.
  - denylist words, case-insensitive, in paths and contents, and with
    `--history <range>` in the messages, authors, file names and added lines
    of the range's commits (a word added and removed again is still in
    history). Removed lines are skipped: they were in history before the
    range, and removing them is how a leak gets fixed. Author fields are
    scanned too, so a denylist should not name the address commits are
    authored with.
- **The denylist never lives in the repository.** It comes from
  `--denylist FILE`, `SOXIN_GUARD_DENYLIST` (a file) or
  `SOXIN_GUARD_DENYLIST_WORDS` (words). A denylist file inside the checked
  repository is refused.
- **Denylist exceptions.** Matching is a case-insensitive substring search, so
  a private host that shares its name with a public project (for instance an
  organisation in one of Soxin's own input URLs) would flag Soxin itself. An
  entry starting with `!` names an allowed phrase; it is blanked out before
  the denied words are searched. Exceptions live in the same outside file.
- **Findings never print a denylist word**, only its number in the list, and
  file names containing one are masked the same way, so the guard can run in a
  public CI log.
- **`nix flake check` runs the guard without the denylist.** Flake checks are
  pure, so the only ways in are `--impure` plus putting the words into a
  derivation, and that writes them into the Nix store and, from there, into
  any binary cache the checks are pushed to. Hashing the words does not help
  enough (short names are easy to brute-force). So the flake check covers
  inputs, secrets, hosts and planning directories; the denylist is applied by `nix run .#guard`
  locally and by the `guard` CI workflow from a repository secret.
- **The fixture test builds its fixtures at run time** in a temporary
  directory. Committed fixtures would contain a `hosts/` directory, secrets
  files and private-key headers, which the guard on this very repository
  rejects. It covers each failure (git+ssh, git+file, path, private forge,
  private gitlab, indirect, locked path/ssh/file/tarball inputs, `*.sops.*`,
  `.sops.yaml`, ssh key names, private key, sops and age contents, top-level
  and nested `hosts/`, top-level `machines/`, a planning `designs/`
  directory (also under `examples/`), denylist by flag, file variable and word variable,
  denylist in a file name, a word inside and outside an exception, a
  denylist inside the repo, `--require-denylist`,
  a word only in history, a range that only removes a word, a word in a
  commit message) and the passes (clean
  repo, clean repo with a denylist, an allowed extra host, `machines/` under
  `examples/`, a `designs/` directory of another parent, a word removed from
  the tree without `--history`), and fails if any output contains the denied
  word. Strings that would trip the guard on its own sources (key headers,
  sops markers) are assembled from pieces.
- **CI.** `check.yml` runs `nix flake check` on Linux and macOS, for Soxin
  and, in the `example` job, for the example fleet with its lock. `guard.yml`
  runs the guard with the `SOXIN_GUARD_DENYLIST_WORDS` secret and
  `--history origin/<base>..HEAD`. Pushes must have a denylist
  (`--require-denylist`), so a missing secret fails loudly; pull requests from
  forks get no secrets and run without it.

## Licensing

- `LICENSE` keeps its line 3 and gains `Copyright (c) 2026 Wael Nasreddine`
  under it.
- Every new file has SPDX headers naming Wael Nasreddine alone, in the file's
  comment syntax. `README.md`, `.gitignore` and `flake.nix` were rewritten from
  scratch, so they are treated as new. `flake.lock` cannot hold comments and is
  annotated in `REUSE.toml`. `.envrc` is kept as it was and is annotated in
  `REUSE.toml` with the copyright lines of `LICENSE`, as it predates v2.
- `LICENSES/MIT.txt` is a symlink to `LICENSE`, which REUSE needs to find the
  licence text; it adds no text of its own.
- A `reuse` check runs `reuse lint` in `nix flake check`.

## Decided, not built yet

- **A local pre-push hook for the denylist.** The denylist stays out of
  `nix flake check` (see above) and runs in CI and in `nix run .#guard`; a
  pre-push hook that runs it locally is decided but not built yet.
