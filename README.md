# i2i Academy - Connecting a Cloud Service

## Project Overview

This repository documents the process of provisioning a Virtual Machine (VM) on Google Cloud Platform (GCP) and verifying network connectivity and basic Linux usage through SSH access.

The goal of this exercise was to gain hands-on understanding of core cloud computing concepts: virtual machine provisioning, network-layer connectivity testing, and secure remote access protocols.

## What Was Done

1. **VM Provisioning**: Created a Compute Engine VM instance (`e2-micro`, Debian GNU/Linux) within GCP's Always Free Tier, selecting a `standard persistent disk` to remain within the free-tier limits.

2. **Network Connectivity Test (Ping)**: Performed an ICMP-based ping test from a local terminal to the VM's public IP address to verify network-layer reachability before establishing any higher-level connection.

3. **Secure Shell Access (SSH)**: Connected to the VM using GCP's browser-based SSH client, which relies on public/private key cryptography for authentication and encrypts all traffic between the client and the VM.

4. **Linux File Operations**: Inside the VM, created a text file (`hello.txt`) containing the string `"Hello i2i Academy!"`, then verified its contents using basic Linux commands (`echo`, `ls`, `cat`).

## Key Concepts Covered

- **Cloud Computing & Virtualization**: Understanding how a hypervisor abstracts physical hardware into isolated virtual machines, and why on-demand cloud resources reduce the need for upfront infrastructure investment.
- **Internal vs. External IP Addressing**: Distinguishing between private addresses used within a cloud provider's internal network and public addresses required for external connectivity.
- **ICMP Echo Request/Reply**: How the `ping` utility verifies reachability at the network layer using ICMP packets, independent of any application-level service.
- **SSH Authentication**: How public/private key pairs enable secure, encrypted remote access without transmitting credentials in plaintext over the network — the same underlying mechanism used for services like GitHub.

## Tools & Platform

- **Cloud Provider**: Google Cloud Platform (Compute Engine)
- **Operating System**: Debian GNU/Linux 13
- **Access Method**: Browser-based SSH (Google Cloud Console)

## Concept Reference
 
A more detailed breakdown of the core concepts behind this exercise, for anyone reading this as a learning reference.
 
### Virtualization & Hypervisors
 
A **hypervisor** is a software layer that runs on top of physical server hardware and partitions its resources (CPU cores, RAM, disk) into multiple isolated slices, each capable of running its own independent operating system. A **virtual machine (VM)** is exactly one of these slices — a fully functional computer that exists only in software, with no dedicated physical hardware of its own.
 
This is the same underlying technology used by tools like VirtualBox or VMware on a personal computer; the only difference in a cloud context is that the hypervisor runs on the cloud provider's hardware rather than the user's own machine. Because a single physical server can host dozens or hundreds of VMs, cloud providers can rent out compute capacity in small, flexible increments — which is what makes on-demand provisioning and pay-as-you-go billing possible.
 
### Internal IP vs. External IP
 
Every VM is assigned two types of addresses:
 
- An **internal (private) IP**, valid only within the cloud provider's internal network. This address is unreachable from the public internet — global internet routers do not forward traffic to private address ranges (e.g. `10.x.x.x`).
- An **external (public) IP**, which is globally unique and reachable from anywhere on the internet.
Any connection initiated from outside the cloud provider's network — such as a `ping` or `ssh` command from a local machine — must target the external IP. The internal IP exists purely for fast, isolated communication between VMs within the same provider's network and is never used for inbound traffic from external machines.
 
### Ping & ICMP
 
The `ping` command tests basic network-layer reachability using the **ICMP (Internet Control Message Protocol)**, independent of any application running on the target machine.
 
The mechanism:
1. The local machine sends an **ICMP Echo Request** packet (ICMP type 8) to the target's IP address.
2. If the target machine is reachable and not blocking ICMP traffic, its operating system automatically responds with an **ICMP Echo Reply** (ICMP type 0) — this happens at the OS network stack level, with no application or service required.
3. The time between sending the request and receiving the reply is the **RTT (Round Trip Time)**, reported in milliseconds.
4. Each packet also carries a **TTL (Time To Live)** value, decremented by one at every router it passes through; this prevents a packet from looping indefinitely across the network and gives a rough indication of how many network hops were traversed.
Basic usage:
```bash
ping <target-ip-or-hostname>
```
 
A successful ping confirms only that the target is reachable at the network layer — it says nothing about whether higher-level services like SSH or HTTP are actually available, since those depend on separate firewall rules and running services.
 
### SSH (Secure Shell) & Encryption
 
**SSH** provides encrypted, authenticated remote access to a machine's command line. Before SSH, protocols like Telnet transmitted credentials and data in plaintext, meaning anyone monitoring the network traffic could read them directly. SSH solves this with a combination of asymmetric and symmetric cryptography:
 
1. **Key exchange**: When a connection is established, the client and server use an asymmetric algorithm (commonly **Diffie-Hellman key exchange**, often combined with elliptic-curve variants such as **ECDH**) to securely agree on a shared secret, without ever transmitting that secret directly over the network.
2. **Symmetric session encryption**: Once the shared secret is established, all subsequent traffic in the session is encrypted using a fast symmetric cipher — typically **AES (Advanced Encryption Standard)** — since symmetric encryption is far more efficient for bulk data than asymmetric encryption.
3. **Authentication via public/private key pairs**: Separately, user identity is verified using asymmetric key pairs (commonly **RSA** or **Ed25519**). A public key is registered on the server (or in this case, automatically managed by GCP's browser-based SSH), while the corresponding private key remains only on the client. During authentication, the server issues a cryptographic challenge that can only be answered correctly by someone holding the matching private key — the private key itself is never transmitted.
This is the same authentication model used by services like GitHub: a public key is registered with the service, and every subsequent connection (e.g. `git push`) is authenticated using the private key without requiring a password to be typed or transmitted.
 
In this project, GCP's browser-based SSH client was used, which manages key generation and exchange automatically on the user's behalf.
