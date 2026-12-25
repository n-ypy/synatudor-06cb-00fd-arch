# Synaptics 06cb:00fd fingerprint reader on Arch Linux

An Arch package that makes the Synaptics `06cb:00fd` fingerprint reader work with fprintd. It has been
used on a Lenovo ThinkPad E14 Gen 3 for the lock screen (hyprlock), polkit prompts and Bitwarden.

Check that you have this reader:

    lsusb -d 06cb:00fd

As far as I know, no native Linux driver works with it yet. This package uses
[synaTudor](https://github.com/Popax21/synaTudor), which runs the Windows driver in a separate, sandboxed
process and connects it to libfprint. The support for this reader is
[Manasi-ish's work](https://github.com/Popax21/synaTudor/pull/71). Added here are two patches and the Arch packaging:

- `0001-shutdown-fixes.patch`: adds two missing Windows functions and fixes a double free, so the driver
  shuts down cleanly ([sent upstream in part](https://github.com/Manasi-ish/synaTudor/pull/1))
- `0002-restart-dead-host.patch`: when the driver process dies during a scan, it is restarted and the scan
  carries on. Without it, a USB error leaves the lock screen saying the reader is disconnected.
  ([sent upstream](https://github.com/Popax21/synaTudor/pull/82) in a slightly newer version)

**No Lenovo files are in this repo.** The build downloads the driver from Lenovo's site and checks its
checksum. The package you build contains those files, so keep it to yourself.

## Before you start

- This is an unofficial project, tested on one laptop. Use it at your own risk, and keep your password working.
- The reader gets paired with Linux. If you also use it in Windows, you may have to set up Windows Hello
  fingerprint again.
- It replaces `libfprint` with `libfprint-tod`, a version that can load external drivers.

## Install

1. Install `libfprint-tod` from the AUR, and answer yes to replacing `libfprint`:

       yay -S libfprint-tod

   Without an AUR helper:

       sudo pacman -S --needed base-devel git
       gpg --recv-keys D4C501DA48EB797A081750939449C2F50996635F
       git clone https://aur.archlinux.org/libfprint-tod.git
       cd libfprint-tod && makepkg -si && cd ..

2. Build and install the driver:

       git clone https://github.com/n-ypy/synatudor-06cb-00fd-arch.git
       cd synatudor-06cb-00fd-arch && makepkg -si

3. Enroll a finger and test it. Restart first if the reader isn't found.

       fprintd-enroll
       fprintd-verify

**Omarchy:** do steps 1 and 2, then run Omarchy's own fingerprint setup instead of step 3 and the next section.
It keeps `libfprint-tod` when it's already installed. (Read from the v4.6.3 scripts and tried with its packages,
not yet on a real install.)

## Use it

**hyprlock**, in `~/.config/hypr/hyprlock.conf`:

    auth {
        fingerprint {
            enabled = true
        }
    }

**polkit prompts**, in `/etc/pam.d/polkit-1`. You need a polkit agent running, such as `hyprpolkitagent`.

    #%PAM-1.0
    auth      sufficient  pam_fprintd.so max-tries=3 timeout=10
    auth      include     system-auth
    account   include     system-auth
    password  include     system-auth
    session   include     system-auth

**Bitwarden** (the `bitwarden` package) needs polkit prompts working first. Then:

    sudo install -Dm644 bitwarden/com.bitwarden.Bitwarden.policy -t /usr/share/polkit-1/actions/

In the desktop app, turn on "Unlock with system authentication" and "Close to tray icon". The fingerprint button
stays grey after each app start until you've typed the master password once. That's how Bitwarden works on Linux.

**Bitwarden in Brave:** turn on browser integration in the desktop app, then:

    install -Dm644 bitwarden/com.8bit.bitwarden.json -t ~/.config/BraveSoftware/Brave-Browser/NativeMessagingHosts/

Restart Brave and turn on biometrics in the extension.

## Problems

- **Logs:** `journalctl -b -u fprintd -u tudor-host-launcher`
- **The reader stopped answering:** `sudo systemctl restart fprintd tudor-host-launcher`
- **The driver dies around sleep:** a known problem with glibc 2.44 and newer. See
  [#72](https://github.com/Popax21/synaTudor/pull/72) and [#80](https://github.com/Popax21/synaTudor/pull/80).
  Those fixes aren't in this package.

Not tested: sleep, and other `06cb` readers. The udev rule here only covers `06cb:00fd`.

## Remove

Undo the changes from "Use it" first, then:

    sudo pacman -R libfprint-tod1-synatudor-00fd
    sudo pacman -S libfprint

If `pacman -Q libfprint-tod-debug` finds something, that's a leftover from the AUR build and can go too.

## Credits and licence

[Popax21](https://github.com/Popax21/synaTudor) and contributors for synaTudor,
[Manasi-ish](https://github.com/Manasi-ish/synaTudor) for `06cb:00fd` support, and nezu for the AUR's `libfprint-tod`.

LGPL-2.1, the same as synaTudor (see `LICENSE`). The Windows driver belongs to its owners and isn't covered by it.
Not affiliated with Lenovo, Synaptics or Bitwarden.
