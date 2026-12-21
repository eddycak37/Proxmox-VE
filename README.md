# Proxmox VE on a Lenovo ThinkPad T480

This repository documents how I installed Proxmox VE on a repurposed ThinkPad T480, what I learned along the way, and how the host supports my current homelab. It is both a record of my experience and a practical starting point for anyone exploring virtualization on existing hardware.

## Table of contents

- [Why Proxmox VE?](#why-proxmox-ve)
- [What is Proxmox VE?](#what-is-proxmox-ve)
- [Current host hardware](#current-host-hardware)
- [Prepare for installation](#prepare-for-installation)
  - [Create the bootable USB](#create-the-bootable-usb)
  - [Check BIOS/UEFI settings](#check-biosuefi-settings)
- [Installation: my experience](#installation-my-experience)
  - [Wi-Fi versus Ethernet](#wi-fi-versus-ethernet)
  - [Choose an installation interface](#choose-an-installation-interface)
  - [Filesystem selection](#filesystem-selection)
- [First access to the web interface](#first-access-to-the-web-interface)
- [Proxmox web interface overview](#proxmox-web-interface-overview)
- [My current Proxmox environment](#my-current-proxmox-environment)
- [Current homelab architecture](#current-homelab-architecture)
- [Networking and remote access](#networking-and-remote-access)
- [Community helper scripts](#community-helper-scripts)
- [Storage planning](#storage-planning)
- [Maintenance, updates, and backups](#maintenance-updates-and-backups)
- [Lessons learned](#lessons-learned)
- [Related homelab repositories](#related-homelab-repositories)
- [Official resources](#official-resources)
- [Conclusion](#conclusion)

## Why Proxmox VE?

When I started planning a homelab, I researched different platforms and asked ChatGPT about possible setups. Proxmox VE stood out to me for its virtualization capabilities, popularity in the homelab community, documentation, and community support. There are many tutorials, scripts, and learning resources available, which made it easier to find answers as I learned.

I am not suggesting that Proxmox is universally better than other open-source platforms. They are valid choices too. Proxmox was a good fit for the hardware I had, the virtualization concepts I wanted to learn, and the services I hoped to run. I had already experimented with Proxmox in July 2025, so a later installation felt more familiar.

## What is Proxmox VE?

Proxmox Virtual Environment (Proxmox VE or PVE) is an open-source virtualization platform based on Debian Linux. Its web interface provides centralized management for virtual machines, containers, storage, networking, backups, and host resources. It uses KVM/QEMU for virtual machines and LXC for system containers, allowing multiple isolated workloads to run on one physical computer.

The terms *host*, *virtual machine*, *LXC container*, and *Docker container* describe different layers:

| Term | What it means |
|---|---|
| Physical host | The actual computer and hardware. Here, that is my ThinkPad T480. |
| Proxmox VE | The virtualization platform installed on the physical host. It manages host resources and guests. |
| Virtual machine (VM) | A software-defined computer with virtual hardware and its own guest operating system. PVE runs VMs using KVM/QEMU. |
| LXC container | An isolated Linux system environment managed by PVE. It shares the host's Linux kernel rather than booting a separate kernel. |
| Docker container | An application container created and managed by Docker Engine. In my setup, Docker Engine and Compose run inside a Debian LXC guest. Docker containers are not Proxmox LXC guests. |

Docker and LXC both use operating-system-level isolation, but they are different technologies with different tools and purposes. A Docker container runs an application; an LXC guest can provide a fuller Linux system environment for applications and services.

In my setup, Proxmox manages separate guests: Debian LXC CT 101 runs Docker Engine and Compose, which in turn manage application containers. LinkStack runs in a separate Proxmox guest, CT 102. So a Docker application container is one layer inside CT 101; it is not itself a Proxmox guest. This is one way to arrange services, not a requirement for using Proxmox.

```mermaid
flowchart TB
    H["Physical Hardware"]
    P["Proxmox VE"]
    VM["Virtual Machines"]
    LXC["LXC Containers"]
    S["Self-hosted Services"]
    D["Docker Engine and Compose"]

    H --> P
    P --> VM
    P --> LXC
    VM --> S
    LXC --> D
    D --> S
```

This is a conceptual view of possible layers, not a claim that every service runs in the same guest.

## Current host hardware

My current Proxmox host is a Lenovo ThinkPad T480. I reused it instead of buying a larger dedicated server: it is compact, manageable, and lower-power than a typical desktop server, while providing enough resources for the services I wanted to host. Reusing the laptop also gave me an opportunity to learn virtualization with equipment I already had. It is a homelab machine, not enterprise-grade server hardware.

| Component | Current specification |
|---|---|
| Computer | Lenovo ThinkPad T480 |
| Processor | Intel Core i5-8350U |
| Graphics | Intel UHD Graphics 620 |
| Memory | 16 GB DDR4-2400 |
| Storage | One physical 2 TB NVMe SSD |

The original README listed a 256 GB SSD; that is outdated. The physical disk has since been upgraded to a single 2 TB NVMe SSD. A filesystem or partition figure, such as approximately 95.94 GB, describes an allocation or volume, not the physical disk's total capacity.

## Prepare for installation

> [!WARNING]
> Installing Proxmox VE on a selected system disk erases data on that disk. Back up anything important and verify the target disk carefully before you start.

Before installing:

1. Back up important files to another device or location.
2. Confirm which physical disk you intend to use. Check the model and capacity; do not rely only on a partition or filesystem size.
3. Download the Proxmox VE ISO from the [official downloads page](https://www.proxmox.com/en/downloads).
4. Where practical, verify the downloaded ISO's checksum against the value published by Proxmox for that download.
5. Write the ISO to a USB drive to create bootable installation media.
6. Review the computer's BIOS/UEFI boot order and relevant firmware options.
7. Connect wired Ethernet if available.
8. Boot the computer from the installation USB.

### Create the bootable USB

I used [Rufus](https://rufus.ie/) to write the Proxmox VE ISO to a USB drive. Other bootable USB creation tools are available too.

> [!WARNING]
> Creating installation media erases the selected USB drive. Double-check that you selected the USB drive, not a disk containing files you want to keep.

### Check BIOS/UEFI settings

Check that the machine can boot from the USB and that its boot mode and boot priority suit the installation media. Also check that hardware virtualization is available and enabled if needed: Intel VT-x on Intel hardware or AMD-V on AMD hardware. Firmware menu names and available options vary by computer, so consult the system manufacturer's documentation rather than assuming a particular menu layout.

## Installation: my experience

I had installed Proxmox before, but I still learned from getting the network and disk choices right. The installer and exact labels can change between Proxmox releases; use the current on-screen instructions and official documentation for your release.

### Wi-Fi versus Ethernet

One of my early mistakes was trying to install and use Proxmox over Wi-Fi. Proxmox can use wireless networking, but it can take additional configuration and may be less reliable or performant than wired Ethernet. Proxmox's [WLAN documentation](https://pve.proxmox.com/wiki/WLAN) describes limitations that can affect guest networking as well.

For my intended setup, Ethernet was simpler. I eventually reinstalled Proxmox with a wired connection because I wanted a straightforward, reliable network path. Wi-Fi is not impossible; it simply was not the easiest choice for me as a beginner.

### Choose an installation interface

The installer offers a graphical interface and a terminal-based interface. I used Graphical Installation. The general process is:

1. Boot from the installation USB and select the graphical installation option.
2. Review and accept the installation agreement.
3. Select the intended installation disk and verify it once more.
4. Choose the available filesystem and storage layout options that suit your design.
5. Select the country, time zone, and keyboard layout.
6. Set the administrator password and email address.
7. Configure the management network using the details appropriate for your network.
8. Review the installation summary, paying particular attention to the target disk and network settings.
9. Start the installation and wait for it to finish.
10. Reboot into the newly installed Proxmox environment, removing the USB if prompted.

The installer may present additional storage or network choices, and wording can differ by release. Read the summary before committing changes.

### Filesystem selection

During one of my initial attempts, the installer failed while initializing the disk and creating the required partition when I selected EXT4. I eventually completed my installation using XFS.

That was an issue I encountered in that particular attempt, not evidence that EXT4 is generally incompatible with Proxmox VE. EXT4 and XFS are both Linux filesystems, and the options available depend on the chosen storage layout. Choose based on your intended design and hardware. If the installer reports an error, investigate it and re-check the selected disk rather than treating one filesystem as a universal fix.

## First access to the web interface

After installation, the local console displays connection information for the Proxmox web interface. Record your own management address and keep the administrator password secure; do not post either publicly.

Open the address shown on your console in a browser. PVE's web interface uses HTTPS. For example, `https://192.0.2.10:8006` is a documentation-only example address; replace it with the address shown on your own system. Sign in with the administrator account and authentication realm configured during installation.

On a new installation, the browser may warn that the TLS certificate is self-signed and not yet trusted by your browser. This can be expected for an initial local setup. Confirm that you are connecting to your own host over a network you trust; do not treat an unexpected certificate warning on an unfamiliar address as safe.

## Proxmox web interface overview

In a small, single-host setup, the **datacenter** is the top-level management view and the **node** is the physical Proxmox host beneath it. A datacenter can contain one node or multiple clustered nodes; seeing both labels does not mean you have multiple physical servers.

| Interface area | Purpose |
|---|---|
| Datacenter | Settings and views that apply across the managed environment, including cluster-wide views where applicable. |
| Node | The physical Proxmox host and its host-specific resources and settings. |
| Summary | A dashboard for host or guest status and resource usage. Displayed filesystem use is not the same as physical disk capacity. |
| Shell | A terminal on the selected node. Use administrative commands carefully and understand them before running them. |
| Storage | Proxmox-managed storage locations and their available content types and usage. |
| Network | Host network interfaces, bridges, and related configuration. Incorrect changes can make the management interface unreachable. |
| Virtual Machines | KVM/QEMU virtual machines, their virtual hardware, consoles, and lifecycle controls. |
| Containers | PVE-managed LXC system containers, distinct from Docker application containers. |
| Backup | Backup storage, scheduled jobs, task status, and restore workflows. |
| Updates | Available package updates and repository status for the selected node. |

![Redacted view of the Proxmox VE web interface from an earlier installation](proxmoxserver.png)

*Historical interface screenshot. Account, host, guest, and browser details have been redacted. This is an example of the interface, not a current guest inventory or storage-capacity report.*

## My current Proxmox environment

These are the guest details I currently have confirmed. LinkStack's resource allocation has not been confirmed.

| Guest | ID | Type | Purpose | Configuration |
|---|---:|---|---|---|
| AdGuard Home | 100 | LXC | Network-wide DNS filtering for devices configured to use it | 2 CPUs, 1.75 GB RAM, 512 MB swap, 5.82 GB boot disk |
| Docker | 101 | LXC | Debian 13 guest for Docker Engine, Docker Compose, and Tailscale Funnel | 6 CPUs, 8 GB RAM, 512 MB swap, 50 GB root disk |
| LinkStack | 102 | Guest | Personal landing page for organizing useful links | Internal HTTP service on port 80; resource allocation not confirmed |

**AdGuard Home** provides DNS filtering to devices that are configured to use it. See my [AdGuard Home repository](https://github.com/eddycak37/Adguard-Home) for its installation and configuration notes.

**Docker** runs in a separate Debian 13 LXC guest (CT 101). Docker Engine and Compose manage my self-hosted media, photo, music, and file-sharing applications. Tailscale Funnel is also configured inside this guest to forward HTTPS requests to LinkStack. See [Docker Media Server](https://github.com/eddycak37/Docker-Media-Server) for those application details.

**LinkStack** runs in a separate Proxmox guest (CT 102) and provides a personal landing page. Its internal service uses HTTP on port 80; its resource allocation is not confirmed here.

## Current homelab architecture

The diagram shows the current separation between the Proxmox host, its guests, and Docker's application containers. It also shows Tailscale Funnel running in the Docker LXC guest and forwarding public HTTPS requests to LinkStack.

```mermaid
flowchart TB
    HW["Lenovo ThinkPad T480<br/>Physical host"]
    PVE["Proxmox VE<br/>Hypervisor"]
    subgraph Guests["Separate Proxmox guests"]
        AG["AdGuard Home<br/>LXC guest (ID 100)"]
        DOCKER["Docker guest<br/>Debian 13 LXC (CT 101)"]
        LINK["LinkStack<br/>Guest (CT 102)<br/>Internal HTTP :80"]
        FUNNEL["Tailscale Funnel<br/>configured in CT 101"]
    end
    ENGINE["Docker Engine and Compose"]
    APPS["Self-hosted media, photo,<br/>music, and file-sharing apps"]
    TAILSCALE["Tailscale<br/>Private remote-access layer"]
    REMOTE["Authorized devices and services"]
    VISITORS["Public visitors<br/>docker.tailecf1e4.ts.net<br/>HTTPS :443"]

    HW --> PVE
    PVE --> AG
    PVE --> DOCKER
    PVE --> LINK
    DOCKER --> ENGINE
    DOCKER --> FUNNEL
    ENGINE --> APPS
    TAILSCALE -. "secure private access" .-> REMOTE
    REMOTE -. "authorized access" .-> AG
    REMOTE -. "authorized access" .-> APPS
    REMOTE -. "authorized access" .-> LINK
    VISITORS -->|"HTTPS :443"| FUNNEL
    FUNNEL -->|"forwards to internal HTTP :80"| LINK
```

The Docker application containers are managed inside the Docker LXC guest. They are not separate Proxmox guests, and the services are not all installed directly on the Proxmox host.

## Networking and remote access

The host's physical network interface connects Proxmox to the local network. A Linux bridge (often named `vmbr0` by convention) acts like a virtual switch: virtual machines and LXC guests can connect through it to the host's networking infrastructure. The actual interface names and configuration depend on the machine and network; no private addresses or hostnames are published here.

Guests can use DHCP or a manually assigned static address. Either way, plan addresses to avoid conflicts, make sure DNS settings match the intended network, and record the management address privately. A bridge does not by itself determine whether a guest uses DHCP or a static address.

Tailscale Funnel is configured inside the Docker LXC guest (CT 101). The configured public endpoint is [https://docker.tailecf1e4.ts.net/](https://docker.tailecf1e4.ts.net/) on HTTPS port 443; Funnel forwards incoming requests to LinkStack's internal HTTP service on port 80 in guest CT 102. The endpoint has been tested and is working. Funnel is a Tailscale capability running on a node, not a Proxmox feature, subnet router, or exit node. Other private network details are intentionally omitted. See my [Tailscale repository](https://github.com/eddycak37/Tailscale) for related notes.

For the network model and configuration options, see the official [Proxmox VE Network Configuration guide](https://pve.proxmox.com/wiki/Network_Configuration). Take care when changing a host's network configuration: a mistake can interrupt guest connectivity or lock you out of the web interface.

## Community helper scripts

[Proxmox VE Community Scripts](https://community-scripts.github.io/ProxmoxVE/) is a community-maintained project, not an official Proxmox product. Its scripts can simplify application setup and management and can create LXC containers or virtual machines.

> [!CAUTION]
> Do not blindly copy and paste commands into the Proxmox shell. Review the current project documentation, understand what a script will change, and make sure it suits your system before running it. Scripts and installation procedures change over time, so do not rely on unverified commands from old tutorials.

## Storage planning

My host has one physical 2 TB NVMe SSD. Proxmox can organize physical storage into storage locations and allocate virtual disks or container root filesystems from them. A guest disk size is a virtual or allocated capacity; it does not mean the same amount of physical space is immediately consumed in every storage layout. Actual usage depends on storage type, allocation, and guest data.

Keep these distinctions in mind:

- **Physical capacity** is the size of the installed drive.
- **Storage and filesystem capacity** is what a particular Proxmox storage location or filesystem can use. It may be smaller than the raw disk because of layout and system allocations.
- **Guest disk capacity** is the disk size assigned to a VM or the root filesystem size assigned to a container.
- **Used space** is the data currently occupying the relevant storage.

The approximate 95.94 GB figure mentioned in an earlier view was a filesystem or partition allocation, not the capacity of my physical SSD. The current physical drive is 2 TB. The dashboard screenshot above is historical and its displayed usage is not a statement of current capacity.

Plan space for the host, guest disks, application data, updates, and backup retention, and leave room for growth. Check actual free and used space in the Proxmox interface and, when needed, with the appropriate command-line tools. A snapshot is useful for short-term state capture or rollback, but it normally remains dependent on its underlying storage. It is not a substitute for an independent backup stored separately.

The official [Proxmox storage manager reference](https://pve.proxmox.com/pve-docs/pvesm.1.html) describes PVE storage concepts and management.

## Maintenance, updates, and backups

Routine administration helps keep a small host understandable and recoverable:

- Check the node's update status and review the package changes before installing them.
- Review the configured repositories and make sure they match the installed Proxmox VE and Debian release.
- Monitor CPU, memory, and disk usage, and check that expected guests are running.
- Review task history and system logs when an update, backup, or guest operation reports an error.
- Set a backup schedule that covers important guests and data, then test restoring a backup.

Proxmox offers an **enterprise repository** for users with a subscription and a **no-subscription repository** intended for users without one; package availability and support expectations differ. Repository choices should match the installed PVE release. Do not blindly disable or replace repositories by copying commands from another release or an old tutorial. Consult the current [official package repository documentation](https://pve.proxmox.com/wiki/Package_Repositories) before making changes.

Backups should be stored somewhere that is meaningfully independent of the source disk when possible. A scheduled job is only useful if its results are checked and a restore has been tested. See the official [Proxmox backup utility reference](https://pve.proxmox.com/pve-docs/vzdump.1.html) for backup and restore details.

These are general maintenance practices, not a claim that a particular repository, backup destination, or schedule is configured on my host.

## Lessons learned

1. Wired Ethernet made my installation simpler than relying on Wi-Fi.
2. Disk selection and filesystem choices deserve attention before installation.
3. Hardware capacity and storage planning should happen before deploying services.
4. Proxmox makes it easier to separate services into independent environments.
5. Community scripts can save time, but I should understand their commands before running them.
6. Virtualization involves more than creating guests: networking, storage, permissions, and resource allocation matter too.
7. Clear documentation makes future troubleshooting and rebuilding easier.

Proxmox became the foundation of my current homelab. It lets me consolidate services while keeping them in separate guests, experiment with virtualization, and build my Linux and server-administration skills.

## Related homelab repositories

- [Homelab Journey](https://github.com/eddycak37/Homelab-Journey) - The main overview of my homelab and how it has evolved.
- [AdGuard Home](https://github.com/eddycak37/Adguard-Home) - DNS filtering installation and configuration.
- [Docker Media Server](https://github.com/eddycak37/Docker-Media-Server) - Docker applications, media services, file sharing, and maintenance.
- [Tailscale](https://github.com/eddycak37/Tailscale) - Remote-access documentation.
- [Nextcloud](https://github.com/eddycak37/Nextcloud) - A historical self-hosted cloud installation.

## Official resources

- [Proxmox VE official website](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview)
- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/)
- [Proxmox VE downloads](https://www.proxmox.com/en/downloads)
- [Proxmox VE network configuration](https://pve.proxmox.com/wiki/Network_Configuration)
- [Proxmox VE package repositories](https://pve.proxmox.com/wiki/Package_Repositories)
- [Proxmox VE backup utility reference](https://pve.proxmox.com/pve-docs/vzdump.1.html)
- [Proxmox VE Community Scripts](https://community-scripts.github.io/ProxmoxVE/) (community maintained)
- [Rufus](https://rufus.ie/) (bootable USB creation)
- [Intel Core i5-8350U specifications](https://www.intel.com/content/www/us/en/products/sku/124969/intel-core-i58350u-processor-6m-cache-up-to-3-60-ghz/specifications.html)

Official Proxmox documentation is the authority for installation and configuration details. Installer screens and repository guidance can change between releases.

## Conclusion

Installing Proxmox VE was an important step in building my homelab. It became the foundation for my current infrastructure and gave me a way to run separate services, experiment with virtualization, and develop my Linux and server-administration skills. Explore the linked repositories to see how the rest of the setup evolved.
