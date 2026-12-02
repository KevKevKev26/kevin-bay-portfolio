# Proxmox Home Lab & Virtualization Environment

A hands-on infrastructure lab built around Proxmox VE, GPU workloads, segmented networking, and structured cabling. The environment provides a platform for virtualization, remote access, application hosting, and security testing.

## Bare-Metal Compute & Virtualization

- Run Proxmox VE as the bare-metal hypervisor, with 200 GB of RAM allocated to the environment.
- Configure an NVIDIA Tesla P4 GPU for PCIe passthrough to virtualized workloads.
- Manage virtual machines and isolated LXC containers to separate services and workloads.

## Workloads & Containers

- Low-latency remote game streaming pipelines and local LLM inference.
- Automated game and application servers.
- An isolated Kali Linux environment for security testing.

## Physical Layer & Networking

- Planned and deployed multi-room Cat6 structured copper runs, with verified patch panel terminations.
- Use firewall segmentation to separate network environments and workloads.
- Use encrypted Tailscale/WireGuard tunnels for zero-trust remote administration.

## Network & Virtualization Topology

```mermaid
flowchart TD
    ISP["Fort Collins Connexion Fiber\n(Nokia ONT)"] -->|2.5G WAN| GW["Calix GigaSpire GS4229E\n(Primary Router / DHCP / Firewall)"]

    GW -->|Wi-Fi 6| UP["Upstairs Clients & IoT\n(House-5G / CF2.4)"]
    GW -->|Wireless Backhaul| MESH["TP-Link Deco M5 Mesh\n(Access Point Mode - Basement)"]
    GW -->|Cat6 Patch Panel| PVE["Proxmox VE Bare-Metal Host\n(200 GB RAM | NVIDIA Tesla P4)"]

    MESH -->|Gigabit Ethernet| PC["Linux Gaming Desktop\n(CachyOS / Windows)"]
    MESH -->|Gigabit Ethernet| LAB["Workbench / Test Hardware"]

    subgraph Proxmox["Proxmox VE Virtualization Environment"]
        direction TB
        TS["LXC: Tailscale / WireGuard\n(Zero-Trust Subnet Router)"]
        STREAM["VM / LXC: GPU Streaming\n(Tesla P4 PCIe Passthrough)"]
        LLM["VM: Local LLM Inference\n(Tesla P4 Compute)"]
        APPS["LXCs: Game Servers, Obico & Services"]
        KALI["VM: Kali Linux\n(Isolated Security Testing)"]
    end

    PVE --- Proxmox
    REMOTE["Remote Devices\n(Surface Laptop 7 / Steam Deck)"] -.->|Encrypted Tunnel| TS
```

## Hardware & Rack Cabling Photos

*Placeholder: Add photos of the host hardware, rack or equipment layout, patch panel, and Cat6 cabling and terminations.*
