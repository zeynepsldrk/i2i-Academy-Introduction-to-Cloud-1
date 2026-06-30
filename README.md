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
