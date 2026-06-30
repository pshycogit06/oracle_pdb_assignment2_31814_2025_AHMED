# Oracle Pluggable Database (PDB) Administration

## 1. Assignment Overview
This repository contains the practical implementation of Oracle Multitenant Architecture management, focusing on provisioning, lifecycle management, user control, and container verification in Oracle 21c.

## 2. Oracle Environment
- Oracle Database Version: Oracle Database 21c Express Edition / Enterprise Edition
- Operating System: Windows 11 Pro
- Tools Used: SQL*Plus, Oracle Enterprise Manager (OEM) Express, Git

## 3. Task Documentation
### Task 1: PDB & User Provisioning
- The pluggable database **AH_PDB_31814_2025** was created from the seed database template.
- Context was toggled to the container to safely generate local user **ahmed_plsqlauca_31814_2025** with administrative permissions.

### Task 2: Isolation & Temporary PDB Lifecycle
- Managed isolation boundaries by instantiating **AH_TO_DELETE_PDB_31814_2025**.
- Unmounted, closed, and permanently purged the container using drop criteria safely removing underlying block storage configurations.

### Task 3: Enterprise Manager Verification
- Connected to OEM Express dashboard confirming operational telemetry parameters, container states, and system metadata.

### Supporting Screenshots
All task outputs are documented in the `screenshots/` directory:

| Screenshot | Description |
|---|---|
| `screenshots/pdb_creation.png` | Output of PDB creation from seed |
| `screenshots/user_creation.png` | Local user creation inside PDB |
| `screenshots/user_login.png` | Successful login as local user |
| `screenshots/temporary_pdb_creation.png` | Temporary PDB instantiation |
| `screenshots/temporary_pdb_deletion.png` | Temporary PDB dropped |
| `screenshots/oem_dashboard.png` | OEM Express container state view |

---
## 4. Challenges and Solutions
- Challenge: PDB status showing as MOUNTED upon initial creation or system reboot.
- Solution: Enforced container multi-state retention using ALTER PLUGGABLE DATABASE ALL OPEN; and structural state-saving queries to ensure continuous availability.

## 5. Lessons Learned
- Acquired distinct technical comprehension of Multi-tenant container architecture (CDB vs PDB dynamics).
- Mastered user isolation rules inside pluggable containers and structural automated cleanups.

## 6. Integrity Statement
I confirm that this assignment represents my own practical work, screenshots, and documentation. All external resources consulted have been properly acknowledged.
