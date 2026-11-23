# Local Build & Install Guide (IME + Fontconfig Fix Fork)

This document explains how to build and install this Ghostty fork (`fix/gtk-preedit-cursor`) on a Linux machine without replacing any system-installed Ghostty package.

## What Is Included in This Fork

Branch `fix/gtk-preedit-cursor` sits on top of the latest upstream stable release tag (currently `v1.4.0`) with the following patches:

1. **Native GTK IME composition cursor** (`fix(gtk): render the native cursor during IME composition`) — renders Ghostty's native cursor (preserving style, color, opacity, blinking, CJK width, and line-end clipping) during IME preedit.
2. **Duplicate IME cursor guard** (`fix(gtk): avoid duplicate cursors for inline IME preedit`) — prevents drawing a second cursor when the IME already renders its own inline cursor.
3. **Fontconfig symbol isolation** (`fix(fontconfig): hide static fontconfig symbols to prevent dynamic interposition`) — compiles bundled static `libfontconfig.a` with hidden ELF visibility so GTK4/Pango/Cairo bind 100% of their `Fc*` calls to system `libfontconfig.so.1`, eliminating the renderer-thread Fontconfig segfault (`cpnei/ghostty#1`).

## Installation Layout

All files are installed per-user and leave `/usr/bin/ghostty` untouched:

| Path | Purpose |
| --- | --- |
| `~/.local/opt/ghostty-native-ime/` | Installed `bin/ghostty` and `share/` resources |
| `~/.local/bin/ghostty` | Wrapper script setting `GHOSTTY_BIN_DIR` and `GHOSTTY_RESOURCES_DIR` |
| `~/.local/share/applications/com.mitchellh.ghostty.desktop` | User desktop launcher overriding the system app menu entry |
| `~/.config/ghostty/config` | Shared with system Ghostty (no migration needed) |

---

## Quick Start (Automated Script)

If you have Docker (or the native GTK 4 build dependencies) installed, [`scripts/ghostty-update`](scripts/ghostty-update) automates downloading the pinned Zig version, building with debug symbols (`-Doptimize=ReleaseFast -Dstrip=false`), installing into `~/.local/opt/ghostty-native-ime`, creating `~/.local/bin/ghostty`, and installing the desktop entry:

```bash
mkdir -p ~/Projects
git clone -b fix/gtk-preedit-cursor https://github.com/cpnei/ghostty.git ~/Projects/ghostty
cd ~/Projects/ghostty
./scripts/ghostty-update --no-rebase
```

- On a different Ubuntu version (e.g., Ubuntu 24.04), match the Docker base image to your host:
  ```bash
  GHOSTTY_BASE_IMAGE=ubuntu:24.04 ./scripts/ghostty-update --no-rebase
  ```
- Make sure `$HOME/.local/bin` precedes `/usr/bin` in your `PATH`, then close all existing Ghostty windows and relaunch Ghostty.
- Optionally copy the script into `~/.local/bin/ghostty-update` if you want to run `ghostty-update` from anywhere.

The sections below document every step manually in detail.

---

## Prerequisites

- **OS / Arch**: Linux `x86_64` with GTK 4 and libadwaita runtime libraries installed (e.g., Ubuntu 24.04 / 26.04, Fedora, Arch).
- **Tools**: `git`, `curl`, `tar`, `xz`.
- **Build Environment** (choose one):
  - **Option A (Recommended): Docker** — avoids installing `-dev` packages on the host.
  - **Option B: Native host toolchain** — install GTK 4 / libadwaita / Blueprint dev packages directly on the host.

> **Important (Docker base image compatibility):** When building inside Docker, the container's base distro should match (or be older than) your host's `glibc` and GTK4/libadwaita runtime ABI (for example, `ubuntu:26.04` for an Ubuntu 26.04 host, or `ubuntu:24.04` for an Ubuntu 24.04 host). If the container has a newer `glibc` or `libadwaita` than the host, the resulting binary will fail to start on the host.

---

## Step 1: Clone the Fork

```bash
mkdir -p ~/Projects
git clone -b fix/gtk-preedit-cursor https://github.com/cpnei/ghostty.git ~/Projects/ghostty
cd ~/Projects/ghostty
```

