<p>
<a href="https://witteshadovv.dev">
  <picture>
    <source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/hero-phone-light.svg">
    <source media="(max-width: 900px)" srcset="assets/hero-phone-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-dark.svg" width="830" alt="WitteShadovv. I build privacy and security tooling for Linux and test what it leaves behind. A terminal shows the latest results, beside it are the facts about me and a log of what I published.">
  </picture>
</a>
</p>

Cyber Security Engineer in Zürich with an MSc in Information Security from Stockholm University. 8+ years with Linux systems, 4 years in technical roles at ETH Zürich. I report bugs in privacy software, maintain Portmaster in nixpkgs, and build NAILS, flatnix and nixos-selinux.

<p>
<a href="https://witteshadovv.dev"><picture><source media="(prefers-color-scheme: light)" srcset="assets/button-site-light.svg"><img src="assets/button-site-dark.svg" alt="witteshadovv.dev"></picture></a><a href="https://witteshadovv.dev/notes/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/button-notes-light.svg"><img src="assets/button-notes-dark.svg" alt="Notes"></picture></a><a href="https://witteshadovv.dev/rss.xml"><picture><source media="(prefers-color-scheme: light)" srcset="assets/button-rss-light.svg"><img src="assets/button-rss-dark.svg" alt="RSS"></picture></a><a href="#contact"><picture><source media="(prefers-color-scheme: light)" srcset="assets/button-contact-light.svg"><img src="assets/button-contact-dark.svg" alt="Contact"></picture></a>
</p>

<h2 id="projects"><a href="https://witteshadovv.dev/#work"><picture><source media="(prefers-color-scheme: light)" srcset="assets/title-projects-light.svg"><img src="assets/title-projects-dark.svg" alt="Projects"></picture></a></h2>

<p>
<a href="https://github.com/WitteShadovv/nails"><picture><source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/nails-phone-light.svg"><source media="(max-width: 900px)" srcset="assets/nails-phone-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/nails-light.svg"><img src="assets/nails-dark.svg" width="415" align="top" alt="NAILS, alpha. Hide a session: a switch turns the unreadable files of an encrypted volume into readable ones."></picture></a><a href="https://github.com/WitteShadovv/deferred-apps"><picture><source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/deferred-apps-phone-light.svg"><source media="(max-width: 900px)" srcset="assets/deferred-apps-phone-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/deferred-apps-light.svg"><img src="assets/deferred-apps-dark.svg" width="415" align="top" alt="deferred-apps, maintained. Save disk space: apps are in the launcher, but only a script of 5 KB is on the disk until the first start."></picture></a><a href="https://github.com/WitteShadovv/flatnix"><picture><source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/flatnix-phone-light.svg"><source media="(max-width: 900px)" srcset="assets/flatnix-phone-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/flatnix-light.svg"><img src="assets/flatnix-dark.svg" width="415" align="top" alt="flatnix, early stage. Contain an app: Document Viewer may read your home folder and use the microphone, but not change files or use the network. Each permission is a switch."></picture></a><a href="https://github.com/WitteShadovv/nixos-selinux"><picture><source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/nixos-selinux-phone-light.svg"><source media="(max-width: 900px)" srcset="assets/nixos-selinux-phone-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/nixos-selinux-light.svg"><img src="assets/nixos-selinux-dark.svg" width="415" align="top" alt="nixos-selinux, experimental. Contain a service: someone breaks into nginx. Port 80 and the website are open, your files, passwords and SSH keys stay locked."></picture></a>
</p>

