# nixscroll

nixscroll is the scroll-compositor member of the nix\* family: a set of small, independently
usable repositories that each own one concern of a NixOS fleet. It packages **cscroll** — a
close downstream of [scroll](https://github.com/dawsers/scroll), itself a fork of
[sway](https://github.com/swaywm/sway) with a scrolling, PaperWM-style tiling layout — and
generates scroll's `~/.config/scroll/config` from structured Nix options. It also provides the
NixOS system install, a [system-manager](https://github.com/numtide/system-manager) integration
for Arch/CachyOS, and a home-manager module for cscroll's strict-Sway IPC compatibility helper.

## Flake outputs

All outputs are evaluated for `x86_64-linux` and `aarch64-linux`.

| Output | Class | Purpose |
|---|---|---|
| `packages.<system>.scroll` (`.default`) | flake package | cscroll built through scroll-flake's Sway/wlroots recipe; provides `scroll`, `scrollmsg` and `scroll-swayipc-compat` |
| `homeManagerModules.scroll` (`.default`) | home-manager | generates `~/.config/scroll/config` from `programs.scroll.*`; installs nothing |
| `homeManagerModules.ipcCompat` | home-manager | selects cscroll's packaged `scroll-swayipc-compat` executable and optionally declares its systemd user unit |
| `nixosModules.scroll` (`.default`) | NixOS | installs the package and the required runtime components, and registers the wayland-sessions entry |
| `systemManagerModules.scroll` (`.default`) | system-manager (Arch/CachyOS) | `nixscroll.enable` boundary: compositor descriptor, package, manifest packages and `scroll-portals.conf` |
| `checks.<system>.*` | flake checks | evaluation and runtime checks; see [Checks and tests](#checks-and-tests) |
| `formatter.<system>` | flake formatter | `nixfmt-rfc-style` |

## Packaging

`packages.<system>.scroll` builds the non-flake `cscroll` source input with
[Diax170/scroll-flake](https://github.com/Diax170/scroll-flake)'s maintained recipe. Both of
scroll-flake's source inputs (`scroll-git` and `scroll-stable`) follow `cscroll`, so the recipe
cannot reach around the runtime-product boundary to an independent upstream Scroll revision. The
cscroll revision is pinned in `flake.lock`; no machine-local source path is part of the
published integration.

nixscroll adds two narrow runtime provisions:

- Only `bin/scroll` exports Nix Mesa's EGL vendor file, `LIBGL_DRIVERS_PATH` and
  `GBM_BACKENDS_PATH`. These are needed when the Nix-built compositor runs on Arch, where
  `/run/opengl-driver` does not exist. No hardware-specific Vulkan ICD is guessed, and
  `scrollmsg` and the IPC helper are not wrapped.
- `bin/scroll-swayipc-compat`, the Python helper installed by cscroll's Meson build, has its
  shebang patched to an absolute Nix-store interpreter. Python is a native build input only so
  `patchShebangs` can write that interpreter; it is not added to the compositor's runtime
  `PATH`. The build copies the helper out of scroll-flake's `lndir` tree before patching and
  fails if cscroll did not install it.

The package exposes the three Mesa paths as `passthru.nixscrollMesaEnvironment`.

## Config generation: `homeManagerModules.scroll`

This module renders `~/.config/scroll/config` from the `programs.scroll` option tree. It
installs nothing: no `home.packages` entry is added, and it assumes a `scroll` binary is
provided by the NixOS module, a platform backend or a distro package. The one `package` option
is used only to resolve an absolute `scrollmsg` path inside the generated config text.

Directives are emitted only for options that are set. Directive-valued options default to
`null`, which omits the directive and leaves scroll's own default in effect; the options that
switch module behaviour (`systemd.enable`, `bar.enable`, `softwareRendering.enable`) are
booleans with their own defaults. `extraConfig` is appended verbatim last. A Lua script can be
symlinked to `~/.config/scroll/scroll.lua`. `systemd.enable` additionally imports the session
environment, subscribes to scroll's shutdown event, and declares a `scroll-session.target` user
target.

The module also asserts that `settings.colors` uses only window-decoration classes scroll
accepts, and that `decoration.shadow.offset` is exactly a two-element list.

### `programs.scroll`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.enable` | `bool` | `false` | Generate `~/.config/scroll/config` for scroll |
| `programs.scroll.package` | `nullOr package` | `null` | Used only to write an absolute `scrollmsg` path into the generated config; `null` writes bare `scrollmsg` |
| `programs.scroll.xwayland` | `nullOr (enum [ "enable" "disable" "force" ])` | `null` | Emit `xwayland enable/disable/force` |
| `programs.scroll.systemd.enable` | `bool` | `true` | Emit session environment import and shutdown subscription lines, and declare `scroll-session.target` |

### `programs.scroll.settings`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.settings.modifier` | `nullOr str` | `null` | `set $mod <value>` |
| `programs.scroll.settings.terminal` | `nullOr str` | `null` | `set $term <value>` |
| `programs.scroll.settings.menu` | `nullOr str` | `null` | `set $menu <value>` |
| `programs.scroll.settings.gaps.inner` | `nullOr int` | `null` | `gaps inner <amount>` |
| `programs.scroll.settings.gaps.outer` | `nullOr int` | `null` | `gaps outer <amount>` |
| `programs.scroll.settings.colors` | `attrsOf str` | `{ }` | One `client.<class> <colors>` line per key; unknown classes fail the build |
| `programs.scroll.settings.floatingModifier` | `nullOr str` | `null` | `floating_modifier <modifier> [normal/inverse]` |
| `programs.scroll.settings.focus.wrapping` | `nullOr (enum [ "yes" "no" "force" "workspace" "stay" ])` | `null` | `focus_wrapping` |
| `programs.scroll.settings.focus.followsMouse` | `nullOr (enum [ "yes" "no" "always" "full" ])` | `null` | `focus_follows_mouse` |
| `programs.scroll.settings.focus.onWindowActivation` | `nullOr (enum [ "smart" "urgent" "focus" "none" ])` | `null` | `focus_on_window_activation` |

Valid `settings.colors` keys are `focused`, `focused_inactive`, `focused_tab_title`, `pinned`,
`pinned_focused`, `selected`, `selected_focused`, `placeholder`, `unfocused`, `urgent` and
`background`. `sticky` and `sticky_focused` are rejected by scroll even though sway documents
them.

### `programs.scroll.layout`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.layout.defaultOrientation` | `nullOr (enum [ "horizontal" "vertical" "auto" ])` | `null` | `default_orientation` for new tiled containers |
| `programs.scroll.layout.followOutput` | `nullOr bool` | `null` | `layout_follow_output yes/no` |
| `programs.scroll.layout.defaultWidth` | `nullOr (int or float)` | `null` | `layout_default_width <fraction>` |
| `programs.scroll.layout.defaultHeight` | `nullOr (int or float)` | `null` | `layout_default_height <fraction>` |
| `programs.scroll.layout.widths` | `nullOr (listOf (int or float))` | `null` | `layout_widths [<fractions...>]` |
| `programs.scroll.layout.heights` | `nullOr (listOf (int or float))` | `null` | `layout_heights [<fractions...>]` |
| `programs.scroll.layout.defaultMode.position` | `nullOr (enum [ "after" "before" "end" "beg" ])` | `null` | Insertion position, part of `layout_default_mode` |
| `programs.scroll.layout.defaultMode.focus` | `nullOr (enum [ "focus" "nofocus" ])` | `null` | Whether a new window takes focus, part of `layout_default_mode` |
| `programs.scroll.layout.defaultMode.reorderAuto` | `nullOr bool` | `null` | `reorder_auto` or `noreorder_auto` |
| `programs.scroll.layout.defaultMode.centerHorizontal` | `nullOr bool` | `null` | `center_horiz` or `nocenter_horiz` |
| `programs.scroll.layout.defaultMode.centerVertical` | `nullOr bool` | `null` | `center_vert` or `nocenter_vert` |
| `programs.scroll.layout.cycleSizeWrap` | `nullOr bool` | `null` | `cycle_size_wrap` |
| `programs.scroll.layout.alignResetAuto` | `nullOr bool` | `null` | `align_reset_auto` |
| `programs.scroll.layout.maximizeIfSingle` | `nullOr bool` | `null` | `maximize_if_single` |

### `programs.scroll.animations`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.animations.enable` | `nullOr bool` | `null` | `animations { enabled yes/no }` |
| `programs.scroll.animations.style` | `nullOr (enum [ "clip" "scale" ])` | `null` | `animations { style clip/scale }` |
| `programs.scroll.animations.default` | `nullOr submodule` | `null` | Default curve used by channels left null |
| `programs.scroll.animations.windowOpen` | `nullOr submodule` | `null` | Window-opening curve |
| `programs.scroll.animations.windowMove` | `nullOr submodule` | `null` | Curve for the `move` command |
| `programs.scroll.animations.windowSize` | `nullOr submodule` | `null` | Curve for size-changing commands |
| `programs.scroll.animations.workspaceSwitch` | `nullOr submodule` | `null` | Workspace-switching curve |
| `programs.scroll.animations.jump` | `nullOr submodule` | `null` | Entering/leaving jump mode |
| `programs.scroll.animations.overview` | `nullOr submodule` | `null` | Entering/leaving overview mode |
| `programs.scroll.animations.fadeIn` | `nullOr submodule` | `null` | Opacity curve for a new window while `windowOpen` animates |
| `programs.scroll.animations.fadeOut` | `nullOr submodule` | `null` | Opacity curve for a closing window |

Each animation channel submodule has the following leaves:

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.animations.<channel>.enable` | `bool` | `true` | `enabled yes/no` for this channel |
| `programs.scroll.animations.<channel>.duration` | `nullOr unsigned int` | `null` | Duration in milliseconds; omitted when null |
| `programs.scroll.animations.<channel>.curve` | `nullOr str` | `null` | Raw scroll curve text (`var <order> [ <points> ]`, optionally with an `off` clause); omitted when null |

### `programs.scroll.decoration`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.decoration.borderRadius` | `nullOr int` | `null` | `default_decoration border_radius <n>`; GPU-bound |
| `programs.scroll.decoration.shadow.enable` | `nullOr bool` | `null` | `default_decoration shadow true/false`; GPU-bound |
| `programs.scroll.decoration.shadow.dynamic` | `nullOr bool` | `null` | `default_decoration shadow_dynamic true/false` |
| `programs.scroll.decoration.shadow.size` | `nullOr int` | `null` | `default_decoration shadow_size <n>` |
| `programs.scroll.decoration.shadow.blur` | `nullOr int` | `null` | `default_decoration shadow_blur <n>` |
| `programs.scroll.decoration.shadow.offset` | `nullOr (listOf int)` | `null` | `default_decoration shadow_offset <x> <y>`; must be exactly two elements |
| `programs.scroll.decoration.shadow.color` | `nullOr str` | `null` | `default_decoration shadow_color <#RRGGBBAA>` |
| `programs.scroll.decoration.dim.enable` | `nullOr bool` | `null` | `default_decoration dim true/false`; GPU-bound |
| `programs.scroll.decoration.dim.color` | `nullOr str` | `null` | `default_decoration dim_color <#RRGGBBAA>` |

### `programs.scroll.jump`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.jump.labelKeys` | `nullOr str` | `null` | `jump_labels_keys <string> [<array of strings>]`, written raw |
| `programs.scroll.jump.labelColor` | `nullOr str` | `null` | `jump_labels_color <color>` |
| `programs.scroll.jump.labelBackground` | `nullOr str` | `null` | `jump_labels_background <color>` |
| `programs.scroll.jump.labelScale` | `nullOr (int or float)` | `null` | `jump_labels_scale <number>` |
| `programs.scroll.jump.labelSwallow` | `nullOr bool` | `null` | `jump_labels_swallow true/false` |

### `programs.scroll.gestures`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.gestures.scroll.enable` | `nullOr bool` | `null` | `gesture_scroll_enable true/false` |
| `programs.scroll.gestures.scroll.fingers` | `nullOr int` | `null` | `gesture_scroll_fingers <number>` |
| `programs.scroll.gestures.scroll.sensitivity` | `nullOr (int or float)` | `null` | `gesture_scroll_sensitivity <number>`; negative reverses direction |
| `programs.scroll.gestures.scroll.sensitivityMouse` | `nullOr (int or float)` | `null` | `gesture_scroll_sensitivity_mouse <number>`; negative reverses direction |

### `programs.scroll.bar`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.bar.enable` | `bool` | `false` | Write a `bar { ... }` block at all |
| `programs.scroll.bar.position` | `nullOr (enum [ "top" "bottom" ])` | `null` | `position top/bottom` |
| `programs.scroll.bar.statusCommand` | `nullOr str` | `null` | `status_command <command>`, run with `sh -c` |
| `programs.scroll.bar.scrollerIndicator` | `nullOr bool` | `null` | `scroller_indicator yes/no` |
| `programs.scroll.bar.trailsIndicator` | `nullOr bool` | `null` | `trails_indicator yes/no` |
| `programs.scroll.bar.colors` | `attrsOf str` | `{ }` | One line per key inside the bar's `colors { ... }` sub-block |

### `programs.scroll.outputs`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.outputs` | `attrsOf submodule` | `{ }` | Per-output settings, keyed by connector name or `"<make> <model> <serial>"` identity |
| `programs.scroll.outputs.<name>.resolution` | `nullOr str` | `null` | `output <name> resolution <spec>` |
| `programs.scroll.outputs.<name>.position` | `nullOr str` | `null` | `output <name> position <x> <y>`, written raw as one string |
| `programs.scroll.outputs.<name>.background` | `nullOr str` | `null` | `output <name> background <file> <mode>` or `<color> solid_color`, written raw |
| `programs.scroll.outputs.<name>.scale` | `nullOr (int or float)` | `null` | `output <name> scale <factor>` |
| `programs.scroll.outputs.<name>.layout.type` | `nullOr (enum [ "horizontal" "vertical" ])` | `null` | `output <name> layout_type` |
| `programs.scroll.outputs.<name>.layout.defaultWidth` | `nullOr (int or float)` | `null` | Per-output `layout_default_width` |
| `programs.scroll.outputs.<name>.layout.defaultHeight` | `nullOr (int or float)` | `null` | Per-output `layout_default_height` |

Output names are quoted in the generated file, so an identity containing spaces is parsed as
one name rather than silently misparsed.

### `programs.scroll.nixdesktop`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.nixdesktop.layout` | `nullOr str` | `null` | Name of a `nixdisplay.layouts.<name>` to translate into `output` blocks; an unresolvable name fails the build |
| `programs.scroll.nixdesktop.session` | `nullOr str` | `null` | Name of a `nixdesktop.sessions.<name>` whose `permittedDevices` feeds `permittedDrmDevices`; an unresolvable name fails the build |
| `programs.scroll.nixdesktop.permittedDrmDevices` | `listOf str` | derived (read-only) | `/dev/dri/by-path/*-card` paths resolved from `nixgpu.stableDevicePaths.devices.<name>.cardPath`, in claim order |

The `layout` translation inverts scroll's clockwise rotation vocabulary to nixdisplay's
counter-clockwise one, renders one stanza per monitor alias, normalises a plain
`WIDTHxHEIGHT@RATE` mode to add the literal `Hz` suffix scroll requires, passes a raw `modeline`
through verbatim, and renders only `disable` for a disabled output. `permittedDrmDevices`
drops a device name that does not resolve in `nixgpu.stableDevicePaths.devices`, rather than
throwing.

### Raw passthrough options

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.input` | `attrsOf (attrsOf str)` | `{ }` | Raw `input <device> { <key> <value> }` blocks |
| `programs.scroll.binds` | `attrsOf (nullOr str)` | `{ }` | Top-level `bindsym`; a `null` value emits `unbindsym` |
| `programs.scroll.modes` | `attrsOf (attrsOf (nullOr str))` | `{ }` | Generic `mode "<name>" { bindsym ... }` blocks; `null` entries are skipped |
| `programs.scroll.startup` | `listOf str` | `[ ]` | `exec <command>` lines, in order |
| `programs.scroll.lua` | `nullOr path` | `null` | Lua script symlinked to `~/.config/scroll/scroll.lua` |
| `programs.scroll.extraConfig` | `lines` | `""` | Raw config appended verbatim as the last section |
| `programs.scroll.softwareRendering.enable` | `bool` | `false` | Apply `mkDefault` software-rendering values: animations, shadow and dim off, border radius 0 |

`softwareRendering.enable` uses `mkDefault`, so an explicitly set `animations.enable`,
`decoration.shadow.enable`, `decoration.dim.enable` or `decoration.borderRadius` wins even when
it is true.

## IPC compatibility: `homeManagerModules.ipcCompat`

scroll speaks sway's IPC protocol but not its exact layout schema: it reports layout names
(`horizontal`, `vertical`) that strict sway clients reject. The repair lives in cscroll's
installed `scroll-swayipc-compat` executable. This module contains no proxy implementation; it
selects that executable by absolute store path, passes policy as command arguments, and
optionally declares its systemd user service.

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.ipcCompat.enable` | `bool` | `false` | Enable the strict-Sway IPC compatibility helper |
| `programs.scroll.ipcCompat.package` | `package` | `packages.<system>.scroll` | Package providing `bin/scroll-swayipc-compat` |
| `programs.scroll.ipcCompat.executable` | `str` | `"${package}/bin/scroll-swayipc-compat"` (read-only) | Absolute helper path |
| `programs.scroll.ipcCompat.socketName` | `str` | `"scroll-swaycompat.sock"` | Socket basename created inside `XDG_RUNTIME_DIR` |
| `programs.scroll.ipcCompat.serviceName` | `str` | `"scroll-ipc-compat"` | Name of the generated systemd user service |
| `programs.scroll.ipcCompat.favorites` | `listOf unsigned int` | `[ ]` | Numbered workspaces the helper retains, synthesises and whose empty events it suppresses; duplicates are removed |
| `programs.scroll.ipcCompat.socketPath` | `str` | `"%t/${socketName}"` (read-only) | Proxy socket using systemd's runtime-directory specifier |
| `programs.scroll.ipcCompat.unsetVariables` | `listOf str` | `[ "SCROLLSOCK" "I3SOCK" ]` (read-only) | Variables a strict client must unset so it reaches the proxy |
| `programs.scroll.ipcCompat.command` | `str` | executable, `--favorite` arguments and socket path (read-only) | Complete command for the proxy |
| `programs.scroll.ipcCompat.enableService` | `bool` | `true` | Declare the systemd user service |

A strict client must set `SWAYSOCK` to `programs.scroll.ipcCompat.socketPath` **and** unset the
variables in `unsetVariables`. Setting `SWAYSOCK` alone is bypassed: scroll exports `SCROLLSOCK`
into the systemd user environment, and sway client libraries probe it first.

## System install: `nixosModules.scroll`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `programs.scroll.enable` | `bool` | `false` | Install cscroll and every required external component, and register the wayland-sessions entry |
| `programs.scroll.package` | `package` | `packages.<system>.scroll` | scroll package to install |

When enabled, the module adds `cfg.package` and the required external components from
cscroll's `runtime-components.toml` (those with a `nixpkgs-package` mapping) to
`environment.systemPackages`, and adds `cfg.package` to
`services.displayManager.sessionPackages` so display managers list scroll as a session. When a
`nixdesktop.launcher.compositors` option tree is present, it also registers the Scroll
descriptor there. It does not generate `~/.config/scroll/config`.

## Arch/CachyOS: `systemManagerModules.scroll`

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixscroll.enable` | `bool` | `false` | Register the cscroll descriptor, install the package, materialise the manifest's Arch packages, and write `scroll-portals.conf` |
| `nixscroll.package` | `package` | `packages.<system>.scroll` | cscroll package registered with nixdesktop's compositor launcher |
| `nixscroll.portalFallback` | `str` | `"gtk"` | General portal backend for interfaces the wlroots backend does not implement |

When enabled, the module registers `nixdesktop.launcher.compositors.scroll`, installs the same
derivation into `environment.systemPackages`, adds the manifest's `arch-package` values to
`nixarch.packages.pacman`, and writes
`/etc/xdg-desktop-portal/scroll-portals.conf` with `replaceExisting = true`. The portal file
sets `default` to `portalFallback`, `ScreenCast` and `Screenshot` to `wlr`, and `Inhibit` to
`none`.

The external component list is read from cscroll's `runtime-components.toml`; with the locked
cscroll input it resolves to `swaybg`, `wlr-randr`, `xdg-desktop-portal-wlr` and
`xorg-xwayland`. The module asserts that every manifest component is required and carries a
`command` and `reason`, and that the capture portal retains the
`resources/scroll-portals.conf` configuration path.

## Usage

Add the flake input:

```nix
inputs.nixscroll.url = "git+https://git.corbet.ch/corbet-nix/nixscroll-corbet-ch.git?allRefs=1";
```

Then import the config-generation module in a home-manager module:

```nix
{ inputs, ... }:
{
  imports = [ inputs.nixscroll.homeManagerModules.scroll ];

  programs.scroll = {
    enable = true;
    settings = {
      modifier = "Mod4";
      terminal = "kitty";
      gaps.inner = 4;
      gaps.outer = 12;
    };
    layout.widths = [ 0.33333333 0.5 0.66666667 1.0 ];
    softwareRendering.enable = true;
    outputs."DP-1" = {
      resolution = "2560x1440@144Hz";
      position = "0 0";
    };
    binds."Mod4+Return" = "exec kitty";
    extraConfig = ''
      # appended verbatim, last
    '';
  };
}
```

To install scroll and list it in a display manager as well:

```nix
{ inputs, ... }:
{
  imports = [ inputs.nixscroll.nixosModules.scroll ];
  programs.scroll.enable = true;
}
```

On the Arch/CachyOS plane, import the system-manager module:

```nix
{ inputs, ... }:
{
  imports = [ inputs.nixscroll.systemManagerModules.scroll ];
  nixscroll.enable = true;
}
```

To use the strict-Sway IPC helper:

```nix
{ inputs, ... }:
{
  imports = [ inputs.nixscroll.homeManagerModules.ipcCompat ];

  programs.scroll.ipcCompat = {
    enable = true;
    # Zero is a real numbered Scroll/Sway workspace, not an alias for 10.
    favorites = [ 0 1 2 3 4 5 ];
  };
}
```

Then point the strict client at the proxy:

```nix
{ config, ... }:
{
  systemd.user.services.my-bar.Service = {
    Environment = [ "SWAYSOCK=${config.programs.scroll.ipcCompat.socketPath}" ];
    UnsetEnvironment = config.programs.scroll.ipcCompat.unsetVariables;
  };
}
```

## Family integration

### Flake inputs

| Input | Kind | Role |
|---|---|---|
| `cscroll` | non-flake git source, pinned in `flake.lock` | Runtime source containing Scroll, `scrollmsg` and the IPC helper; no Nix module |
| `scroll-flake` | `github:Diax170/scroll-flake` | Build recipe; `nixpkgs` follows this repo's nixpkgs, and both source inputs follow `cscroll` |
| `nixhost` | `git+https://git.corbet.ch/corbet-nix/nixhost-corbet-ch.git` | Provides `lib.probeFact`; `flake.nix` closes it over the config-generation module as a plain function argument |
| `nixpkgs` | `github:NixOS/nixpkgs/nixos-unstable` | Package set and module library |

`nixrescue` lists nixscroll as a flake input. nixscroll itself does not take nixdisplay,
nixdesktop, nixgpu or nixarch as inputs.

### Cross-repository reads and writes

The config-generation module reads sibling option trees defensively through
`lib.probeFact`, so a host that never composes those modules still evaluates:

- `nixdesktop.startup` is spliced into the generated config as `exec` lines, ordered before
  `programs.scroll.startup`. If nixdesktop is absent, the read yields an empty list. If the
  `startup` option was renamed, the probe emits a warning instead of silently rendering nothing.
- `nixdisplay.layouts` and `nixdisplay.monitors` are read when `programs.scroll.nixdesktop.layout`
  is set.
- `nixdesktop.sessions` is read when `programs.scroll.nixdesktop.session` is set.
- `nixgpu.stableDevicePaths.devices` resolves the permitted device names to stable card paths.

The NixOS module registers `nixdesktop.launcher.compositors.scroll` when that option tree is
composed. The system-manager module registers it whenever `nixscroll.enable` is true, and also
writes `nixarch.packages.pacman`.

## Checks and tests

`checks.<system>` contains the following outputs. The first eight exist on both declared
systems; the three runtime checks exist only on `x86_64-linux`.

| Check | What it verifies |
|---|---|
| `startup-contract` | Evaluates the home-manager module against a minimal stub. Asserts that `nixdesktop.startup` entries render as `exec` lines, that an absent nixdesktop renders nothing extra, that contract entries precede `programs.scroll.startup`, and that a renamed `startup` option warns exactly once. |
| `ipc-compat` | Evaluates the IPC module. Asserts the command path comes from the selected package, read-only options stay read-only, no proxy source is generated, favourites are unique and non-negative and become `--favorite` arguments, the flake's source follows are intact, Python is used only for `patchShebangs`, the build fails closed when the helper is missing, only `scroll` gets the Mesa wrapper, the socket and unset-variable options are correct, and the systemd unit is `Type=notify` with the expected ordering. |
| `layout-outputs` | Evaluates the home-manager module and checks the `nixdisplay.layouts`/`nixdisplay.monitors`/`nixdesktop.sessions` translation: transform inversion, quoted identities, alias fan-out, disabled outputs, connector matching, modeline passthrough, `Hz` normalisation, scale and position, build failures for unresolvable names, warnings for renamed tables, and `permittedDrmDevices` resolving to nixgpu `cardPath` values. |
| `virtual-outputs` | Checks the `virtualOutputs` translation: the `HEADLESS-<N+1>` numbering offset, one `scrollmsg` argument per output, no bare `output` block, and no line when no session or no virtual output is declared. |
| `config-accepted` | Builds the real scroll binary and runs `scroll --validate` over a rendered fixture covering a broad spread of options. It first proves the validator rejects a deliberately bad config, then greps stderr for rejected directives; the exit status is not used because `--validate` exits 0 even when it rejects directives. |
| `wrapper-contract` | Inspects the built `bin/.scroll-wrapped` executable and asserts it exports the EGL vendor file, `LIBGL_DRIVERS_PATH` and `GBM_BACKENDS_PATH`. |
| `arch-packages` | Evaluates the system-manager module: descriptor contents, package on the system path, the exact four-package pacman bundle, complete removal when disabled, and the portal file's path, replacement flag, routing and configurable fallback. |
| `nixos-integration` | Evaluates the NixOS module standalone and with a nixdesktop stub: installation and `sessionPackages` work without nixdesktop, and composition registers the complete descriptor. |
| `runtime-lifetime` (`x86_64-linux`) | Rebuilds scroll-unwrapped with AddressSanitizer and runs cscroll's own pytest suite. |
| `runtime-vm` (`x86_64-linux`) | Boots a NixOS VM, runs the packaged compositor headless under pixman, proves it owns a newly created IPC socket, exercises `scrollmsg`, and runs the compatibility helper with favourites. |
| `runtime-tty-gpu-vm` (`x86_64-linux`) | Boots a NixOS VM with `virtio_gpu` and seatd, starts the packaged wrapper on a real TTY/DRM backend with poisoned Mesa variables, and asserts the wrapper supplies working Mesa paths and that IPC reaches the compositor. |

`nix flake check` does not evaluate `homeManagerModules` or `systemManagerModules` on its own;
the evaluation checks above exist to cover those outputs.

To run the checks locally:

```sh
nix flake check
```

The repository's CI selects checks through `.ci/ccid.toml` and runs them with
`.ci/run-cached.sh`. The `verify` job selects `native` and `list` on push and pull request; the
`heavy` job selects `all-systems` and is manual only.

## Licence

Outbound licence is `MIT OR Apache-2.0`. See `LICENSE-MIT` and `LICENSE-APACHE`; every source file carries `SPDX-License-Identifier: MIT OR Apache-2.0`.