If you also plan to rebase onto future upstream Ghostty releases on this machine, configure both remotes:

```bash
git remote rename origin fork
git remote add origin https://github.com/ghostty-org/ghostty.git
git fetch origin --tags
```

---

## Step 2: Get the Required Zig Compiler

Ghostty pins its required Zig version in `build.zig.zon` (currently `0.17.0` for Ghostty `v1.4.0`). Download the matching official Linux binary into a local cache directory:

```bash
cd ~/Projects/ghostty
REQ_ZIG_VER="$(sed -n 's/.*\.minimum_zig_version = "\([^"]*\)".*/\1/p' build.zig.zon | head -n 1)"
TOOLS_DIR="$HOME/.cache/ghostty-build-tools"
mkdir -p "$TOOLS_DIR/cache"

if [[ ! -x "$TOOLS_DIR/zig-x86_64-linux-${REQ_ZIG_VER}/zig" ]]; then
  curl -fL "https://ziglang.org/download/${REQ_ZIG_VER}/zig-x86_64-linux-${REQ_ZIG_VER}.tar.xz" \
    -o "$TOOLS_DIR/zig-${REQ_ZIG_VER}.tar.xz"
  tar -xJf "$TOOLS_DIR/zig-${REQ_ZIG_VER}.tar.xz" -C "$TOOLS_DIR"
fi

ZIG_BIN="$TOOLS_DIR/zig-x86_64-linux-${REQ_ZIG_VER}/zig"
"$ZIG_BIN" version
```

---

## Step 3: Build Ghostty (with Debug Symbols)

We build with `-Doptimize=ReleaseFast -Dstrip=false` so Ghostty runs at full release speed while keeping DWARF debug symbols for crash stack traces.

### Option A: Build with Docker (Recommended on Ubuntu)

1. Build a reusable builder image (replace `ubuntu:26.04` if your host is on a different Ubuntu release):

   ```bash
   docker build -t ghostty-builder:ubuntu-26.04 - <<'DOCKERFILE'
   FROM ubuntu:26.04
   ENV DEBIAN_FRONTEND=noninteractive
   RUN apt-get update && apt-get install -y --no-install-recommends \
       blueprint-compiler \
       ca-certificates \
       curl \
       gettext \
       git \
       libadwaita-1-dev \
       libbz2-dev \
       libfontconfig-dev \
       libfreetype-dev \
       libglib2.0-dev-bin \
       libgtk-4-dev \
       libgtk4-layer-shell-dev \
       libharfbuzz-dev \
       libonig-dev \
       libwayland-dev \
       libx11-dev \
       libxcursor-dev \
       libxi-dev \
       libxml2-utils \
       libxrandr-dev \
       meson \
       ninja-build \
       pkg-config \
       wayland-protocols \
       && sed -i 's/-mfpmath=sse -msse -msse2//g' /usr/lib/x86_64-linux-gnu/pkgconfig/graphene-1.0.pc \
       && sed -i 's/-Wl,--export-dynamic//g' /usr/lib/x86_64-linux-gnu/pkgconfig/gmodule-2.0.pc \
       && curl -fL https://gitlab.gnome.org/GNOME/blueprint-compiler/-/archive/v0.20.0/blueprint-compiler-v0.20.0.tar.gz \
          | tar -xz -C /tmp \
       && meson setup /tmp/bp-build /tmp/blueprint-compiler-v0.20.0 --prefix=/usr \
       && ninja -C /tmp/bp-build install \
       && rm -rf /tmp/bp-build /tmp/blueprint-compiler-v0.20.0 /var/lib/apt/lists/*
   DOCKERFILE
   ```

   > **Why those two extra tweaks are in the Dockerfile:**
   > - Zig 0.17's stricter `pkg-config` parser rejects `-mfpmath=sse -msse -msse2` in Ubuntu's `graphene-1.0.pc` and `-Wl,--export-dynamic` in `gmodule-2.0.pc`.
   > - Ghostty `v1.4.0` requires `blueprint-compiler >= 0.20.0`, while Ubuntu 26.04's apt package ships `0.19.0`.

