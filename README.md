<div align="center">

# 📱 DukaanLens

### Offline-First Camera, Indic Voice & UPI Fraud Copilot for Indian Kiranas

**Sub-300ms Offline Bill OCR · Fake UPI Screenshot Guard · Hindi/Hinglish Voice Ledger · Thermal-Aware On-Device AI**

[![Hackathon](https://img.shields.io/badge/iQOO_Builders_Cup-India_Edition_2026-533AFD?style=for-the-badge)](https://iqoobuilderscup.reskilll.com/)
[![Track](https://img.shields.io/badge/Track-FinTech_%26_Commerce-0EA5E9?style=for-the-badge)](#round-1-rubric-alignment)
[![Target Device](https://img.shields.io/badge/Target-iQOO_16_Android-10B981?style=for-the-badge)](#iqoo-16-hardware--hacktracker-alignment)
[![AI Runtime](https://img.shields.io/badge/On--Device_AI-LiteRT--LM_%2B_ML_Kit-F59E0B?style=for-the-badge)](#technical-architecture)
[![Camera](https://img.shields.io/badge/Vision-CameraX_Smart--Skip-6366F1?style=for-the-badge)](#technical-architecture)
[![Storage](https://img.shields.io/badge/Offline_DB-Room_SQLite-061B31?style=for-the-badge)](#technical-architecture)
[![Team](https://img.shields.io/badge/Team_185JBP-Aarush_·_Nishanth_·_Vansh-181717?style=for-the-badge)](#team-185jbp)
[![License](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](LICENSE)

<br />

> **Round 1 Idea & Architecture Blueprint (Team `185JBP`)**  
> All prototype code will be written freshly from scratch during the official Round 2 window (Dec 16-20, 2026) and the Bengaluru Grand Finale (Dec 26-27, 2026), using attributed open-source Android SDKs (`CameraX`, `Google ML Kit`, `LiteRT-LM / MediaPipe`, `Room SQLite`, `PowerManager`).

<br />

<img src="docs/visuals/01-hero-showcase.jpg" alt="DukaanLens Flagship Android Concept Showcase" width="100%" />

</div>

---

## 🎯 The Problem & Who Faces It

India's **60M+ kirana stores, pharmacies, local wholesalers, and street-level MSMEs** run on rapid counter transactions in Hindi, Hinglish, and regional languages. Every evening rush hour, shopkeepers face three expensive, unsolved phone-level problems:

1. **Fake & Reused UPI Screenshot Fraud:** Scammers show tampered or recycled UPI "Payment Successful" screenshots during busy hours while the shopkeeper's phone has patchy 4G or delayed bank SMS alerts.
2. **Handwritten Bill & Paper Udhaar Chaos:** Verbal credit (*"Ramesh ke 450 likh de"*) and kachcha paper supplier invoices take 1-2 hours to reconcile every night, leading to forgotten credit and cash leaks.
3. **Cloud-Only Apps Fail at the Counter:** Existing accounting apps require stable internet for OCR/AI, stall on congested mobile networks, and run unthrottled camera loops that overheat phones and drain battery.

---

## 📱 Product Concept & 3-Screen Mobile Storyboard

<div align="center">
  <img src="docs/visuals/02-ui-storyboard.jpg" alt="DukaanLens 3-Screen Mobile UI Storyboard" width="100%" />
  <p><sub><b>Left:</b> Offline UPI Fraud Guard flagging tampered/duplicate UTR screenshots before goods leave the counter · <b>Center:</b> Hands-free Hindi/Hinglish Voice Ledger with 1-tap WhatsApp reminders · <b>Right:</b> Live Hardware Telemetry HUD exposing Thermal State, FPS, Latency, and Edge-vs-Cloud routing.</sub></p>
</div>

---

## ✅ Round 1 Rubric Alignment (`100/100 Target`)

| Criterion (25 pts each) | How DukaanLens Wins |
| :--- | :--- |
| **Innovation (25)** | Combines **offline duplicate-UTR & visual tamper detection** with a **thermal/battery-aware Edge-Cloud AI governor** built specifically for Indian counter commerce. |
| **Mobile Relevance (25)** | Impossible without the smartphone: uses **CameraX** live viewfinder, **Microphone** for Indic voice, **On-Device ML Kit + LiteRT-LM** for zero-network operation, and **PowerManager + BatteryManager** sensors. |
| **Feasibility (25)** | Built cleanly on battle-tested official Android SDKs (`CameraX`, `ML Kit`, `LiteRT-LM / MediaPipe`, `Room SQLite`, `Jetpack Compose`) with clear 3-member ownership for Round 2 (Dec 16-20). |
| **Real-World Impact (25)** | Directly protects daily cash flow for **60M+ Indian kiranas and MSMEs** transacting in UPI + informal credit, working reliably even in zero-signal rural and basement shops. |

---

## 🏗️ Technical Architecture

### 1. End-to-End Phone-Native Pipeline

```mermaid
flowchart TB
    subgraph Hardware["iQOO 16 Hardware Layer"]
        CAM["CameraX Live Stream<br/>(Smart-Skip 5-15 FPS)"]
        MIC["Microphone<br/>(Hindi · Hinglish · English)"]
        SENS["PowerManager Thermal API<br/>+ BatteryManager"]
    end

    subgraph EdgeAI["On-Device AI Engine (Works 100% Offline)"]
        OCR["Google ML Kit<br/>On-Device Text / Script OCR"]
        FRAUD["UPI Tamper & Duplicate UTR<br/>Anomaly Checker"]
        SLM["LiteRT-LM / MediaPipe<br/>Quantized Local SLM"]
    end

    subgraph Governor["Thermal & Connectivity Router"]
        GOV{"Offline or<br/>Cool Thermal State?"}
        CLOUD["Cloud LLM Burst<br/>(Weekly GST & Margin Forecast)"]
    end

    subgraph LocalData["Offline-First Ledger & Counter Actions"]
        ROOM[("Room SQLite<br/>Bills · Udhaar · UTR History")]
        HUD["Live Telemetry HUD<br/>(FPS · Thermal · Latency · Battery)"]
        WA["1-Tap WhatsApp<br/>Payment Reminder Intent"]
    end

    CAM --> OCR --> FRAUD --> SLM
    MIC --> SLM
    SENS --> GOV
    SLM --> GOV
    GOV -->|"On-Device Fast Path (<300ms)"| ROOM
    GOV -->|"Online + Heavy Analytics"| CLOUD --> ROOM
    ROOM --> WA
    SENS --> HUD
```

### 2. Counter Flow: Catching a Fake UPI Screenshot in `<300ms`

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Counter Customer
    participant Cam as CameraX + ML Kit OCR
    participant Guard as On-Device UPI Fraud Guard
    participant DB as Room SQLite (UTR History)
    participant UI as Shopkeeper HUD + Audio

    Customer->>Cam: Shows UPI "Payment Successful" screenshot
    Cam->>Guard: Extracted amount, UTR ID, timestamp, layout boxes (<180ms offline)
    Guard->>DB: Query local UTR hash index
    DB-->>Guard: Match found (UTR reused from yesterday) or timestamp/font drift
    Guard-->>UI: Instant Red Alert ("TAMPERED / DUPLICATE UTR") + Spoken Hindi warning
    UI-->>Customer: Shopkeeper holds goods and requests live verification
```

### 3. Thermal & Battery Governor State Machine (HackTracker-Ready)

```mermaid
stateDiagram-v2
    [*] --> Optimal
    Optimal --> Optimal: THERMAL_STATUS_NONE & Battery > 25% (15 FPS OCR + On-Device SLM)
    Optimal --> Balanced: THERMAL_STATUS_LIGHT / MODERATE (5 FPS Smart-Skip + Compact Context)
    Balanced --> Optimal: Device cools down
    Balanced --> PowerSave: THERMAL_STATUS_SEVERE or Battery < 15% (Tap-to-Scan Only)
    PowerSave --> Balanced: Device cooled or charging
```

---

## ⚡ iQOO 16 Hardware & HackTracker Alignment

| Hardware / Telemetry Metric | Engineering Strategy in DukaanLens |
| :--- | :--- |
| **Camera + Vision** | `CameraX` `ImageAnalysis` with adaptive timestamp frame-dropping (`ImageProxy.close()` discipline) and offline `ML Kit` OCR. |
| **On-Device AI** | Quantized local inference via `LiteRT-LM` / `MediaPipe Tasks` for private, zero-latency bill structuring and UPI anomaly validation. |
| **Voice + Indic UX** | Hands-free Hindi, Hinglish, and English voice commands for counter-speed udhaar logging and instant spoken confirmation. |
| **Thermal & Battery Efficiency** | `PowerManager.OnThermalStatusChangedListener` + `BatteryManager` governor prevents OS thermal throttling and sustains smooth **60 FPS** UI. |
| **Transparent Telemetry HUD** | Toggleable debug HUD showing live inference latency (ms), FPS, thermal status, battery %, and Edge-vs-Cloud route for judges and HackTracker verification. |

---

## 💰 Business Viability & India Scale

- **Addressable Market:** 60M+ Indian kirana stores, pharmacies, hardware shops, and local wholesalers transacting daily via UPI and informal udhaar.
- **Monetization Model:**
  - **Free Forever (Counter Core):** Unlimited offline bill OCR, Hindi/Hinglish voice udhaar ledger, and duplicate-UTR fraud alerts.
  - **Pro MSME Plan (INR 99/month):** Automated GST export packs, multi-counter staff sync, supplier margin tracking, and scheduled WhatsApp payment nudges.
  - **Embedded Working-Capital Credit:** Verified local bill + UPI cash-flow history unlocks instant micro-credit lines with partner NBFCs.

---

## 🗓️ Round 2 Build Plan (Dec 16-20, 2026)

| Member | Core Ownership | Round 2 Deliverable |
| :--- | :--- | :--- |
| **Aarush Bharti (Lead)** | On-Device `LiteRT-LM` bill/voice parser, UPI Fraud & duplicate-UTR engine, Edge-Cloud router | Hybrid AI core + automated unit tests |
| **Nishanth Selvaraju** | `CameraX` + `ML Kit` OCR smart-skip analyzer, `PowerManager` thermal & battery governor, Telemetry HUD | Sub-300ms offline scanner + live HUD |
| **Vansh Parmar** | Jetpack Compose Material 3 UI, `Room` SQLite offline ledger, 1-tap WhatsApp reminder intent | Smooth 60 FPS Android APK + demo video |

---

## 👥 Team `185JBP`

- **Aarush Bharti** (Team Lead) · IIIT Bhopal · [GitHub](https://github.com/Aarush-bigO) · [LinkedIn](https://www.linkedin.com/in/aarush-bharti-667a43324/) · [Email](mailto:aarushbharti2005@gmail.com)
- **Nishanth Selvaraju**
- **Vansh Parmar**

---

## 📄 License

Distributed under the **MIT License**. Open-source attribution will be included for official Android Jetpack (`CameraX`, `Room`, `Compose`), `Google ML Kit`, and `Google AI Edge` (`LiteRT-LM` / `MediaPipe`) SDKs.
