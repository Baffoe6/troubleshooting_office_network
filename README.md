# Small Organisation Network

Cisco Packet Tracer artefact for a university Computer Networks assessment: a two-department office LAN with VLAN segmentation, router-on-a-stick routing, DHCP, DNS, HTTP, and a shared printer.

| Item | Status |
|------|--------|
| Packet Tracer topology | Complete |
| Core connectivity tests | Verified (evidence in `Evidence/`) |
| Word report with embedded figures | `Submission/CN_Small_Organisation_Network_Report.docx` |
| Printer address | `192.168.30.11` (not `.20` — invalid in `/28`) |

---

## Quick start

1. Open `Small_Organisation_Network.pkt` in Cisco Packet Tracer.
2. Confirm all links show green triangles.
3. Read the report: `Submission/CN_Small_Organisation_Network_Report.docx`.
4. Before hand-in: fill in student name/ID on the DOCX cover lines.

Optional — rebuild the Word report after changing screenshots:

```powershell
pip install python-docx
python Submission/build_report_docx.py
```

---

## Repository layout

```text
troubleshooting_office_network/
├── README.md
├── Small_Organisation_Network.pkt          # Main Packet Tracer file
├── Evidence/                               # 29 purpose-named screenshots
└── Submission/
    ├── CN_Small_Organisation_Network_Report.docx
    ├── build_report_docx.py
    ├── 01_Final_Evidence_Register.md       # Figure ↔ file map
    ├── 02_Figure_Captions.md
    ├── 03_Final_Test_Matrix.md             # PASS/FAIL matrix
    ├── 04_Technical_Report_500_words.md    # Narrative source (markdown)
    ├── 05_Submission_Checklist.md
    └── 06_Filenames_and_Folder_Structure.md
```

| Path | What it is for |
|------|----------------|
| `.pkt` file | Working network simulation |
| `Evidence/` | Screenshots cited in the report |
| `Submission/` Word document | Marked written deliverable |
| `Submission/01`–`06` markdown files | Audit trail (register, matrix, captions) |

---

## Logical topology

```text
                     R1-ORG-ROUTER (2911)
                     Gi0/0 802.1Q trunk
                              |
                         SW1-ADMIN
                    Gi0/1 trunk | Gi0/2 trunk
           Fa0/1–2 VLAN 10      |
      ADMIN-PC1 / ADMIN-PC2     |
                                |
                          SW2-SUPPORT
              Fa0/1–2 VLAN 20   |   Fa0/3–4 VLAN 30
     SUPPORT-PC1 / SUPPORT-PC2  |   SRV-INTRANET / PRN-SHARED
```

Annotated diagram: `Evidence/00_Figure1_Network_Topology_Annotated_Diagram.png`  
Live Packet Tracer view: `Evidence/30_Topology_Packet_Tracer_Workspace_Live.png`

---

## Design summary

### Assessment requirements → design

| Requirement | How it is met |
|-------------|---------------|
| Separate departmental networks | VLAN 10 + VLAN 20 |
| Communicate within department | Same-VLAN switching |
| Communicate between departments | Router-on-a-stick on R1 |
| Shared internal website | SRV-INTRANET HTTP + DNS |
| Shared network printer | PRN-SHARED in VLAN 30 |
| Automatic host config | DHCP on R1 (`ADMIN-DHCP`, `SUPPORT-DHCP`) |
| Hostname access | `www.company.local` → `192.168.30.10` |
| Capacity for growth | `/27` = 30 usable hosts per department |

### IPv4 addressing

| VLAN | Name | Network | Mask | Gateway | Usable hosts |
|------|------|---------|------|---------|--------------|
| 10 | ADMINISTRATION | `192.168.10.0/27` | `255.255.255.224` | `192.168.10.1` | 30 |
| 20 | CUSTOMER_SUPPORT | `192.168.20.0/27` | `255.255.255.224` | `192.168.20.1` | 30 |
| 30 | SHARED_SERVICES | `192.168.30.0/28` | `255.255.255.240` | `192.168.30.1` | 14 |

| Host | Address | Method |
|------|---------|--------|
| SRV-INTRANET | `192.168.30.10` | Static |
| PRN-SHARED | `192.168.30.11` | Static |
| DNS (via DHCP) | `192.168.30.10` | Distributed to PCs |
| Domain | `company.local` | DHCP `domain-name` |

Important: Usable range for VLAN 30 is `192.168.30.1`–`192.168.30.14`. Address `192.168.30.20` is outside this subnet and must not be used.

### Devices