2. Compile Ghostty into a staging directory:

   ```bash
   REPO_DIR="$HOME/Projects/ghostty"
   TOOLS_DIR="$HOME/.cache/ghostty-build-tools"
   STAGING_DIR="$(mktemp -d "$HOME/.local/opt/ghostty-native-ime.staging.XXXXXX")"
   mkdir -p "$HOME/.local/opt" "$TOOLS_DIR/cache"

   docker run --rm \
     --user "$(id -u):$(id -g)" \
     -e HOME="$HOME" \
     -e ZIG_GLOBAL_CACHE_DIR="$TOOLS_DIR/cache" \
     -v "$REPO_DIR:$REPO_DIR" \
     -v "$TOOLS_DIR:$TOOLS_DIR" \
     -v "$STAGING_DIR:$STAGING_DIR" \
     -w "$REPO_DIR" \
     ghostty-builder:ubuntu-26.04 \
     "$ZIG_BIN" build \
       -p "$STAGING_DIR" \
       -Doptimize=ReleaseFast \
       -Dstrip=false
   ```

### Option B: Build Natively on the Host

Install your distribution's GTK 4, libadwaita, gtk4-layer-shell, gettext, pkg-config, and `blueprint-compiler >= 0.20.0` development packages (see upstream `HACKING.md` / `PACKAGING.md` for distro-specific package names), then run:

```bash
cd ~/Projects/ghostty
mkdir -p "$HOME/.local/opt"
STAGING_DIR="$(mktemp -d "$HOME/.local/opt/ghostty-native-ime.staging.XXXXXX")"

ZIG_GLOBAL_CACHE_DIR="$HOME/.cache/ghostty-build-tools/cache" \
  "$ZIG_BIN" build \
    -p "$STAGING_DIR" \
    -Doptimize=ReleaseFast \
    -Dstrip=false
```

*(If a native build on Ubuntu/Debian fails with a Zig `pkg-config` flag error for `graphene-1.0` or `gmodule-2.0`, either use Option A with Docker or copy those two `.pc` files into a local directory, strip `-mfpmath=sse -msse -msse2` / `-Wl,--export-dynamic`, and prepend that directory to `PKG_CONFIG_PATH`.)*

### Optional: Run Targeted IME Tests

```bash
# Native:
"$ZIG_BIN" build test -Dtest-filter=preedit

# Or inside the Docker builder image:
docker run --rm --user "$(id -u):$(id -g)" \
  -e HOME="$HOME" -e ZIG_GLOBAL_CACHE_DIR="$TOOLS_DIR/cache" \
  -v "$REPO_DIR:$REPO_DIR" -v "$TOOLS_DIR:$TOOLS_DIR" -w "$REPO_DIR" \
  ghostty-builder:ubuntu-26.04 \
  "$ZIG_BIN" build test -Dtest-filter=preedit
```

---

## Step 4: Install & Apply Locally

### 1. Copy the Build Output

```bash
INSTALL_PREFIX="$HOME/.local/opt/ghostty-native-ime"
mkdir -p "$INSTALL_PREFIX/bin" "$INSTALL_PREFIX/share"
cp -a --remove-destination "$STAGING_DIR/bin/." "$INSTALL_PREFIX/bin/"
cp -a --remove-destination "$STAGING_DIR/share/." "$INSTALL_PREFIX/share/"
rm -rf "$STAGING_DIR"
```

### 2. Create the CLI Wrapper (`~/.local/bin/ghostty`)

```bash
mkdir -p "$HOME/.local/bin"
cat > "$HOME/.local/bin/ghostty" <<'EOF'
#!/bin/sh
# Launch the locally compiled Ghostty with native IME composition cursors.
native_prefix="$HOME/.local/opt/ghostty-native-ime"
export GHOSTTY_BIN_DIR="$native_prefix/bin"
export GHOSTTY_RESOURCES_DIR="$native_prefix/share/ghostty"
exec "$native_prefix/bin/ghostty" "$@"
EOF
chmod +x "$HOME/.local/bin/ghostty"
```

Make sure `$HOME/.local/bin` precedes `/usr/bin` in your `PATH` (for example in `~/.profile`, `~/.bashrc`, or `~/.zshrc`):

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 3. Override the Desktop Application Launcher

