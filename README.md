# AeroKart: Autonomous Intra-Premise Micro-Logistics Platform

## 📌 Project Overview
**AeroKart** is an innovative, autonomous drone-as-a-service (DaaS) micro-logistics platform designed to solve the "last 100 meters" delivery bottleneck inside high-density residential gated communities[cite: 5, 7]. 

Traditional delivery methods suffer from severe operational friction—human couriers face intense delays navigating apartment security checks, traveling between massive blocks, and waiting for elevators[cite: 5]. This friction degrades the strict Service Level Agreements (SLAs) of quick-commerce platforms[cite: 5]. AeroKart bypasses ground congestion entirely by executing vertical, automated, and contactless deliveries from a centralized facility gate hub directly to residents' balconies or window receptors[cite: 3, 5].

---

## 🚀 Core Value Proposition
* **SLA Protection for Partners:** Reduces internal community transfer time from a volatile 5–15 minutes down to a predictable 1–3 minutes, protecting the brand promises of quick-commerce aggregators (e.g., Swiggy, Zepto, PharmEasy)[cite: 5].
* **Hyper-Local Security & Amenity Value:** Enhances community safety by eliminating the need for external personnel to roam high-rise towers, while elevating the complex's status as a premium smart-living environment[cite: 5].
* **Simplified Regulatory Environment:** By restricting flight paths entirely within private, geo-fenced perimeters (controlled 'Green Zones'), AeroKart bypasses the expensive regulatory complexities of long-range city wide airspace[cite: 5].

---

## 🛠 Technical Architecture & Hardware Stack
The solution utilizes an intelligent hardware-software ecosystem engineered for extreme vertical precision and mechanical durability[cite: 4, 5]:

* **UAV Fleet:** Compact drones in the nano/micro category built on a lightweight carbon fiber frame optimized for payload-to-energy efficiency[cite: 5].
* **Autopilot & Flight Stack:** Customized **PX4 open-source autopilot stack** paired with an onboard companion computer for dynamic mapping and fail-safe routing[cite: 5].
* **Ground Infrastructure (The AeroDock):** A centralized, automated Hub Station acting as a battery management hub, inventory hand-off staging area, and automated storage/retrieval network[cite: 4, 5, 7].

### The Precision Landing & Environment Challenge
Standard GPS signals degrade heavily in dense high-rise clusters (urban canyon effects), and heavy building steel frames cause severe magnetic compass deflection[cite: 5]. To achieve the non-negotiable **10 cm landing precision** required for small balconies, the architecture incorporates:
1. **Sensor Fusion:** Merging barometer data with an Extended Kalman Filter (EKF)[cite: 5].
2. **Computer Vision:** Utilizing vision guidance sensors (EVS) and localized IR-LOCK beacons positioned directly on landing receptors to eliminate reliance on magnetic sensors[cite: 5].

---

## 📊 Product Operations & Demand Modeling
A rigorous data-driven feasibility analysis was conducted for a benchmark high-density urban residential complex (350 flat units)[cite: 4]:

* **The Flight Profile:** Vertical transit dominates the lifecycle over cruising range[cite: 4]. Active motor engagement per round trip ($T_{\text{flight}}$) is clocked at **4.0 minutes** (0.5m horizontal transit, 1.0m vertical ascent across 15 floors, 1.0m hover/drop interaction, and return legs)[cite: 4]. Total cycle time including ground swapping is **6.5 minutes**[cite: 4].
* **Peak Throughput Requirement:** Driven by quick-commerce clustering around meal/acute windows, the fleet manages an intense demand spike of **9.2 missions per hour per drone**[cite: 4]. 
* **Fleet Sizing & Reliability:** Operating a peak-demand viability target of 263 daily missions requires **17.5 hours of cumulative daily active flight time**[cite: 4]. To ensure continuous uptime against a conservative 25% maintenance and fatigue buffer, a physical fleet of **5 drones (4 active, 1 backup)** is deployed per cluster[cite: 4].

### 🔄 The Necessity of Automated Hot-Swapping
Typical commercial drone batteries require 60 to 180 minutes to recharge[cite: 4]. Because a single micro-mobility flight consumes a battery rapidly, manual charging would drop throughput to near-zero[cite: 4]. AeroKart introduces an **Automated Battery Hot-Swap System** at the AeroDock base station, cycling fresh power packs within **1.0 minute** to maintain an un-interrupted operational cadence[cite: 4, 5].

---

## 💼 Business Model & Go-to-Market Economics
AeroKart utilizes a **Dual-Revenue Pricing Strategy** to smooth out infrastructure depreciation and drive high investor yields[cite: 7]:

| Revenue Stream | Model Type | Pricing | Strategic Purpose |
| :--- | :--- | :--- | :--- |
| **RWA Subscription (B2A)** | Drone-as-a-Service (DaaS)[cite: 7] | ₹399/month MRR[cite: 7] | Guarantees predictable base cash flow to fully cover fixed local OpEx (facility liaisons, utilities, cloud computing)[cite: 7]. |
| **Partner Commissions (B2B)** | Pay-per-Drop Integration | ₹30 / transactional drop[cite: 7] | Charged to quick-commerce aggregators for finishing the final leg of logistics; drives scalability and net profit[cite: 5, 7]. |
| **Premium Residents (B2C)** | Convenience Upsell | Variable | Priority "QuickLift" express charges for instantaneous delivery windows[cite: 6, 7]. |

### Software & API Scale Moat
Because initial backend, app, and Flight Management System (FMS) development represent a single upfront sunk cost, subsequent horizontal deployment costs drop dramatically[cite: 7]. 
* **Complex 1 (Initial R&D Pilot CAPEX):** ₹114.4 Lakh[cite: 7]
* **Complex 2+ (Horizontal Roll-out CAPEX):** ₹71.4 Lakh (**37.5% Cost Reduction**)[cite: 7]
Scaling is executed via modular multi-complex clusters, securing long-term real estate partnerships that build a highly defensible landing-spot moat[cite: 7].

---

## 📜 Indian Regulatory Framework Compliance
The operational deployment strategy meticulously aligns with the **DGCA Drone Rules 2021**[cite: 5]:
* **Classification:** Designed inside the micro-category boundary to simplify legal exposure[cite: 5].
* **Mandated Avionics:** Built-in hardware support for real-time tracking beacons, algorithmic geo-fencing, automatic Return-to-Home (RTH) protocols, and 'No Permission – No Takeoff' (NPNT) modules[cite: 5].
* **Type Certification (TC) Pathway:** Structured across a 5-phase regulatory roadmap via the Digital Sky Platform, routing through Form D-1 filing, rigorous prototyping testing via the Quality Council of India (QCI) / Authorized Testing Entities (ATE), and concluding in full commercial authorization[cite: 5].

---
*Developed as a Capstone Project bridging deep-tech software automation, regulatory alignment, and product unit economics.*
