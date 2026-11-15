> **At a glance:** our lab server is a **Dell PowerEdge R740** running **Proxmox VE 9.2.2**. It is offline, and we reach it from a MacBook over one Ethernet cable. The Alienware from our first plan is scrapped.

*Last updated: 11/15/26*

Full details live in the repo:
* [Lab setup](https://github.com/cjbatista/Capstone-project/blob/main/docs/lab-setup.md) : hardware, Proxmox install, network, how to connect, what we still need to record
* [Network troubleshooting](https://github.com/cjbatista/Capstone-project/blob/main/docs/network-troubleshooting.md) : how we found and fixed the disabled network ports

### Setup
| | |
|---|---|
| Server | Dell PowerEdge R740 |
| Hypervisor | Proxmox VE 9.2.2, node `aiwebhuntsrv` |
| Proxmox web UI | `https://192.168.0.121:8006` (user `root`, realm Linux PAM) |
| Network port | NIC 4, bridged as `vmbr0` |
| MacBook side | USB Ethernet adapter, `192.168.0.100/24`, no router |
| Internet on the server | None |

```mermaid
flowchart LR
    NET((Internet)) -.-|Wi-Fi| MAC["MacBook<br/>USB Ethernet 192.168.0.100/24<br/>no router, forwarding off"]
    subgraph SRV[Dell PowerEdge R740]
        NIC["NIC 4, bridge vmbr0<br/>192.168.0.121<br/>Proxmox VE 9.2.2"]
        IDRAC["iDRAC port<br/>not cabled right now"]:::off
    end
    MAC ===|one Ethernet cable| NIC
    classDef off fill:#f3f4f6,stroke:#9ca3af,stroke-dasharray:4 4,color:#555
```

Only the MacBook touches the internet, over Wi-Fi. The cable carries nothing but Mac to server traffic.

### What we did ([#79](https://github.com/cjbatista/Capstone-project/issues/79))
1. Got the R740.
2. Connected it to power and brought it online.
3. Did the initial physical setup.
4. Installed Proxmox VE 9.2.2.
5. Set up the network interface: `vmbr0` on NIC 4, address `192.168.0.121`.
6. Could not reach the server on any port. The server's physical network ports were disabled.
7. Enabled the ports, which fixed it.
8. Cabled NIC 4 straight to the MacBook. No switch, no router.
9. Logged in to Proxmox from the MacBook with no internet on the server (11/14/26).

### Connecting
1. Plug the cable into NIC 4 and the MacBook's USB Ethernet adapter.
2. Give the adapter a manual address in the same range (ours is `192.168.0.100`, mask `255.255.255.0`). Leave Router empty.
3. Open `https://192.168.0.121:8006` and accept the certificate warning.

Keep Internet Sharing off on the MacBook. It is the one setting that would give the server internet through the Mac.

### What we learned on 11/14
* A link light only proves the cable. Both ends need an address in the same range.
* If the Mac has no address in a range, it sends that traffic over Wi-Fi. `route -n get <address>` shows which way it goes.
* `tcpdump` on the cable shows what the other end is doing.
* `vmbr0` is a Proxmox software bridge, not a port on the back of the server.
* Boot keys: F2 is System Setup, F10 is the Lifecycle Controller, F11 is the boot menu.

### Still to record
* CPU, memory, disks, and RAID mode
* Proxmox install choices (disk, filesystem)
* Where the ports were disabled and the setting we changed
* iDRAC: keep it or not, its login, a fixed address
* Date we got the R740, and why we scrapped the Alienware
* Which device is the secondary device that manages the R740 and runs the attacks ([#81](https://github.com/cjbatista/Capstone-project/issues/81))

Tracked in [#80](https://github.com/cjbatista/Capstone-project/issues/80).

Passwords go in a password manager, never on this wiki or in the repo.
