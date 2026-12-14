
# Linux Workstation Deployment

**Author:** Gerald Matta  
**Project:** 001 - Cybersecurity Home Lab  
**Started:** December 13, 2026  
**Status:** In Progress

## Project Overview

This project documents the preparation and deployment of an Ubuntu Linux workstation on a dedicated physical computer as part of my cybersecurity home lab.

The objective is to develop practical experience in operating system deployment, software integrity verification, firmware configuration, and Linux administration.

## Hardware

| Component | Specification |
|---|---|
| Computer | HP EliteDesk 805 G6 Desktop Mini |
| Processor | AMD Ryzen 3 PRO 4350G |
| RAM | 8 GB |
| Storage | 256 GB |
| Installation Media | Lexar 128 GB USB |
| Operating System | Ubuntu Desktop 26.04.1 LTS |

Hardware specifications are based on the original manufacturer's label and are pending confirmation.

## Tools and Technologies

- Ubuntu Linux
- Rufus 4.16
- SHA-256 hashing
- GPT partitioning
- UEFI firmware
- Windows 11
- GitHub

## Phase 1 - Installation Preparation

### ISO Download and Integrity Verification

1. Downloaded the Ubuntu ISO from the official Ubuntu website.
2. Calculated the SHA-256 checksum using Rufus.
3. Independently located the official checksum through Ubuntu's website.
4. Compared the calculated checksum with the published checksum.

The purpose of this process is to verify file integrity before installing the operating system.

### Bootable USB Creation

Configured Rufus with the following settings:

| Setting | Configuration |
|---|---|
| Partition Scheme | GPT |
| Target System | UEFI (non-CSM) |
| File System | Large FAT32 |
| Persistence | Disabled |
| Cluster Size | 32 KB |

Successfully created the Ubuntu installation media.

Boot functionality will be tested on the target computer.

![Ubuntu Download](screenshots/01-Ubuntu-Download.png)

![SHA-256 Verification](screenshots/02-SHA256-Verification.png)

![Rufus Configuration](screenshots/03-Rufus-Configuration.png)

![Bootable USB Created](screenshots/04-Bootable-USB-Created.png)

## Skills Demonstrated

- Hardware identification
- Operating system compatibility assessment
- Software integrity verification
- Trusted software source identification
- Bootable installation media creation
- GPT and UEFI configuration
- Technical documentation

## Lessons Learned

- An ISO file is a disk image used to distribute software and operating systems.
- SHA-256 hashing helps detect file modification and corruption.
- A checksum mismatch requires investigation before installation.
- GPT and UEFI are modern standards used in computer deployment.

## Project Progress

- [x] Identify target hardware
- [x] Select operating system
- [x] Download installation files
- [x] Perform checksum verification
- [x] Create bootable USB
- [ ] Verify target hardware specifications
- [ ] Test Ubuntu boot media
- [ ] Install Ubuntu
- [ ] Configure and update the operating system
- [ ] Validate successful deployment

## References

- [Ubuntu Official Website](https://ubuntu.com/)
- [Ubuntu Release Files](https://releases.ubuntu.com/)
- [Rufus Official Website](https://rufus.ie/)