| Device | Model / type | Role |
|--------|--------------|------|
| R1-ORG-ROUTER | Cisco 2911 | Inter-VLAN routing + DHCP |
| SW1-ADMIN | Cisco 2960-24TT | Admin access + trunks to R1/SW2 |
| SW2-SUPPORT | Cisco 2960-24TT | Support + shared services |
| ADMIN-PC1, ADMIN-PC2 | PC-PT | VLAN 10 DHCP clients |
| SUPPORT-PC1, SUPPORT-PC2 | PC-PT | VLAN 20 DHCP clients |
| SRV-INTRANET | Server-PT | DNS + HTTP |
| PRN-SHARED | Printer-PT | Shared printer |

### Key port map

| From | Interface | To | Interface | Purpose |
|------|-----------|-----|-----------|---------|
| R1-ORG-ROUTER | Gi0/0 | SW1-ADMIN | Gi0/1 | ROAS trunk |
| SW1-ADMIN | Gi0/2 | SW2-SUPPORT | Gi0/1 | Inter-switch trunk |
| SW1-ADMIN | Fa0/1–Fa0/2 | ADMIN-PC1/2 | Fa0 | Access VLAN 10 |
| SW2-SUPPORT | Fa0/1–Fa0/2 | SUPPORT-PC1/2 | Fa0 | Access VLAN 20 |
| SW2-SUPPORT | Fa0/3 | SRV-INTRANET | Fa0 | Access VLAN 30 |
| SW2-SUPPORT | Fa0/4 | PRN-SHARED | Fa0 | Access VLAN 30 |

---

## Quick re-verification (optional)

Run these if you need to reconfirm before submission:

| Test | From | Command / action | Expect |
|------|------|------------------|--------|
| DHCP | ADMIN-PC1 / SUPPORT-PC1 | Desktop → IP Configuration = DHCP; or `ipconfig /all` | Correct subnet, GW, DNS `.30.10` |
| Same dept (Admin) | ADMIN-PC1 | `ping 192.168.10.7` | 4/4 |
| Same dept (Support) | SUPPORT-PC1 | `ping 192.168.20.7` | 4/4 |
| Interdept | ADMIN-PC1 | `ping 192.168.20.6` | 4/4 (retry once if first packet times out) |
| DNS | Any dept PC | `ping www.company.local` | Resolves to `192.168.30.10` |
| HTTP | ADMIN-PC1 | Browser → `http://www.company.local` | Intranet page loads |
| Printer | Both depts | `ping 192.168.30.11` | 4/4 |

> First-ping timeouts in Packet Tracer are often ARP/convergence, not a config fault. Prefer a clean second attempt (4/4) for screenshots.

Switch / router checks:

```text
! SW1-ADMIN / SW2-SUPPORT
show vlan brief
show interfaces trunk

! R1-ORG-ROUTER
show ip interface brief
show ip route
show ip dhcp binding
```

---

## Evidence and report

- Screenshots use purpose-based names, e.g.  
  `33_Interdepartment_ADMIN-PC1_to_SUPPORT-PC1_Labelled_4of4.png`
- Full figure map: [`Submission/01_Final_Evidence_Register.md`](Submission/01_Final_Evidence_Register.md)
- Test matrix: [`Submission/03_Final_Test_Matrix.md`](Submission/03_Final_Test_Matrix.md)
- Captions: [`Submission/02_Figure_Captions.md`](Submission/02_Figure_Captions.md)

The DOCX embeds Figures 1–10 (plus appendix configuration shots) and uses Harvard referencing.

---

## Troubleshooting incidents (real)

### 1. Server IP conflict (primary — discussed in report)

| | |
|--|--|
| Symptom | Support could reach gateway but not `192.168.30.10`; DNS hostname failed |
| Cause | SRV-INTRANET set to `192.168.30.1` (same as R1 Gi0/0.30); gateway/DNS empty |
| Fix | `192.168.30.10` / `255.255.255.240`, GW `192.168.30.1`, DNS `192.168.30.10` |
| Evidence | `Evidence/16_Troubleshoot_SRV_Incorrect_Static_IP_192.168.30.1.png` |

### 2. Printer missing gateway (secondary)

| | |
|--|--|
| Symptom | Admin ping to `192.168.30.11` → 100% loss |
| Cause | PRN-SHARED had IP/mask but no default gateway |
| Fix | Set gateway to `192.168.30.1` |
| Evidence | `Evidence/24_Troubleshoot_Printer_Ping_Fail_No_Gateway.png` |

---

## Submit checklist

- [ ] Student name and ID filled on the DOCX
- [ ] `.pkt` opens and links are green
- [ ] Report word count still ~450–550 (body only)
- [ ] Do not revert printer to `192.168.30.20`
- [ ] Zip if required: `CN_Small_Organisation_Network_<StudentID>.zip`

Full list: [`Submission/05_Submission_Checklist.md`](Submission/05_Submission_Checklist.md)

---

## Academic integrity

This package is for a taught assessment. Do not claim a PASS for any test without matching screenshot evidence in `Evidence/`. Do not invent troubleshooting incidents beyond those documented above.
