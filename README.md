# Energy Optimiser (WattWise AI) — Complete Milestone Documentation (Milestones I–III)

> **Course:** `2026CSAE102` — Technology and Sustainability  
> **Institution:** School of Computer Science Engineering and Technology (CSET), Bennett University  
> **Team Name:** Bro code  
> **Project Title:** Energy Optimiser (WattWise AI) — AI-Powered Smart Energy Monitoring, Anomaly Detection & Predictive Load Optimization for Campus Buildings  
> **Deliverable Type:** App with Code & Engineering Product / Utility  
> **Final Submission & Presentation Date:** 1 December 2026  

---

## 1. Team Roster & Individual Ownership

| Team Member | Enrollment No. | Role | Primary Responsibilities Across Milestones I–III |
| :--- | :--- | :--- | :--- |
| **Sarthak** | `S26CSEU3507` | **Team Leader** & ML / Data Pipeline Lead | Minute-level telemetry ingestion pipeline (`REST`/`MQTT`), baseline load forecasting models, high-load / zero-occupancy anomaly detection engine, and team coordination |
| **Aman** | `S26CSEU3518` | Edge Hardware & Firmware Lead | ~$24.50 modular non-invasive current clamp + PIR/mmWave binary occupancy + temperature sensing node architecture and deep-sleep firmware |
| **Manav** | `S26CSEU3506` | Dashboard UI & Impact Validation Lead | Interactive Block A monitoring console, human-in-the-loop remote relay approval workflow, and empirical validation of **16.4%** load reduction |
| **Keert** | `S26CSEU3536` | Campus Energy Audit & Sustainability Lead | Lecture hall and laboratory idle-waste discovery audit, UN SDG 7/9/11/13 mapping, lifecycle analysis, and **1.57-day** carbon payback validation |

---

## 2. Project Evolution Across Milestones I, II, and III

### Milestone I — Problem Identification & Project Proposal (8 Marks)
* **Core Problem Identified:** Campus buildings waste electricity not from a shortage of power, but from a lack of real-time room-level intelligence and automated demand control.
* **Four Root Causes of Hidden Waste:**
  1. **No Real-Time Visibility:** Legacy utility meters only log aggregate building consumption without room-level breakdowns.
  2. **Occupancy Mismatch:** Lights, HVAC units, and lab workstations remain energized during vacant intervals.
  3. **Peak-Load Pressure:** Uncoordinated simultaneous demand across academic blocks triggers higher tariff penalties.
  4. **Reactive Decisions:** Facility administrators see utility bills weeks after consumption occurs rather than preventing waste live.
* **Proposed Value Chain (`Sense → Learn → Optimize → Act`):**
  * Convert minute-level electrical and binary occupancy telemetry into ML baseline curves, detect sustained idle waste within **30 minutes**, and trigger safe human-approved relay cutoffs.
* **UN Sustainable Development Goals (SDG) Alignment:**
  * **SDG 7 (Affordable & Clean Energy — Primary):** Transparent, efficient campus electricity use (**16.4%** measured load reduction).
  * **SDG 9 (Industry, Innovation & Infrastructure):** Low-cost IoT edge nodes, APIs, and AI analytics retrofitted onto existing campus buildings.
  * **SDG 11 (Sustainable Cities & Communities):** Resource-efficient, resilient university campus infrastructure.
  * **SDG 13 (Climate Action):** Direct reduction in avoidable electricity consumption and Scope 2 carbon emissions.

---

### Milestone II — System Design, Prototype Development & Demonstration Reel (12 Marks)
* **Four-Layer Modular CSE Architecture:**
  1. **Layer 01 — Edge Sensing Layer (~$24.50/node):** Non-invasive split-core current clamps, temperature probes, and binary occupancy sensors on local microcontrollers—designed without cameras or personal student tracking.
  2. **Layer 02 — Data Pipeline Layer:** `REST / MQTT` ingestion API → Time-Series Database → Feature Store handling minute-level sampling, schema validation, deduplication, and rolling occupancy/power windows.
  3. **Layer 03 — AI & Analytics Layer:** Time-series load forecasting and anomaly scoring models flagging high electrical draw during zero/low occupancy within **30 minutes**.
  4. **Layer 04 — Application & Control Layer:** Interactive web console presenting room KPIs, 24-hour load profiles vs. anomaly peaks, and one-click administrator approval for safe relay cutoffs.
* **Sustainable-by-Design Engineering ("Impact Detective & Fixing the Technology"):**
  * **Edge-First Preprocessing:** Local filtering and aggregation on ~$24.50 nodes minimize network bandwidth and cloud compute overhead.
  * **Low-Power Operation:** Adaptive deep-sleep duty cycles ensure monitoring nodes add negligible standby load.
  * **Repairable Modularity:** Plug-and-play clamps and sensors enable single-component replacement instead of whole-unit e-waste.
  * **Privacy-First by Default:** Binary occupancy status and anonymous counts only—zero facial recognition or personal tracking.
