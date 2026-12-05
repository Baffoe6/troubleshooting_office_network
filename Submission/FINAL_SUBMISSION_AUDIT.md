# Final Submission Audit

Project: Small Organisation Network Design and Implementation  
Author: Lord Kingsley Baffoe  
Student ID: 2416509  
Audit date: 24 September 2026  
Method: programmatic reopen of the generated FINAL DOCX and filesystem check of the Packet Tracer artefact.

Source report used: `Submission/CN_Small_Organisation_Network_Report_updated.docx`  
(`Submission/CN_Small_Organisation_Network_Report.docx` was not present in the project folder.)

The source report was not overwritten.

---

## 1. Final report filename

| Item | Result |
|------|--------|
| File | `Submission/CN_Small_Organisation_Network_Report_FINAL.docx` |
| Opens successfully | PASS |
| Status | PASS |

## 2. Packet Tracer filename/path

| Item | Result |
|------|--------|
| Path | `Small_Organisation_Network.pkt` (project root) |
| Exists | PASS |
| Modified during this cleanup | Not modified |
| Status | PASS |

## 3. Main-body word count

| Item | Result |
|------|--------|
| Counted text | Sections 1–7 body paragraphs only |
| Excluded | Title, author line, headings, figure captions, appendix, references |
| Word count | 466 |
| Required range | 450–550 |
| Status | PASS |

## 4. Number of embedded images

| Item | Result |
|------|--------|
| Embedded images in FINAL DOCX | 22 |
| Expected (Figures 1, 1b, 2a, 2b, 3, 4a, 4b, 5, 5b, 6, 6b, 7, 8, 9, 10 + Appendix A1–A7) | 22 |
| Status | PASS |

## 5. Figure checklist

| Figure | Expected evidence | Present in FINAL DOCX | Status |
|--------|-------------------|------------------------|--------|
| Figure 1 | Annotated topology/addressing plan | Yes | PASS |
| Figure 1b | Live Packet Tracer topology | Yes | PASS |
| Figure 2a | SW1 VLAN/trunk verification | Yes | PASS |
| Figure 2b | SW2 VLAN/trunk verification | Yes | PASS |
| Figure 3 | Router-on-a-stick verification | Yes | PASS |
| Figure 4a | ADMIN-PC1 DHCP evidence | Yes | PASS |
| Figure 4b | Router DHCP bindings/pools | Yes | PASS |
| Figure 5 | Administration same-department connectivity | Yes | PASS |
| Figure 5b | Customer Support same-department connectivity | Yes | PASS |
| Figure 6 | Admin to Support interdepartmental connectivity | Yes | PASS |
| Figure 6b | Support to Admin interdepartmental connectivity | Yes | PASS |
| Figure 7 | DNS hostname resolution | Yes | PASS |
| Figure 8 | Internal website using www.company.local | Yes | PASS |
| Figure 9 | Shared printer connectivity | Yes | PASS |
| Figure 10 | Genuine server-IP troubleshooting evidence | Yes | PASS |
| Appendix A1–A7 | Supplementary configuration evidence | Yes | PASS |
| Appendix A8 | Optional corrected-server GUI | Not added (no dedicated corrected-IP screenshot) | PASS |
| Placeholders / [INSERT SCREENSHOT] | Must be absent | Absent | PASS |

## 6. Requirements checklist

| Requirement | Evidence in FINAL report | Status |
|-------------|--------------------------|--------|
| Suitable topology | Section 3 + Figures 1 and 1b | PASS |
| Meaningful device names | Figures 1, 1b and device-named captions | PASS |
| Separate departmental subnets | Section 2: VLAN 10 /27 and VLAN 20 /27 | PASS |
| Capacity for future growth | Section 2: 30 usable hosts per departmental /27 | PASS |
| Communication within Administration | Section 5 + Figure 5 | PASS |
| Communication within Customer Support | Section 5 + Figure 5b | PASS |
| Communication between departments | Section 5 + Figures 6 and 6b | PASS |
| DHCP for departmental PCs | Section 4 + Figures 4a and 4b | PASS |
| DNS service | Section 4 + Figure 7 | PASS |
| HTTP service | Section 4 + Figure 8 | PASS |
| Website accessible using hostname | Section 5 + Figure 8 (`http://www.company.local`) | PASS |
| Shared printer accessible | Section 5 + Figure 9 (`192.168.30.11`) | PASS |
| IP addresses/masks/gateways | Section 2 and Section 3 | PASS |
| Performance limitations | Section 6 (router-on-a-stick bottleneck) | PASS |
| Reliability limitations | Section 6 (single points of failure) | PASS |
| Security limitations | Section 6 (no ACLs, port security, DHCP snooping or HTTPS) | PASS |
| One genuine configuration issue and resolution | Section 7 + Figure 10 | PASS |
| Labelled screenshot evidence | 22 embedded figures with captions | PASS |

## 7. Obsolete drafting note removed

| Item | Result |
|------|--------|
| Text beginning "Note: Approximate body word count..." | Not present in FINAL DOCX |
| Status | PASS |

## 8. Grammar correction made

| Item | Result |
|------|--------|
| Required sentence | Design validation rejected 192.168.30.20; PRN-SHARED was assigned 192.168.30.11 and SRV-INTRANET was assigned 192.168.30.10 (Figure 1). |
| Verified in Section 2 | Yes |
| Status | PASS |

## 9. Technical configuration unchanged

| Check | Result | Status |
|-------|--------|--------|
| VLAN 10 192.168.10.0/27 gateway 192.168.10.1 | Unchanged | PASS |
| VLAN 20 192.168.20.0/27 gateway 192.168.20.1 | Unchanged | PASS |
| VLAN 30 192.168.30.0/28 gateway 192.168.30.1 | Unchanged | PASS |
| SRV-INTRANET current address 192.168.30.10 | Unchanged | PASS |
| PRN-SHARED current address 192.168.30.11 | Unchanged | PASS |
| DNS www.company.local to 192.168.30.10 | Unchanged | PASS |
| 192.168.30.20 used only as rejected design address | Confirmed | PASS |
| 192.168.30.1 used only as VLAN 30 gateway or historical fault | Confirmed | PASS |
| Packet Tracer .pkt unmodified | Confirmed | PASS |
| Screenshots not replaced or fabricated | Existing embedded images copied into FINAL | PASS |

## 10. Remaining human attention

| Item | Status | Note |
|------|--------|------|
| Open FINAL DOCX in Microsoft Word and check page breaks / screenshot readability | REVIEW REQUIRED | Keep-with-next was applied programmatically; visual pagination cannot be certified from this audit. |
| Confirm university wants this exact filename | REVIEW REQUIRED | Submit `CN_Small_Organisation_Network_Report_FINAL.docx` unless the brief requires a different name. |
| Original filename `CN_Small_Organisation_Network_Report.docx` | REVIEW REQUIRED | That file was missing; FINAL was generated from `CN_Small_Organisation_Network_Report_updated.docx`. |

---

## Overall audit result

**PASS**, with the two review items above (Word pagination check and submission filename preference).

No technical network values were changed. Figure 5b and Figure 10 remain present. The drafting note is gone. Body word count is 466.
