# enterprise-helpdesk-troubleshooting-logs
CompTIA A+ Personal Project | Enterprise helpdesk troubleshooting logs and ticket resolution notes mirroring professional SLA standards.
# CompTIA A+ Helpdesk Simulation & Enterprise Troubleshooting Logs

## 📌 Project Overview
This repository contains a dedicated engineering log detailing the identification, isolation, and remediation of simulated enterprise desktop and network infrastructure failures. All troubleshooting workflows were logged following strict corporate service level agreements (SLAs) and structured helpdesk documentation standards, aligning directly with **CompTIA A+ technical objectives**.

---

## 🧰 Simulated Scenarios & Diagnostics

### 🎫 Ticket ID: HD-2026-01 — Critical System Boot Failure (BSOD Loop)
* **Severity:** Critical (P1) | **User Impact:** 1 User (Workstation Offline)
* **Resolution Workflow:** Booted into Windows Recovery Environment (WinRE) using a Windows installation ISO. Ran file system integrity checks and rebuilt partition blocks via the command line:
  ```cmd
  chkdsk C: /f /r
  sfc /scannow /offbootdir=C:\ /offwindir=C:\Windows
  bootrec /fixmbr
  bootrec /fixboot
  bootrec /rebuildbcd
  ```
* **📸 Verification Proof:** 
  ![Windows System File Integrity Verification Scan Check](Screenshots/sfc_scan.png)
* **📋 Root-Cause Analysis (RCA):** A hard shutdown during a critical system transaction corrupted key Windows boot files and sectors on the virtual drive partition. **Status: Resolved.**

---

### 🎫 Ticket ID: HD-2026-02 — Active Directory Network Connectivity Drop
* **Severity:** High (P2) | **User Impact:** Departmental Outage
* **Resolution Workflow:** Audited the client interface configuration using network commands. Discovered a hypervisor-level network lane mismatch that disconnected the client from the domain's DHCP/DNS switch. Standardized the adapter to `intnet` and flushed the stack:
  ```cmd
  ipconfig /all
  ipconfig /release
  ipconfig /renew
  ipconfig /flushdns
  ```
* **📸 Verification Proof:** 
  ![Client Workstation IP Configuration Network Isolation Fault Output](Screenshots/ipconfig_fault.png)
* **📋 Root-Cause Analysis (RCA):** Network configuration drift mismatched the client's virtual switch lane, forcing the workstation to default to an invalid APIPA (`169.254.x.x`) configuration. **Status: Resolved.**

---

### 🎫 Ticket ID: HD-2026-03 — System Instability & Registry Corruption
* **Severity:** Medium (P3) | **User Impact:** 1 User (Application Crashes)
* **Resolution Workflow:** Inspected the *Windows Logs > System* section within Event Viewer to isolate underlying hardware driver anomalies. Booted into Safe Mode, backed up the system registry architecture, and cleaned orphaned vendor keys:
  ```cmd
  eventvwr.msc
  regedit -> File -> Export -> Registry Backup
  ```
* **📸 Verification Proof:** 
  ![Windows System Event Viewer Filtered System Error Diagnostics Log](Screenshots/event_viewer_error.png)
* **📋 Root-Cause Analysis (RCA):** A recent faulty hardware vendor driver update wrote corrupt key-value pairs directly to the local machine registry hive, causing systemic application resource deadlocks. **Status: Resolved.**
