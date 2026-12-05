# Professional Figure Captions

Use these captions under figures in the report or evidence appendix.

---

Figure 1 — Final Packet Tracer Network Topology  
File: `00_Figure1_Network_Topology_Annotated_Diagram.png`  
Annotated logical/physical topology showing R1-ORG-ROUTER, SW1-ADMIN, SW2-SUPPORT, departmental PCs, SRV-INTRANET and PRN-SHARED, with VLAN addressing.  
Supports: overall design and required device set.

Figure 1b — Live Packet Tracer Workspace (optional)  
File: `30_Topology_Packet_Tracer_Workspace_Live.png`  
Live Packet Tracer workspace with operational (green) links and correct device names.  
Supports: implementation evidence of the completed artefact.

Figure 2a — VLAN and Trunk Verification (SW1-ADMIN)  
File: `03_SW1_VLAN_Brief_and_Trunk_Verification.png`  
`show vlan brief` / `show interfaces trunk` on SW1 confirming VLAN 10 access ports and 802.1Q trunking.  
Supports: Administration VLAN and trunking.

Figure 2b — VLAN and Trunk Verification (SW2-SUPPORT)  
File: `04_SW2_VLAN_Brief_and_Trunk_Verification.png`  
`show vlan brief` / `show interfaces trunk` on SW2 confirming VLAN 20/30 access ports and trunking of VLANs 10, 20 and 30.  
Supports: Support and Shared Services VLANs; inter-switch trunk.

Figure 3 — Router-on-a-Stick Verification  
File: `06_R1_Router_on_a_Stick_Interface_and_Route_Verification.png`  
Subinterfaces GigabitEthernet0/0.10, .20 and .30 up with gateways and connected routes for /27, /27 and /28.  
Supports: inter-VLAN routing.

Figure 4a — Automatic DHCP Allocation (Client)  
File: `08_DHCP_ADMIN-PC1_ipconfig_all_and_Gateway_Ping.png`  
ADMIN-PC1 `ipconfig /all` showing DHCP-assigned address, mask, gateway and DNS 192.168.30.10.  
Supports: automatic addressing for employees.

Figure 4b — DHCP Bindings and Pools (Router)  
File: `14_DHCP_R1_Bindings_and_Pools_Verification.png`  
R1 `show ip dhcp binding` / `show ip dhcp pool` confirming automatic leases for both departments.  
Supports: DHCP service verification.

Figure 5 — Same-Department Connectivity (Administration)  
File: `29_ADMIN-PC1_Printer_Recovery_and_Same_Department_Admin.png`  
ADMIN-PC1 → ADMIN-PC2 (192.168.10.7): Sent = 4, Received = 4, Lost = 0.  
Supports: communicate within Administration.

Figure 5b — Same-Department Connectivity (Customer Support)  
File: `32_Same_Department_Support_PC1_to_PC2.png`  
SUPPORT-PC1 → SUPPORT-PC2 (192.168.20.7): Sent = 4, Received = 4, Lost = 0; TTL = 128.  
Supports: communicate within Customer Support.

Figure 6 — Interdepartmental Connectivity (Admin → Support)  
File: `33_Interdepartment_ADMIN-PC1_to_SUPPORT-PC1_Labelled_4of4.png`  
ADMIN-PC1 → SUPPORT-PC1 (192.168.20.6): clean retest Sent = 4, Received = 4, Lost = 0.  
Supports: communication between departments.

Figure 6b — Interdepartmental Connectivity (Support → Admin)  
File: `34_Interdepartment_SUPPORT-PC1_to_ADMIN-PC2_4of4.png`  
SUPPORT-PC1 → ADMIN-PC2 (192.168.10.7): Sent = 4, Received = 4, Lost = 0; TTL = 127.  
Supports: bidirectional interdepartment communication.

Figure 7 — DNS Hostname Resolution  
File: `25_ADMIN-PC1_DNS_Server_Printer_Tests.png`  
`ping www.company.local` resolves to 192.168.30.10 with 0% loss.  
Supports: hostname access to the internal website.

Figure 8 — Internal Website Access Using Hostname  
File: `22_HTTP_ADMIN-PC1_Browser_www.company.local.png`  
ADMIN-PC1 browser loading `http://www.company.local` (Company Internal Website).  
Supports: shared internal web server.

Figure 9 — Shared Printer Connectivity  
File: `26_SUPPORT-PC1_Server_and_Printer_Connectivity.png`  
Successful ping to PRN-SHARED (192.168.30.11) from SUPPORT-PC1 (also evidenced from Admin in Figure 5).  
Supports: shared network printer access.

Figure 10 — Troubleshooting: Incorrect Server Addressing  
File: `16_Troubleshoot_SRV_Incorrect_Static_IP_192.168.30.1.png`  
Incorrect SRV-INTRANET static IP 192.168.30.1 (conflict with VLAN 30 gateway) prior to correction.  
Supports: genuine configuration issue discussed in the report.

---

## Appendix figures (extra screenshots)

Appendix A1 — ROAS configuration commands — `07_R1_Router_on_a_Stick_Subinterface_Config.png`  
Appendix A2 — DNS A-record configuration — `17_DNS_SRV_A_Record_www.company.local.png`  
Appendix A3 — HTTP index.html — `18_HTTP_SRV_Intranet_index.html_Config.png`  
Appendix A4 — Printer static IP — `23_Printer_PRN-SHARED_Static_IP_Config.png`  
Appendix A5 — DHCP GUI (all PCs) — `09` to `12` DHCP IP Configuration GUI screenshots  
Appendix A6 — Printer troubleshooting (fail) — `24_Troubleshoot_Printer_Ping_Fail_No_Gateway.png`
