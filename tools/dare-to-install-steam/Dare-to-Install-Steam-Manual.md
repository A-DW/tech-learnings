# Dare to Install Steam Manual

## Overview

This manual summarizes a challenge: installing Steam on Ubuntu 24.04 and working out why the first launch failed. Steam, installed from Ubuntu's APT packages, stopped with a user-namespace error even though namespaces were enabled. The cause turned out to be AppArmor, and an application-specific compatibility profile got Steam to its sign-in screen without changing the system-wide restriction.

The project is a recorded learning path, not a universal installer. It does not show a completed Business Tour installation, gameplay, or a captured rollback.

The full project lives in its own repository: [A-DW/dare-to-install-steam](https://github.com/A-DW/dare-to-install-steam). This file is the structured learning summary and quick reference.

---

## Starting point and evidence status

| Item | Recorded value |
|------|----------------|
| OS | Ubuntu 24.04, 64-bit |
| Install method | Ubuntu APT package `steam-installer`, launcher `/usr/games/steam` |
| Package version | `1:1.0.0.79~ds-2` in the captured package list |
| Steam data | `~/.steam/debian-installation` |
| Game of interest | Business Tour (Steam app ID `397900`, Windows build) |

| Outcome | Status in the source |
|---------|----------------------|
| Steam packages present, sign-in screen reached | Observed |
| Custom AppArmor profile loaded; global restriction still `1` | Observed |
| Account sign-in, game download, gameplay | Not demonstrated |
| Survives reboot or package update | Not demonstrated |
| Rollback executed with captured output | Not demonstrated |

---

## Why this approach was chosen

The error said user namespaces had to be enabled, but the checks showed they already were. Instead of reinstalling Steam or loosening system settings, the project narrowed the cause with kernel settings and audit logs, then added the smallest exception that made Steam's helper work. Ubuntu 24.04 restricts unprivileged user namespaces through AppArmor, so an application that needs them requires an explicit allowance.

Trade-off: the profile uses `flags=(unconfined)` with `userns`. That is a compatibility exception for the matched launch paths, **not** a restrictive sandbox. The source did not audit Steam's child processes.

---

## Exact procedure

### 1. Reproduce and read the error

Launch Steam from a terminal as the normal user:

```bash
steam
```

The recorded output:

```text
Steam runtime environment up-to-date!
bwrap: setting up uid map: Permission denied
Steam now requires user namespaces to be enabled.
```

### 2. Confirm what is installed

```bash
command -v steam
dpkg -l | grep -E '^ii[[:space:]]+steam'
snap list steam
```

Result: `/usr/games/steam`, the APT `steam-installer` package and related libraries, no Steam Snap. The Flatpak mention in the error was background, not evidence Flatpak was installed.

### 3. Check namespace settings

```bash
sysctl kernel.unprivileged_userns_clone \
       user.max_user_namespaces \
       kernel.apparmor_restrict_unprivileged_userns
```

Recorded values:

```text
kernel.unprivileged_userns_clone = 1
user.max_user_namespaces = 25255
kernel.apparmor_restrict_unprivileged_userns = 1
```

Namespaces were enabled and the limit was not zero, but the AppArmor restriction was active.

### 4. Compare ordinary user and root

```bash
unshare --user --map-root-user true
sudo unshare --user --map-root-user true
```

The ordinary-user test failed (`write failed /proc/self/uid_map: Operation not permitted`); the root test returned without output. The root result was used only to narrow the search, not as a reason to run `sudo steam`.

### 5. Read the kernel audit log

```bash
sudo journalctl -k -b --since "5 minutes ago" --no-pager \
  | grep -Ei 'apparmor|denied|userns|bwrap|steam'
```

It showed namespace creation transitioning from `unconfined` to `unprivileged_userns`, then denials involving `setpcap` and a write to `proc/.../uid_map`, for Steam's bundled `srt-bwrap` and `/usr/bin/bwrap`.

### 6. Find that the profile does not exist

```bash
sudo apparmor_parser -T -r /etc/apparmor.d/steam
```

The answer was `File /etc/apparmor.d/steam not found, skipping...`, and `aa-status` showed no Steam profile.

### 7. Create and load the exception

Before reusing this on another machine, check for an existing profile and whether a package owns it:

```bash
dpkg-query -S /etc/apparmor.d/steam
```

The profile that worked (also stored in the source as `configs/apparmor/steam`):

```bash
sudo tee /etc/apparmor.d/steam >/dev/null <<'EOF'
abi <abi/4.0>,
include <tunables/global>

profile steam /usr/{lib/steam/bin_steam.sh,games/steam} flags=(unconfined) {
    userns,
    include if exists <local/steam>
}
EOF
sudo apparmor_parser -T -r /etc/apparmor.d/steam
steam
```

`-r` replaces the loaded profile definition and `-T` skips the cached version. Steam then reached its sign-in screen.

### 8. Verify, and keep the claim narrow

```bash
sudo aa-status | grep -i steam
sysctl kernel.apparmor_restrict_unprivileged_userns
```

`aa-status` listed the `steam` profile and processes under it (Steam, shells, `srt-logger`), and the sysctl still returned `1`. The global restriction was not changed, AppArmor was not disabled, Steam was not run as root and `bwrap` was not made setuid.

---

## How Steam runs Windows games (Proton)

Getting Steam open does not answer how a Windows game runs on Ubuntu. The source's model:

| Game build | What runs |
|------------|-----------|
| Native Linux build | The Linux executable and its dependencies |
| Windows build with Proton | The Windows executable through Proton's compatibility components |
| Windows build incompatible with Proton | No guaranteed launch; downloading does not fix it |

- Proton uses Wine; it does not recompile or permanently convert the `.exe`, and it is not a Windows virtual machine.
- DXVK translates Direct3D 9/10/11 to Vulkan, vkd3d-proton translates Direct3D 12, and the Linux GPU driver still does the hardware work.
- Each game normally gets its own Wine prefix at `<SteamLibrary>/steamapps/compatdata/<APPID>/pfx/`; game files live under `<SteamLibrary>/steamapps/common/<game-directory>/`.
- Anti-cheat, launchers and DRM can still block a game, so the real game, hardware, driver and Proton version have to be tested.

The planned Business Tour test uses Steam's **Properties → Compatibility** option to force a specific Steam Play tool, starting with a current Steam-provided stable Proton version and recording the exact version. This is a plan; no result was captured.

---

## Rollback plan

The source records the rollback in the past tense but says no rollback output was captured. Back up saves, screenshots and settings first, and exit Steam.

```bash
sudo apparmor_parser -R /etc/apparmor.d/steam
sudo rm /etc/apparmor.d/steam

sudo apt-get --simulate purge steam-installer steam-devices \
  steam-libs:amd64 steam-libs:i386 steam-libs-i386:i386
sudo apt purge steam-installer steam-devices \
  steam-libs:amd64 steam-libs:i386 steam-libs-i386:i386
sudo apt-get --simulate autoremove
```

`-R` needs the profile file, so unload before deleting. `purge` does not remove home-directory data. The following **permanently deletes** the Steam installation, downloaded games and Proton prefixes (including local saves inside them) from these locations; inspect symlinks and extra libraries first, and run it as the normal user:

```bash
ls -ld -- "$HOME/.steam" "$HOME/.local/share/Steam"
rm -rf -- "$HOME/.steam" "$HOME/.local/share/Steam"
rm -f -- "$HOME/.steampath" "$HOME/.steampid"
```

Removing the `i386` architecture is a separate, optional decision because other software may need it:

```bash
dpkg --print-foreign-architectures
sudo dpkg --remove-architecture i386
```

Check for leftovers with `command -v steam`, `dpkg -l | grep -E '^ii[[:space:]]+steam'`, `sudo aa-status | grep -i steam` and the sysctl value (expected `1`).

---

## Common mistakes to avoid

| Mistake | Why it breaks things |
|---------|----------------------|
| Reloading a profile file that does not exist | `apparmor_parser` skips it; the file has to be created first |
| Reading "enable user namespaces" literally | The setting was already enabled; AppArmor was the restriction |
| Running `sudo steam` because the root `unshare` test worked | The root test was only a diagnostic comparison |
| Calling an `unconfined` profile a sandbox | It is a compatibility exception, not stronger confinement |
| Overwriting a package-supplied `/etc/apparmor.d/steam` | Check ownership with `dpkg-query -S` and review newer policy first |
| Typing `readlink -f user/games/steam` | The path is `/usr/games/steam` |
| Deleting `compatdata` casually | It can hold game settings and local saves |
| Removing `i386` or purging all `:i386` packages blindly | The architecture is system-wide; other packages may need it, and `--force-architecture` bypasses a safety check |
| Treating a launched Steam as proof a game works | Sign-in, downloads and Proton compatibility were not demonstrated |

---

## Troubleshooting

| Symptom | Likely cause | What to check or fix |
|---------|--------------|----------------------|
| `bwrap: setting up uid map: Permission denied` | AppArmor restricts Steam's helper | `sysctl` values, `journalctl -k` audit denials |
| `File /etc/apparmor.d/steam not found, skipping...` | No Steam profile exists | Create the profile, then load it with `apparmor_parser -T -r` |
| Steam still fails after the profile | Profile not loaded, or paths differ | `sudo aa-status \| grep -i steam`, launcher path with `command -v steam` |
| Windows game will not launch | Proton compatibility, anti-cheat or driver issue | Current reports, Proton version, graphics driver |
| Steam data seems missing after removal | Non-default library or symlinks | `ls -ld`, `readlink -f`, Steam Storage settings |

---

## Observations (not stated in the source docs)

These come from comparing files in the source repository:

- The source README says an executed rollback was not demonstrated, while the rollback chapter is written in the past tense. Its evidence README says rollback results were not invented, so this manual treats the rollback as a plan.
- The source has no license file; its README says none has been selected.

---

## Final working state

```text
OS:        Ubuntu 24.04, Steam from APT (steam-installer), /usr/games/steam
Fix:       /etc/apparmor.d/steam (flags=(unconfined), userns) loaded with apparmor_parser
Global:    kernel.apparmor_restrict_unprivileged_userns = 1 (unchanged)
Result:    Steam reaches its sign-in screen
Not shown: sign-in, Business Tour download or gameplay, captured rollback
```

Full project and documentation: [A-DW/dare-to-install-steam](https://github.com/A-DW/dare-to-install-steam)
