<div align="center">
  <img src="https://raw.githubusercontent.com/Osprey-OS/osprey-os/main/assets/osprey-logo.png" alt="Osprey OS Logo" width="140" />
  <h1>Osprey OS</h1>
  <p><strong>Offensive speed. Native host defense.</strong></p>
  <p>
    A lean <strong>Purple Team</strong> cybersecurity &amp; penetration-testing Linux distribution built on
    <strong>Athena OS</strong>, <strong>CachyOS (<code>x86-64-v3</code>)</strong>, and <strong>BlackArch</strong>.
  </p>
  <p>
    <a href="https://osprey-os.github.io/"><strong>Website &amp; Download</strong></a> ·
    <a href="https://discord.gg/sgz9fMapf"><strong>Discord</strong></a> ·
    <a href="https://github.com/Osprey-OS/osprey-os"><strong>Distro Profile</strong></a> ·
    <a href="https://github.com/Osprey-OS/linux-aegis"><strong>Kernel</strong></a> ·
    <a href="https://github.com/Osprey-OS/dory"><strong>Installer</strong></a>
  </p>
</div>

---

## What Is Osprey OS?

Most security distributions lean almost exclusively toward offense and ship heavy images filled with thousands of pre-installed tools. **Osprey OS** is designed to be lean, fast, and practical for both **offensive security** and **native host defense**—ideal for cybersecurity students, labs, researchers, and working professionals.

### Key Highlights

- **Latest CachyOS-Tuned Kernel (`linux-aegis`):** Built on the CachyOS BORE-scheduled patchset (`-O3`, `1000Hz`) with AppArmor, Kali WiFi injection patches rebased for the latest kernel, and preserved `fanotify`/`inotify`/eBPF support.
- **Purple Team by Design:** Engineered to pair with the C++/Qt6 **[Osprey](https://github.com/jacksonstewart/osprey)** threat-detection application—combining offensive speed with lightweight host monitoring.
- **Verified Boot Without `systemd-boot`:** Uses a hybrid **GRUB (UEFI) + Syslinux (BIOS)** Live ISO and **Limine** chainloading **signed Unified Kernel Images (UKIs)** with `shim`/MOK Secure Boot support and BLAKE2B config enrollment on installed systems.
- **Lean, Modular Tooling:** Keeps the base image fast and clean while pulling BlackArch, Arch, and CachyOS packages on demand via role-based meta-packages (`osprey-recon`, `osprey-web`, `osprey-reversing`, `osprey-defense`).
- **Choice of Workspace:** Installs via **`osprey-dory`**—our Limine-patched, accessible Rust TUI installer—with all **16 desktop environments and window managers** from Athena OS.
- **Lab & Isolation Ready:** Pre-wired with QEMU/KVM, `libvirt`, Podman, and Distrobox so risky targets, exploits, and conflicting toolchains stay isolated from your host.

---

## Repositories

| Repository | Description |
| :--- | :--- |
| **[Osprey-OS/osprey-os](https://github.com/Osprey-OS/osprey-os)** | `archiso` Live ISO profile, GRUB/Syslinux/Limine configs, meta-packages, branding, and ISO build CI |
| **[Osprey-OS/linux-aegis](https://github.com/Osprey-OS/linux-aegis)** | Custom `linux-aegis` kernel PKGBUILDs, WiFi injection patches, and automated build workflows |
| **[Osprey-OS/dory](https://github.com/Osprey-OS/dory)** | Limine-patched, rebranded Rust TUI installer (`osprey-dory`) supporting 16 desktop environments |
| **[Osprey-OS/osprey-os.github.io](https://github.com/Osprey-OS/osprey-os.github.io)** | Official website, documentation entry point, and ISO download portal |
| **[jacksonstewart/osprey](https://github.com/jacksonstewart/osprey)** | Companion C++/Qt6 threat-detection application |

---

## How to Contribute

Contributions of all sizes are welcome—whether you're testing an ISO in a VM, fixing a bug, improving documentation, or proposing a new feature!

### 1. Ways to Help
- **Test & Report Bugs:** Download the latest ISO from [osprey-os.github.io](https://osprey-os.github.io/), boot it in a VM or on bare metal (UEFI or BIOS), run through `sudo dory`, and open an issue in the relevant repository with logs, hardware/hypervisor details, and reproduction steps.
- **Improve Meta-Packages & Tooling:** Suggest additions or cleanups for `osprey-recon`, `osprey-web`, `osprey-reversing`, and `osprey-defense` in [Osprey-OS/osprey-os](https://github.com/Osprey-OS/osprey-os).
- **Kernel & Hardware Support:** Help test wireless injection adapters, driver compatibility, and kernel rebases in [Osprey-OS/linux-aegis](https://github.com/Osprey-OS/linux-aegis).
- **Installer & UX:** Improve `osprey-dory` prompts, accessibility, partitioning flows, and desktop setup in [Osprey-OS/dory](https://github.com/Osprey-OS/dory).
- **Docs & Website:** Submit clarity improvements, install guides, and UI tweaks to [Osprey-OS/osprey-os.github.io](https://github.com/Osprey-OS/osprey-os.github.io).

### 2. Pull Request Workflow
1. **Fork** the target repository under `Osprey-OS`.
2. **Create a feature branch** from `main` (e.g., `git checkout -b fix/short-description`).
3. **Make focused, well-tested changes** and verify builds or configs locally where applicable.
4. **Open a Pull Request** explaining what changed, why, and how you tested it (include screenshots or logs for installer/UI/boot fixes).

### 3. Project Conventions to Keep in Mind
- **No `systemd-boot`:** Keep GRUB/Syslinux for the hybrid Live ISO and **Limine + signed UKIs** for installed systems.
- **Stay Lean:** Prefer modular meta-packages over adding large tool dumps directly to `packages.x86_64`.
- **Respect Upstream Licenses:** Preserve all original `LICENSE`, copyright headers, and attribution notices (Athena OS, CachyOS, Arch Linux, BlackArch, Limine, and `dory`).
- **No Secrets in PRs:** Never commit signing keys, credentials, or environment tokens.

---

## Community

- **Download & Overview:** [osprey-os.github.io](https://osprey-os.github.io/)
- **Chat & Support:** [Join our Discord server](https://discord.gg/sgz9fMapf)
- **Issues & Discussions:** Open an issue in the matching repository above

---

*Built with respect to upstream open-source projects including Athena OS, CachyOS, Arch Linux, BlackArch, and Limine.*

*© 2026 Jack Stevens (Osprey OS)*
