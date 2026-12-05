# Final Test Matrix

Do not mark PASS without corresponding evidence. Items awaiting screenshots remain NOT VERIFIED.

| Test ID | Requirement | Source | Destination | Expected result | Actual result (from evidence) | Evidence screenshot | Status |
|---------|-------------|--------|-------------|-----------------|-------------------------------|---------------------|--------|
| T1a | DHCP — Administration | ADMIN-PC1 | DHCP (R1) | Auto IPv4, mask, GW, DNS | 192.168.10.6 /27; GW 192.168.10.1; DNS 192.168.30.10 | `08_…`, `09_…`, `14_…` | PASS |
| T1b | DHCP — Administration | ADMIN-PC2 | DHCP (R1) | Auto IPv4, mask, GW, DNS | 192.168.10.7 /27; GW 192.168.10.1; DNS 192.168.30.10 | `10_…`, `14_…` | PASS |
| T1c | DHCP — Customer Support | SUPPORT-PC1 | DHCP (R1) | Auto IPv4, mask, GW, DNS | 192.168.20.6 /27; GW 192.168.20.1; DNS 192.168.30.10 | `11_…`, `13_…`, `14_…` | PASS |
| T1d | DHCP — Customer Support | SUPPORT-PC2 | DHCP (R1) | Auto IPv4, mask, GW, DNS | 192.168.20.7 /27; GW 192.168.20.1; DNS 192.168.30.10 | `12_…`, `14_…` | PASS |
| T2a | Same-department communication | ADMIN-PC1 | ADMIN-PC2 (192.168.10.7) | Ping 4/4, 0% loss | Sent=4, Received=4, Lost=0 | `29_ADMIN-PC1_Printer_Recovery_and_Same_Department_Admin.png` | PASS |
| T2b | Same-department communication | SUPPORT-PC1 | SUPPORT-PC2 (192.168.20.7) | Ping 4/4, 0% loss | Sent=4, Received=4, Lost=0; TTL=128; SUPPORT-PC1 labelled | `32_Same_Department_Support_PC1_to_PC2.png` | PASS |
| T3a | Interdepartment communication | SUPPORT-PC1 | ADMIN-PC2 (192.168.10.7) | Ping 4/4, 0% loss | Sent=4, Received=4, Lost=0; TTL=127 | `34_Interdepartment_SUPPORT-PC1_to_ADMIN-PC2_4of4.png` | PASS |
| T3b | Interdepartment communication | ADMIN-PC1 → SUPPORT-PC1 | 192.168.20.6 | Ping 4/4, 0% loss | First: 3/4; clean retest: Sent=4, Received=4, Lost=0; ADMIN-PC1 labelled | `33_Interdepartment_ADMIN-PC1_to_SUPPORT-PC1_Labelled_4of4.png` | PASS |
| T4a | Server connectivity | ADMIN-PC1 | SRV-INTRANET 192.168.30.10 | Ping 4/4 | Sent=4, Received=4, Lost=0 | `25_ADMIN-PC1_DNS_Server_Printer_Tests.png` | PASS |
| T4b | Server connectivity | SUPPORT-PC1 | SRV-INTRANET 192.168.30.10 | Ping 4/4 | 4/4 after retry | `26_…`, `27_…` | PASS |
| T5 | DNS hostname resolution | ADMIN-PC1 | www.company.local | Resolves to 192.168.30.10; reachable | Resolved to 192.168.30.10; 4/4 | `25_…`, `28_…` | PASS |
| T6 | HTTP via hostname | ADMIN-PC1 | http://www.company.local | Intranet page loads | Page displayed | `22_HTTP_ADMIN-PC1_Browser_www.company.local.png` | PASS |
| T7a | Shared printer | ADMIN-PC1 | PRN-SHARED 192.168.30.11 | Ping 4/4 | Fail then 4/4 | `29_…`, `25_…` | PASS |
| T7b | Shared printer | SUPPORT-PC1 | PRN-SHARED 192.168.30.11 | Ping 4/4 | Sent=4, Received=4, Lost=0 | `26_…`, `27_…` | PASS |
| T8 | Topology completeness | — | — | 1 router, 2 switches, 4 PCs, server, printer | Present | `00_Figure1_…`, `30_Topology_…` | PASS |
| T9 | VLAN / trunking | SW1 / SW2 | — | VLANs 10/20/30; trunks active | Verified | `03_…`, `04_…` | PASS |
| T10 | Inter-VLAN routing | R1 | VLANs 10/20/30 | Subinterfaces up; connected routes | Verified | `06_R1_Router_on_a_Stick_Interface_and_Route_Verification.png` | PASS |

---

## Troubleshooting log (genuine incidents only)

| ID | Problem | Observed symptom | Likely cause | Diagnostic method | Configuration change | Retest | Final result |
|----|---------|------------------|--------------|-------------------|----------------------|--------|--------------|
| TR1 | SRV-INTRANET wrong static IP | Support could ping GW but not 192.168.30.10; DNS hostname failed | Server set to 192.168.30.1 (conflict with R1 Gi0/0.30); GW/DNS 0.0.0.0 | `16_Troubleshoot_SRV_Incorrect_Static_IP_192.168.30.1.png` | Corrected to 192.168.30.10 /28; GW 192.168.30.1; DNS 192.168.30.10 | Ping server; DNS; HTTP | RESOLVED |
| TR2 | Printer missing default gateway | ADMIN-PC1 → 192.168.30.11: 100% loss | Incomplete static config on PRN-SHARED | `24_Troubleshoot_Printer_Ping_Fail_No_Gateway.png` | Set gateway 192.168.30.1 | Admin and Support pings 4/4 | RESOLVED |

---

## Update rule when outstanding screenshots arrive

1. Save into `Evidence/` using the pending filename above.  
2. Update T2b Actual result + Status → PASS.  
3. Activate Figure 5b caption in the report appendix.  
4. Optionally add one sentence to the report testing paragraph confirming Support same-VLAN 4/4 (keep total words 450–550).
