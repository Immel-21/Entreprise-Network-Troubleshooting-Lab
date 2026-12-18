# 🛠️ Enterprise Network Troubleshooting Case Study (Cisco Packet Tracer)

A structured **OSI Layer 1–7 Network Incident Response Lab** demonstrating systematic fault isolation, root cause analysis (RCA), and verification across a dual-site enterprise WAN/LAN topology (**Cape Town HQ**, **Bellville Branch**, and **ISP Edge**).

![Network Topology Overview](Evidences/topology-overview.png)

---

## 🏗️ Lab Architecture & IP Addressing

| Site / Segment | Device | Interface | IP Address / Subnet | Role |
| :--- | :--- | :--- | :--- | :--- |
| **ISP Edge** | `ISP-R1` | `Gig0/0` / `Gig0/1` | `203.0.113.1/30` \| `203.0.113.9/29` | Upstream ISP Router |
| **ISP Cloud** | `WEB-SRV` | `Fa0` | `203.0.113.10/29` | External Web Server |
| **Cape Town HQ** | `CPT-R1` | `Gig0/0` / `Gig0/1` | `203.0.113.2/30` \| `172.16.0.1/30` | HQ Edge Router & PAT/NAT |
| **Cape Town HQ** | `CPT-CORE-SW1` | `SVI 10 / 20 / 99` | `172.16.10.1` \| `172.16.20.1` \| `172.16.99.1` | Layer 3 Inter-VLAN Core |
| **Cape Town HQ** | `CPT-ACC-SW1` | `Vlan99` | `172.16.99.2/24` | Layer 2 Access Switch |
| **Bellville Branch** | `BLV-R1` | `S0/0/0` / `Gig0/0` | `10.0.0.2/30` \| `172.17.10.1/24` | Branch WAN Router |

---

## 🎫 Incident Tickets & Root Cause Analysis

### Ticket #1 — Layer 2 Switching: Operations PC Cannot Reach Default Gateway
* **Reported Symptom:** `OPS-PC1` (`172.16.20.10`) experiences 100% packet loss when pinging its gateway (`172.16.20.1`) and `ADMIN-PC1` (`172.16.10.10`).
* **Diagnostic Commands:** `show interfaces trunk` and `show vlan brief` on `CPT-ACC-SW1`.
* **Root Cause:** VLAN 20 (`OPERATIONS`) was pruned from the `802.1Q` trunk link (`GigabitEthernet0/1`) connecting `CPT-ACC-SW1` to `CPT-CORE-SW1`.
* **Resolution:**
  ```cisco
  interface GigabitEthernet0/1
   switchport trunk allowed vlan add 20
  ```
* **Verification Evidence:**
  ![Ticket 1 Trunk Fix](Evidences/ticket1-trunk-fix.png)

---

### Ticket #2 — Layer 3 Routing: Bellville Branch Completely Offline from HQ
* **Reported Symptom:** `BLV-PC1` (`172.17.10.10`) receives `Destination host unreachable` when attempting to reach Cape Town HQ subnets.
* **Diagnostic Commands:** `show ip ospf neighbor`, `show ip ospf interface Serial0/0/0`, and `show ip route` on `BLV-R1`.
* **Root Cause:** OSPF adjacency between `BLV-R1` and `CPT-R1` failed to establish due to a mismatched Hello timer (`15s` configured on `BLV-R1` vs. default `10s` on `CPT-R1`).
* **Resolution:**
  ```cisco
  interface Serial0/0/0
   no ip ospf hello-interval 15
  ```
* **Verification Evidence:**
  ![Ticket 2 OSPF Neighbor Fix](Evidences/ticket2-ospf-neighbor-fix.PNG)

---

### Ticket #3 — Network Security: Admin Users Blocked from Management & Branch
* **Reported Symptom:** `ADMIN-PC1` (`172.16.10.10`) lost connectivity to `CPT-ACC-SW1` (`172.16.99.2`) and Bellville resources immediately following an ACL update.
* **Diagnostic Commands:** `show access-lists` and `show ip interface Vlan10` on `CPT-CORE-SW1`.
* **Root Cause:** Sequence `5` (`deny ip 172.16.10.0 0.0.0.255 any`) was inserted at the top of extended ACL `ADMIN_POLICY`, matching and dropping all outbound Admin traffic before reaching permit rules `10`–`30`.
* **Resolution:**
  ```cisco
  ip access-list extended ADMIN_POLICY
   no 5
  ```
* **Verification Evidence:**
  ![Ticket 3 ACL Hitcount Fix](Evidences/ticket3-acl-hitcount-fix.PNG)

---

### Ticket #4 — WAN Edge NAT/PAT: Internal Connectivity Works, External Internet Down
* **Reported Symptom:** HQ and Branch workstations communicate internally, but `ping 203.0.113.10` (`WEB-SRV`) fails across all internal hosts.
* **Diagnostic Commands:** `show ip nat translations`, `show ip nat statistics`, and `show running-config | section interface` on `CPT-R1`.
* **Root Cause:** NAT interface directions were reversed on `CPT-R1` (`Gig0/0` ISP link set to `ip nat inside` and `Gig0/1` LAN link set to `ip nat outside`), preventing inside-to-outside PAT translation.
* **Resolution:**
  ```cisco
  interface GigabitEthernet0/0
   ip nat outside
  interface GigabitEthernet0/1
   ip nat inside
  ```
* **Verification Evidence:**
  ![Ticket 4 NAT Translations](Evidences/ticket4-nat-translations.png)

---

## 📁 Repository Structure
```text
enterprise-network-troubleshooting-lab/
├── README.md                        # Incident Response Report & RCA Documentation
├── topologies/
│   ├── 01-broken-network.pkt        # Starting Packet Tracer file with 4 active faults
│   └── 02-resolved-network.pkt      # Fully verified working Packet Tracer solution
└── evidence/
    ├── topology-overview.png
    ├── ticket1-trunk-fix.png
    ├── ticket2-ospf-neighbor-fix.png
    ├── ticket3-acl-hitcount-fix.png
    └── ticket4-nat-translations.png
```

## 🚀 How to Practice With This Lab
1. Download **`topologies/01-broken-network.pkt`** and open it in **Cisco Packet Tracer** (v8.2 or newer).
2. Use the symptoms in Tickets #1–#4 above to diagnose and resolve each fault from the CLI without peeking at the resolution commands.
3. Verify full end-to-end connectivity by pinging `203.0.113.10` (`WEB-SRV`) from `ADMIN-PC1`, `OPS-PC1`, and `BLV-PC1`, or compare your configs against **`topologies/02-resolved-network.pkt`**.
