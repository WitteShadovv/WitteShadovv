<p>
<a href="https://witteshadovv.dev"><picture><source media="(prefers-color-scheme: light)" srcset="assets/computer-light.svg"><img src="assets/computer-dark.svg" width="100%" height="318" alt="A laptop, opened up from the outside in. Network: the browser reaches a website through three stations of Tor, but a red line goes straight there and gives away your address. It is the request for favicon.ico. Apps: two windows, each in a box of glass. System: three rooms, one door is broken open and two stay locked. Disk: a drive, above it a layer that looks like noise, and the layer of ordinary folders that others see. A light walks through the four places one after the other, and for a moment the noise turns into two folders."></picture></a>
</p>

**What does your computer give away about you?** I build privacy and security tooling for Linux and check exactly that.

- **Network:** the red line is real. Brave's window with Tor could show a site your real address. I [reported it](https://witteshadovv.dev/notes/brave-tor-sidebar-favicon-leak/), and [the fix](https://github.com/brave/brave-core/pull/40214) was out six days later. I also maintain [Portmaster](https://witteshadovv.dev/notes/portmaster-on-nixos/), a firewall for single apps, in nixpkgs.
- **Apps:** [flatnix](https://github.com/WitteShadovv/flatnix) runs your NixOS desktop apps in a sandbox. Each app gets the permissions Flathub lists for it.
- **System:** [nixos-selinux](https://github.com/WitteShadovv/nixos-selinux) brings Fedora's SELinux policy to NixOS. A break-in stays in the service it hit.
- **Disk:** [NAILS](https://github.com/WitteShadovv/nails) opens a hidden session on an ordinary system. Alpha, from my [master's thesis](https://urn.kb.se/resolve?urn=urn:nbn:se:su:diva-256198), where I [searched the disk](https://witteshadovv.dev/notes/forensic-residue-hidden-nixos/) for traces.

<details>
<summary><b>Nerd mode</b></summary>

#### How one small icon got past Tor

A page in a window with Tor, then a click on <kbd>+</kbd> in the sidebar, seen in `brave://net-export`:

```diff
  duckduckgo.com/              SOCKS5
- duckduckgo.com/favicon.ico   DIRECT
```

`ImageFetcherServiceFactory::GetForKey(profile_->GetProfileKey())` reads as if the request belongs to the Tor window. Chromium builds that service on `SystemNetworkContextManager::GetSharedURLLoaderFactory()`, the network of the whole system, where the Tor proxy is not set. Whether a request goes through Tor depends on the network context it uses, not on the profile it was keyed by. [The whole story](https://witteshadovv.dev/notes/brave-tor-sidebar-favicon-leak/)

#### How a firewall knows an app whose path changes with every update

```nix
services.portmaster = {
  enable = true;
  profiles.Firefox = {
    packages = [ pkgs.firefox ];
  };
};
```

Portmaster knows an app by its path, and on NixOS the path changes with every store hash. While we tested it, every rebuild silently dropped the rules. Now the module writes fingerprints that ignore the hash and the version, and that also match the `.program-wrapped` files that Nix makes. [How to use it](https://witteshadovv.dev/notes/portmaster-on-nixos/)

#### What forensic tools found after a hidden session

```diff
  shell history            absent
  recently used files      absent
  Brave and Firefox state  absent
  SSH state                absent
  thumbnails               absent
- /persist/var/lib/nixos   832 lines
```

When NAILS switches, NixOS writes its lists of users and groups again. I do not count these 832 changed lines as a leak of the session, but they are visible. One test on one virtual machine is no proof that nothing can be found. [What I checked, and with what](https://witteshadovv.dev/notes/forensic-residue-hidden-nixos/)

#### How to write to a disk that Linux calls read-only

```console
# mkfs.ext4 /dev/sdX
# mount /dev/sdX /mnt
# blockdev --setro /dev/sdX
# echo hello > /mnt/file
# sync
# dmesg | tail -n 1
Trying to write to read-only block-device sdX
```

The kernel logs this line and then writes the file. `bio_check_ro()` only warns, so `blockdev --setro` protects against mistakes, but it is not a write blocker. [What else got through on Linux 7.3](https://witteshadovv.dev/notes/read-only-block-device-still-takes-writes/)

</details>

[Notes](https://witteshadovv.dev/notes/) · [security@witteshadovv.dev](mailto:security@witteshadovv.dev) · [PGP](https://witteshadovv.dev/pgp-key.asc) `FCEB 73CE 73A7 00A8 8548 F25D CB4B BA75 1B7B 4D4D`