Create `~/.local/share/applications/com.mitchellh.ghostty.desktop` so launching Ghostty from your application menu or shortcut (`Ctrl+Alt+T`) uses the local build instead of `/usr/bin/ghostty`:

```bash
mkdir -p "$HOME/.local/share/applications"
cat > "$HOME/.local/share/applications/com.mitchellh.ghostty.desktop" <<EOF
[Desktop Entry]
Version=1.0
Name=Ghostty
Type=Application
Comment=A terminal emulator
TryExec=${HOME}/.local/bin/ghostty
Exec=${HOME}/.local/bin/ghostty --gtk-single-instance=true --shell-integration-features=ssh-env
Icon=com.mitchellh.ghostty
Categories=System;TerminalEmulator;
Keywords=terminal;tty;pty;
StartupNotify=true
StartupWMClass=com.mitchellh.ghostty
Terminal=false
Actions=new-window;
X-GNOME-UsesNotifications=true
X-TerminalArgExec=-e
X-TerminalArgTitle=--title=
X-TerminalArgAppId=--class=
X-TerminalArgDir=--working-directory=
X-TerminalArgHold=--wait-after-command
DBusActivatable=false
X-KDE-Shortcuts=Ctrl+Alt+T

[Desktop Action new-window]
Name=New Window
Exec=${HOME}/.local/bin/ghostty --gtk-single-instance=true --shell-integration-features=ssh-env
EOF

command -v update-desktop-database >/dev/null 2>&1 \
  && update-desktop-database "$HOME/.local/share/applications" || true
```

> **Why `DBusActivatable=false` matters:** If a system Ghostty package is also installed, desktop environments like GNOME/KDE may otherwise D-Bus-activate `/usr/bin/ghostty` and ignore `Exec=`. Setting `DBusActivatable=false` forces the launcher to execute `~/.local/bin/ghostty`.

### 4. Restart Ghostty

Close **all** existing Ghostty windows first (because `--gtk-single-instance=true` attaches new windows to any still-running Ghostty process), then launch Ghostty again.

---

## Step 5: Verify the Installation

Run these checks on the target machine:

```bash
# 1. Confirm PATH resolves to the wrapper:
which ghostty
# Expected: /home/<user>/.local/bin/ghostty

# 2. Confirm version and build config:
ghostty --version
# Expected: Ghostty 1.4.0-fix-gtk-preedit-cursor+<commit> (build mode: .fast)

# 3. Confirm debug symbols are preserved:
file "$HOME/.local/opt/ghostty-native-ime/bin/ghostty"
# Expected: ... with debug_info, not stripped

# 4. Confirm zero Fontconfig symbols leak into .dynsym (cpnei/ghostty#1 fix):
nm -D --defined-only "$HOME/.local/opt/ghostty-native-ime/bin/ghostty" | grep ' Fc'
# Expected: no output (exit status 1)

# 5. Confirm the running Ghostty process uses the local binary:
readlink -f "/proc/$(pgrep -nx ghostty)/exe"
# Expected: /home/<user>/.local/opt/ghostty-native-ime/bin/ghostty
```

---

## Updating Later on Another Machine

When new commits or upstream rebases are pushed to `fork/fix/gtk-preedit-cursor`:

```bash
cd ~/Projects/ghostty
git fetch fork
git checkout fix/gtk-preedit-cursor
git reset --hard fork/fix/gtk-preedit-cursor
```

Then repeat **Step 2** (in case `build.zig.zon` bumped the Zig version), **Step 3**, and **Step 4.1**, and restart Ghostty.

---

## Reverting to System Ghostty

To undo the local override and fall back to `/usr/bin/ghostty`:

```bash
rm -f "$HOME/.local/bin/ghostty"
rm -f "$HOME/.local/share/applications/com.mitchellh.ghostty.desktop"
rm -rf "$HOME/.local/opt/ghostty-native-ime"
command -v update-desktop-database >/dev/null 2>&1 \
  && update-desktop-database "$HOME/.local/share/applications" || true
```

Your `~/.config/ghostty/config` and system `/usr/bin/ghostty` remain intact.
