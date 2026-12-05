# Small Organisation Network Design and Implementation Report

Computer Networks — Cisco Packet Tracer Practical Artefact

> Primary deliverable (figures embedded):  
> `Submission/CN_Small_Organisation_Network_Report.docx`  
> Rebuild with: `python Submission/build_report_docx.py`

---

## 1. Introduction and design rationale

This practical artefact implements a small-organisation LAN serving Administration and Customer Support within a single building (Figure 1). The solution uses VLAN segmentation with router-on-a-stick inter-VLAN routing in Cisco Packet Tracer so that each department retains a separate local network while employees can still communicate across departments and reach shared intranet and printing resources. Logical segmentation using VLANs is a standard approach for containing broadcast domains on shared switching infrastructure (Cisco, 2020; Kurose and Ross, 2021).

## 2. VLAN, subnetting and addressing

Three VLANs were implemented. VLAN 10 (Administration) uses 192.168.10.0/27 and VLAN 20 (Customer Support) uses 192.168.20.0/27. Each /27 supplies 30 usable addresses, exceeding the needs of eight and ten employees and leaving headroom for growth. VLAN 30 (Shared Services) uses 192.168.30.0/28, giving 14 usable hosts for the gateway, server, printer and future services. Host addresses must fall within the usable range of the chosen prefix (Forouzan, 2017). Design validation rejected 192.168.30.20; PRN-SHARED was assigned 192.168.30.11 and SRV-INTRANET 192.168.30.10 (Figure 1).

## 3. Topology, trunking and inter-VLAN routing

The topology comprises one Cisco 2911 router, two 2960 switches, four PCs, one server and one printer. Switch verification confirmed VLANs 10, 20 and 30 with active IEEE 802.1Q trunks (Figures 2a–2b). IEEE 802.1Q enables multiple VLANs to share a trunk (IEEE, 2014). Access ports place Administration in VLAN 10, Support in VLAN 20, and server/printer in VLAN 30. Subinterfaces GigabitEthernet0/0.10, .20 and .30 provide gateways 192.168.10.1/27, 192.168.20.1/27 and 192.168.30.1/28 (Figure 3). Router-on-a-stick is economical for small networks but concentrates cross-VLAN traffic on one interface (Cisco, 2020).

## 4. DHCP, DNS, HTTP and shared printer services

DHCP pools ADMIN-DHCP and SUPPORT-DHCP distribute address, mask, gateway and DNS 192.168.30.10, reducing manual addressing errors (Droms, 1997). Figures 4a–4b show client allocation and bindings 192.168.10.6–.7 and 192.168.20.6–.7. SRV-INTRANET provides DNS and HTTP; DNS maps www.company.local to 192.168.30.10 (Mockapetris, 1987). The shared printer uses static addressing in VLAN 30 so both departments can reach a common resource.

## 5. Testing evidence

Verified testing confirmed Administration same-VLAN connectivity (Figure 5), Customer Support same-VLAN connectivity (Figure 5b), interdepartmental reachability in both directions (Figures 6–6b), DNS resolution (Figure 7), HTTP access via hostname (Figure 8), and printer reachability from both departments (Figure 9). Supplementary configuration screenshots appear in Appendix A.

## 6. Performance, reliability and security limitations

Performance is adequate at this scale, with switched access and VLAN-bounded broadcasts, but router-on-a-stick may bottleneck as demand grows (Cisco, 2020). Reliability is limited by single points of failure—the router, inter-switch trunk and DNS/HTTP server. VLANs alone do not enforce fine-grained access policy (Kurose and Ross, 2021); no ACLs, port security, DHCP snooping or HTTPS were configured, so further hardening is recommended for production use.

## 7. Configuration issue and resolution

A genuine fault occurred when SRV-INTRANET was set to 192.168.30.1, conflicting with the VLAN 30 gateway (Figure 10) and blocking Support server/DNS access. After correction to 192.168.30.10/28 with gateway 192.168.30.1 and DNS 192.168.30.10, connectivity, hostname resolution and HTTP access were restored. Overall, the artefact meets the verified requirements within a teaching-scale single-router design.

## References

Cisco (2020) Routing between VLANs with a router-on-a-stick. Available at: https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/41800-vlan.html (Accessed: 14 September 2026).

Droms, R. (1997) Dynamic Host Configuration Protocol. RFC 2131. Available at: https://www.rfc-editor.org/rfc/rfc2131 (Accessed: 14 September 2026).

Forouzan, B.A. (2017) Data communications and networking. 5th edn. New York: McGraw-Hill Education.

IEEE (2014) IEEE Standard for Local and metropolitan area networks—Bridges and Bridged Networks (IEEE Std 802.1Q). Available at: https://ieeexplore.ieee.org/document/6991462 (Accessed: 14 September 2026).

Kurose, J.F. and Ross, K.W. (2021) Computer networking: a top-down approach. 8th edn. Harlow: Pearson Education.

Mockapetris, P. (1987) Domain names — concepts and facilities. RFC 1034. Available at: https://www.rfc-editor.org/rfc/rfc1034 (Accessed: 14 September 2026).