- **[NAILS](https://github.com/WitteShadovv/nails)** runs a hidden session on a decoy NixOS, Debian or Ubuntu system, against offline disk examination. Docs at [nails.run](https://nails.run).
- **[deferred-apps](https://github.com/WitteShadovv/deferred-apps)** shows apps as installed on NixOS and Home Manager, and downloads them on their first start.
- **[flatnix](https://github.com/WitteShadovv/flatnix)** runs the GUI apps from nixpkgs in bubblewrap, with the permissions Flathub lists for them.
- **[nixos-selinux](https://github.com/WitteShadovv/nixos-selinux)** runs NixOS services under Fedora's targeted SELinux policy, plus a small set of extra rules. Experimental.

<h2 id="disclosure"><a href="https://witteshadovv.dev/notes/brave-tor-sidebar-favicon-leak/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/title-disclosure-light.svg"><img src="assets/title-disclosure-dark.svg" alt="Disclosure"></picture></a></h2>

**Brave's Tor window fetched sidebar favicons outside Tor.** Adding a page to the sidebar sent a request to that site from the real IP address.

<p>
<a href="https://witteshadovv.dev/notes/brave-tor-sidebar-favicon-leak/">
  <picture>
    <source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/leak-phone-light.svg">
    <source media="(max-width: 900px)" srcset="assets/leak-phone-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/leak-light.svg">
    <img src="assets/leak-dark.svg" width="830" alt="The page is requested through Tor, the sidebar requests favicon.ico past Tor. The site's log shows both, the second one from your real IP.">
  </picture>
</a>
</p>

Reported on HackerOne on 2026-09-24, fixed in Brave 1.96.60 on 2026-09-30, with credit in the [release notes](https://community.brave.app/t/release-channel-1-96-60/659016).

[Write-up](https://witteshadovv.dev/notes/brave-tor-sidebar-favicon-leak/) · [brave/brave-core#40214](https://github.com/brave/brave-core/pull/40214)

<h2 id="upstream"><a href="https://github.com/NixOS/nixpkgs/pull/442904"><picture><source media="(prefers-color-scheme: light)" srcset="assets/title-upstream-light.svg"><img src="assets/title-upstream-dark.svg" alt="Upstream"></picture></a></h2>

**Portmaster for NixOS.** Packaged the Portmaster application firewall and wrote its NixOS module. I maintain both in nixpkgs. On NixOS the path of a program changes with every update. The module matches the program anyway, so its rules stay.

<p>
<a href="https://witteshadovv.dev/notes/portmaster-on-nixos/">
  <picture>
    <source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/portmaster-phone-light.svg">
    <source media="(max-width: 900px)" srcset="assets/portmaster-phone-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/portmaster-light.svg">
    <img src="assets/portmaster-dark.svg" width="830" alt="Example: an update of firefox changes the hash and the version in its store path. One pattern matches the path before and after, so your rules stay.">
  </picture>
</a>
</p>

[NixOS/nixpkgs#442904](https://github.com/NixOS/nixpkgs/pull/442904) · [How to run it](https://witteshadovv.dev/notes/portmaster-on-nixos/)

<h2 id="research"><a href="https://urn.kb.se/resolve?urn=urn:nbn:se:su:diva-256198"><picture><source media="(prefers-color-scheme: light)" srcset="assets/title-research-light.svg"><img src="assets/title-research-dark.svg" alt="Research"></picture></a></h2>

**Toward Plausibly Deniable Dual-Environment Computing.** MSc thesis, Stockholm University, 2026. The academic groundwork behind NAILS, with a forensic evaluation of what traces remain.

<p>
<a href="https://witteshadovv.dev/notes/forensic-residue-hidden-nixos/">
  <picture>
    <source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/thesis-phone-light.svg">
    <source media="(max-width: 900px)" srcset="assets/thesis-phone-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/thesis-light.svg">
    <img src="assets/thesis-dark.svg" width="830" alt="Three layers. In a hidden session you see the files of the decoy disk and of the hidden volume together, and what you write lands on the hidden volume. After a reboot the volume is closed and you see only the decoy. In the thesis, the checks of the decoy disk did not recover what they looked for, but the user and group files had changed: 832 diff lines.">
  </picture>
</a>
</p>

[Record](https://urn.kb.se/resolve?urn=urn:nbn:se:su:diva-256198) · [PDF](https://www.diva-portal.org/smash/get/diva2:2065691/FULLTEXT01.pdf) · [What the forensic tools found](https://witteshadovv.dev/notes/forensic-residue-hidden-nixos/)

<h2 id="notes"><a href="https://witteshadovv.dev/notes/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/title-notes-light.svg"><img src="assets/title-notes-dark.svg" alt="Notes"></picture></a></h2>

<p>
<a href="https://witteshadovv.dev/notes/read-only-block-device-still-takes-writes/">
  <picture>
    <source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/read-only-phone-light.svg">
    <source media="(max-width: 900px)" srcset="assets/read-only-phone-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/read-only-light.svg">
    <img src="assets/read-only-dark.svg" width="830" alt="blockdev says the disk is read-only. dd to the device is refused, but ext4 that is already mounted, fstrim and SCSI WRITE(10) still reach the disk.">
  </picture>
</a>
</p>

- `2026-11-30` [A read-only block device on Linux still takes writes](https://witteshadovv.dev/notes/read-only-block-device-still-takes-writes/)
- `2026-10-14` [Brave's Tor window fetched sidebar favicons outside Tor](https://witteshadovv.dev/notes/brave-tor-sidebar-favicon-leak/)
- `2026-08-18` [Running forensic tools against my own hidden NixOS environment](https://witteshadovv.dev/notes/forensic-residue-hidden-nixos/)
- `2026-08-18` [Running Portmaster on NixOS](https://witteshadovv.dev/notes/portmaster-on-nixos/)

<h2 id="contact"><a href="https://witteshadovv.dev/#verify"><picture><source media="(prefers-color-scheme: light)" srcset="assets/title-contact-light.svg"><img src="assets/title-contact-dark.svg" alt="Contact"></picture></a></h2>

<pre>
general   <a href="mailto:contact@witteshadovv.dev">contact@witteshadovv.dev</a>
security  <a href="mailto:security@witteshadovv.dev">security@witteshadovv.dev</a>
policy    <a href="https://witteshadovv.dev/security/">disclosure policy</a>
hackerone <a href="https://hackerone.com/witteshadovv">witteshadovv</a>
signal    <a href="https://signal.me/#eu/-4fVVkAikVynNe0knOAb7JAU-EDKY2yAEMahwYYduwKHHjNfa9JGIoW9hq1ozEt6">contact link</a>
matrix    <a href="https://matrix.to/#/@whiteshadow332:matrix.org">@whiteshadow332:matrix.org</a>
keyoxide  <a href="https://keyoxide.org/aspe:keyoxide.org:6BBFZQKKZC4P4WXL7XOXIXWUOU">proof profile</a>
pgp       <a href="https://witteshadovv.dev/pgp-key.asc">FCEB 73CE 73A7 00A8 8548</a>
          <a href="https://witteshadovv.dev/pgp-key.asc">F25D CB4B BA75 1B7B 4D4D</a>
</pre>

To check that a message is from me, use the PGP key or the Keyoxide profile.

<p>
<a href="https://witteshadovv.dev/#verify">
  <picture>
    <source media="(max-width: 900px) and (prefers-color-scheme: light)" srcset="assets/key-phone-light.svg">
    <source media="(max-width: 900px)" srcset="assets/key-phone-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/key-light.svg">
    <img src="assets/key-dark.svg" width="830" alt="PGP fingerprint FCEB 73CE 73A7 00A8 8548 F25D CB4B BA75 1B7B 4D4D, and the picture ssh-keygen draws of it. GitHub, Codeberg, nails.run and witteshadovv.dev link back to the Keyoxide profile.">
  </picture>
</a>
</p>
