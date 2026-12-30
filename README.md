# Multi-Robot Sorting & Palletizing Cell (ABB RobotStudio)

Dual-robot industrial automation cell built in **ABB RobotStudio**, featuring an **IRB 1300** (ball picking) and an **IRB 2600** (tray handling) coordinated via deterministic digital I/O handshaking, custom CAD tooling, and modular RAPID architecture.

[![Watch 43-second cell visualization in Blender](https://img.youtube.com/vi/9826v0LCcHA/maxresdefault.jpg)](https://youtu.be/9826v0LCcHA)
*Click the image above to watch the 43-second visualization (RobotStudio simulation exported and rendered in Blender).*

---

## System Overview

| Component | Details |
| :--- | :--- |
| **Robots** | ABB IRB 1300 (ball picking) & ABB IRB 2600 (tray handling) |
| **Custom Tooling** | `SC_TrayTool` – tandem tray gripper designed in Autodesk Fusion (single mechanism, dual TCPs) |
| **Synchronization** | 4-phase digital I/O handshake between controllers for collision-free shared-zone coordination |
| **Smart Components** | `SC_TrayTool`, `SC_Outfeeder`, `SC_Gripper`, `SC_TrayTableSpawn` |
| **Software Stack** | ABB RobotStudio (v2026.3), RAPID, Autodesk Fusion, Blender |

---

## Key Engineering Highlights

* **Modular RAPID Architecture:** Code is structured with clear separation of concerns—splitting execution flow (`MainModule`), tray logic (`ModTrayHandling`), and calibration data (`CalibData`) so positions and work objects can be updated without touching core logic.
* **4-Phase Inter-Controller Handshaking:** Both virtual controllers coordinate shared workspace access via a deterministic 4-phase digital I/O handshake in Station Logic, eliminating timing race conditions between pick and tray-swap cycles.
* **Custom Dual-TCP End-of-Arm Tooling:** Rather than swapping tools or relying on off-the-shelf geometry, `SC_TrayTool` was modeled in Autodesk Fusion and configured as a single Smart Component mechanism with two calibrated TCPs (`tooldata`) to streamline tray changeovers.
* **Dynamic Work Object Calibration:** Uses structured `wobjdata` calibration to keep pick/place routines adaptable to station layout changes.
* **Event-Driven Cell Simulation:** Full material flow is automated using custom Smart Components (`SC_Outfeeder`, `SC_Gripper`, `SC_TrayTableSpawn`) linked through Station Logic.

---

## Repository Structure

```text
Robotstudio/
├── Robot A/                #  RAPID source files for Robot A 
├── Robot B/                #  RAPID source files for Robot B with custom TrayTool
├── Station/                # RobotStudio Pack & Go (.rspag) station archive
├── CAD/                    # Custom EOAT geometry (Autodesk Fusion exports)
└── Docs/                   # Station I/O mapping, handshake logic, and notes
```

> **Quick code preview:** Want to inspect the RAPID structure without opening RobotStudio? Jump straight to [`MainModule.mod`](./blob/master/Robot%20B/MainModule.modx) and [`ModTrayHandling.mod`](./Robot%20B/ModTrayHandling.mod).

---

## Getting Started

1. Clone or download this repository.
2. Open **ABB RobotStudio** (tested on v2026.3).
3. Go to **File → Share → Unpack & Work** and select the `.rspag` file 
4. Wait for both virtual controllers to initialize, then press **Play** in the **Simulation** tab.

---

## Author

Built as part of a higher vocational program in Robot & Automation Programming (Västerås, Sweden).  
Questions or feedback? Reach out via [LinkedIn](https://linkedin.com//in/daniel-van-den-berg-893089138/).
