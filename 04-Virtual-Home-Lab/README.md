# VirtualBox home lab | Network and isolation review

**Project 04 · Larry Alderson · Defensive cybersecurity**

I reviewed five virtual machines to answer a practical question. Which guests share a network with the host, and which have a separate outbound path?

Three guests share the same host-only segment. Kali also has a NAT adapter. I would check forwarding on Kali and the host before describing the segment as isolated. This review documents saved configuration. Four machines were powered off and one showed Aborted, so I could not infer live connectivity from their status.

## Configured topology

Lines represent adapter attachments. They do not indicate observed traffic. The two ordinary NAT adapters are separate.

```mermaid
flowchart TD
    Host[Windows host] --- Lab[Host-only segment]
    Lab --- M[Metasploitable 2]
    Lab --- K[Kali Linux]
    Lab --- F[OpenVAS Free]
    K --- NK[Per-VM NAT for Kali]
    W[Windows 7] --- NW[Per-VM NAT for Windows]
    T[OpenVAS trial image] --- NT[Named NAT Network]
```

## Virtual machine inventory

| Guest and lab role | RAM (MB) | vCPUs | Disk (GB) | Adapter mode in order | Shared folders |
| --- | ---: | ---: | ---: | --- | ---: |
| Metasploitable 2 · vulnerable training system | 512 | — | 8 | Host-only | 0 |
| Kali Linux · analysis workstation | 4,096 | 8 | 80.09 | NAT, host-only | 3 |
| Windows 7 · legacy Windows exercises | 1,024 | — | 40 | NAT | 1 |
| OpenVAS Free 24.10.6 · assessment appliance | 5,120 | 4 | 500 | Host-only | 0 |
| OpenVAS trial image · second assessment appliance | 5,120 | 2 | 70 | Named NAT Network | 0 |

A dash means the processor count was not displayed. Disk sizes are virtual capacities. The labels identify registered VMs and disk images, not independently verified guest versions.

## What I found

**The host is part of the lab network.** Metasploitable 2 has one host-only adapter and no shared folders. The host-only segment provides no direct internet route, but the host and other attached guests can still communicate subject to their settings.

**Kali has two possible paths.** Adapter 1 uses NAT and adapter 2 joins the host-only segment. Neither the screenshots nor the adapter count establish that Kali routes traffic between them.

**File sharing needs a separate review.** Kali lists three shares and Windows 7 lists one. I would check the paths and permissions, remove unused shares and use read-only access where practical. For offline Windows exercises I would disconnect the legacy guest's NAT adapter.

## Troubleshooting and evidence limits

Two OpenVAS entries had the same RAM allocation. I distinguished them by their disks, CPU allocations and adapter modes. Only the 500 GB appliance shares the displayed host-only segment with Metasploitable 2. That makes it a plausible match for my earlier assessment, but I would need the original task history to confirm it.

The 70 GB appliance showed Aborted. I would review its VM log before assigning a cause. I have no evidence connecting that status to a previous interrupted scan.

## Validation checklist

- [ ] Check host connection sharing and routing, plus forwarding between Kali's interfaces.
- [ ] Verify that only intended systems can communicate and record the results.
- [ ] Review shared-folder permissions separately from network settings.
- [ ] Match the original scan task and date to the correct appliance.

**Lesson learned** — Adapter settings show where a VM is attached. A connectivity test shows what it can reach.

[Reference — Oracle VirtualBox virtual networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