* **Milestone II Deliverables Completed:** Progress documentation, architecture & design diagrams, working prototype modules, and a **90–150 second** demonstration walkthrough reel.

---

### Milestone III — Complete Implementation, Testing, Results & Final Submission (10 Marks)
* **Empirical Audit & Pilot Validation Results:**
  * **Lab 204 Anomaly Case Study:** Detected **14.2 kW** sustained HVAC + workstation draw with **0 occupancy** for **35 consecutive minutes**, triggering an automated `APPROVE REMOTE CUTOFF` recommendation.
  * **Block A Pilot Performance (18 Tracked Rooms):** Reduced daily consumption to **1,248 kWh** (**-14.8%** vs. prior-week baseline; **~218 kWh saved/day**), with **16.4% overall measured load reduction** across target rooms.
  * **Carbon Payback Period:** **1.57 days** per ~$24.50 edge node based on avoided idle electricity draw.
* **Milestone III Complete Submission Package:**
  * Full source code (`edge_node.py`, `anomaly_detector.py`, `dashboard.html`) and minute-level telemetry dataset (`campus_energy_telemetry.csv`).
  * Final Project Report PDF (`WattWise_AI_Final_Project_Report.pdf`) and Milestone 3 Final Presentation (`WattWise_AI_Milestone_3_Presentation.pdf`).
  * Demonstration video reel (90–150 seconds) and LinkedIn project showcase post mentioning the **School of CSET, Bennett University** and **Bennett University**.

---

## 3. Repository Directory Structure

```text
WattWise_AI_Complete_Project/
├── README.md                                              # Complete Milestone I–III overview & documentation
├── 01_Planning_and_Audit/
│   └── Audit_and_SDG_Summary.md                           # Field audit evidence, root causes & UN SDG 7/9/11/13 mapping
├── 02_Architecture_and_Design/
│   └── System_Architecture_and_BOM.md                     # 4-layer system design & ~$24.50 edge node Bill of Materials
├── 03_Source_Code/
│   ├── edge_node.py                                       # Edge sensing, local preprocessing & privacy-safe JSON payload
│   ├── anomaly_detector.py                                # Minute-level high-load / zero-occupancy anomaly detector
│   └── dashboard.html                                     # Interactive Block A monitoring & remote cutoff UI
├── 04_Datasets/
│   └── campus_energy_telemetry.csv                        # Minute-level kW, temperature, binary occupancy & anomaly flags
├── 05_Testing_and_Results/
│   └── Validation_and_Payback.md                          # Anomaly test logs, 16.4% load reduction & 1.57-day payback proof
└── 06_Reports_and_Presentations/
    ├── WattWise_AI_Final_Project_Report.pdf               # Complete Milestone III Final Project Report
    └── WattWise_AI_Milestone_3_Presentation.pdf           # 10-slide Milestone III Final Presentation Deck
```

---

## 4. Quick Start & Running the Code

### Prerequisites
* Python 3.8+ (uses standard library modules `csv`, `json`, `datetime` — zero external dependencies required)
* Any modern web browser (Chrome, Edge, Firefox) to preview `dashboard.html`

### Run Edge Node Telemetry Formatter
```bash
cd 03_Source_Code
python edge_node.py
```

### Run Anomaly Detection on Campus Telemetry Dataset
```bash
cd 03_Source_Code
python anomaly_detector.py
```
**Expected Output:**
* Scans `../04_Datasets/campus_energy_telemetry.csv` and flags sustained high power draw (`>= 4.5 kW`) when `occupancy == 0` for `>= 30` consecutive minutes (including the **Lab 204 14.2 kW** idle anomaly event).

### Launch Web Dashboard Prototype
Open `03_Source_Code/dashboard.html` directly in your browser to inspect live Block A KPIs (**1,248 kWh**, **-14.8%** vs. last week baseline, **3 active anomalies**) and test the human-approved remote cutoff action.

---

## 5. Conclusion & Future Work

* **Conclusion:** WattWise AI demonstrates that pairing low-cost (~$24.50/node), privacy-preserving edge sensing with minute-level time-series analytics and human-in-the-loop relay controls eliminates hidden campus energy waste while paying back its own hardware carbon footprint in **1.57 days**.
* **Future Work:**
  1. **Campus-Wide Multi-Block Rollout:** Scale deployment beyond pilot classrooms and labs to student hostels, seminar halls, and administrative blocks.
  2. **Tariff-Aware Automated Peak Shaving:** Integrate time-of-day electricity tariff schedules and automated HVAC setback policies.
  3. **Live BMS & Solar Microgrid Integration:** Synchronize room load forecasts with campus rooftop solar generation curves for optimal self-consumption.
