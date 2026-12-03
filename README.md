# Project 4: Virtual Machine Setup & Configuration

A beginner-friendly, interactive guide to setting up a virtual machine, installing Ubuntu 24.04.5 LTS, configuring networking and shared folders, and troubleshooting common issues.

**[Open the Live Interactive Guide](https://darealdeve.github.io/vm-setup-configuration-guide/)** · **[View or download the 16-slide PDF](docs/Project4_VM_Setup_Configuration_Group14.pdf)**

## What’s inside

- Hypervisor basics and a comparison of VirtualBox, VMware Workstation/Fusion, and UTM.
- Safe host-to-guest CPU, RAM, and dynamic-disk planning for student laptops.
- Ubuntu ISO selection by architecture, SHA-256 verification, and installation steps.
- NAT, Bridged, and Host-Only networking, plus VirtualBox and UTM shared-folder setup.
- Snapshot and backup guidance, six verification commands, and a six-issue troubleshooting matrix.
- A six-question self-check quiz, glossary, and an interactive resource planner.

The guide distinguishes UTM’s QEMU/VirtFS (9p) path from its Apple Virtualization/VirtioFS path. On macOS 26, the recommended UTM QEMU path supports snapshots; Apple-backend snapshots require macOS 27 or later.

## Interactive features

- Resource planner with host architecture, RAM, CPU, and free-storage controls.
- NAT / Bridged / Host-Only networking picker.
- Troubleshooting finder for six common VM issues.
- Instant-feedback quiz with a Retake button and virtualization glossary.
- Keyboard-accessible controls and live status announcements.

## Project credits

**Group 14** — Abhinav Pal, Samriddhi Srivastava, Tarun Verma, and Sachin Kumar  
Galgotias University · L&T EduTech · IT World Essentials · Set 5

## References

- [Oracle VirtualBox User Manual](https://www.virtualbox.org/manual/)
- [Ubuntu 24.04.5 release downloads](https://ubuntu.com/download/alternative-downloads)
- [Ubuntu Server system requirements](https://ubuntu.com/server/docs/reference/installation/system-requirements/)
- [UTM Documentation](https://docs.getutm.app/)
- [Broadcom VMware Fusion licensing and downloads](https://knowledge.broadcom.com/external/article/315638/download-and-install-fusion.html)

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
