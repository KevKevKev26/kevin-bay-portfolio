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

## Network Topology Diagram

*Placeholder: Add a network topology diagram showing the internet connection, firewall, network segments, Proxmox host, and remote access paths.*

## Hardware & Rack Cabling Photos

*Placeholder: Add photos of the host hardware, rack or equipment layout, patch panel, and Cat6 cabling and terminations.*
