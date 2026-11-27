# Complex Networking Project

A mid-size office network designed and simulated in **Cisco Packet Tracer** as the complex engineering project for the Networking Lab (**CSE 341.2**) at Southeast University, Dhaka.

## Overview

This project covers the design, configuration, and verification of a multi-department office network. It includes the full simulation files, the written project report, and the course assignment submission.

> **Note:** Fill in the bracketed items below with your actual design details (topology, VLANs, IP plan, protocols).

## Repository Contents

| File | Description |
|------|-------------|
| `MID SIZE OFFICE FINAL PROJECT.pkt` | Initial Packet Tracer topology and configuration for the mid-size office network |
| `FINAL PROJECT FIXED.pkt` | Corrected, final version of the simulation with fixes applied |
| `Networking LAB - Complex Engineering Project Report.docx` | Full project report: problem statement, design, implementation, and analysis |
| `CSE341.2_Assignment_ID-2022000000066.pdf` | Course assignment submission |

## Requirements

- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (use a recent version; open `.pkt` files via **File > Open**)
- A Word/PDF viewer for the report and assignment

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/rafin2312/Complex-Networking-Project.git
   cd Complex-Networking-Project
   ```
2. Open **`FINAL PROJECT FIXED.pkt`** in Cisco Packet Tracer (this is the final, working version).
3. Wait for the links to turn green, then test connectivity (e.g., `ping` between end devices in **Desktop > Command Prompt**).
4. Inspect device configs through each device's **CLI** tab.

## Network Design

Fill in the sections that apply to your design:

- **Topology:** [e.g., hierarchical: core / distribution / access]
- **Departments / VLANs:** [e.g., VLAN 10 Admin, VLAN 20 Sales, VLAN 30 IT]
- **IP addressing:** [subnet scheme and address ranges]
- **Routing:** [e.g., static, RIP, OSPF, inter-VLAN routing]
- **Services:** [e.g., DHCP, DNS, NAT, ACLs, WLAN]
- **Security:** [e.g., port security, ACLs, SSH]

## Verification

Describe the tests used to confirm the network works, for example:

- End-to-end ping between departments
- DHCP lease assignment
- Inter-VLAN routing
- ACL / security rule checks

Screenshots and detailed results are in the project report.

## Documentation

See **`Networking LAB - Complex Engineering Project Report.docx`** for the complete write-up, including objectives, design rationale, configuration, and conclusions.

## Author

**Md. Kamran Hasan Rafin**
CSE, Southeast University, Dhaka, Bangladesh
Student ID: 2022000000066
GitHub: [@rafin2312](https://github.com/rafin2312)

## License

This project was created for academic purposes. Add a license here if you intend to share it for reuse.
