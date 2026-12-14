<div align="center">

# 📱 DukaanLens

### Offline-First Camera, Indic Voice & UPI Fraud Copilot for Indian Kiranas

**Built for iQOO Builders Cup (India Edition) · Track: FinTech and Commerce**

[![Track](https://img.shields.io/badge/Track-FinTech_%26_Commerce-533AFD?style=for-the-badge)](https://iqoobuilderscup.reskilll.com/)
[![Target Device](https://img.shields.io/badge/Target-iQOO_16_Android-10B981?style=for-the-badge)](#iqoo-16-hardware--hacktracker-architecture)
[![AI Runtime](https://img.shields.io/badge/On--Device_AI-LiteRT--LM_%2B_ML_Kit-0EA5E9?style=for-the-badge)](#technical-architecture)
[![Team](https://img.shields.io/badge/Team_185JBP-Aarush_·_Nishanth_·_Vansh-061B31?style=for-the-badge)](#team-185jbp)

> **Round 1 Idea & Architecture Blueprint**  
> All prototype code will be built freshly from scratch during the official Round 2 window (Dec 16-20, 2026) and the Bengaluru Finale (Dec 26-27, 2026), using attributed open-source Android SDKs (`CameraX`, `Google ML Kit`, `LiteRT-LM / MediaPipe`, `Room SQLite`).

</div>

---

## 🎯 The Problem & Who Faces It

India's **60M+ kirana stores, local wholesalers, and street-level MSMEs** run on rapid counter transactions in Hindi, Hinglish, and regional languages. Yet two daily cash leaks hurt them at the counter:

1. **Fake / Edited UPI Screenshot Fraud:** At peak evening rush, scammers show fabricated or reused UPI success screenshots while the shopkeeper's phone has patchy 4G or delayed SMS alerts.
2. **Paper Udhaar & Supplier Bill Chaos:** Handwritten bills and verbal credit (*"Ramesh ke 450 likh do"*) take hours to reconcile at night, and cloud-only accounting apps stall in weak-signal shops or drain phone batteries.

---

## 💡 What DukaanLens Does (Phone-First Solution)

**DukaanLens** turns the **iQOO 16** into an offline-first, counter-ready financial copilot:

1. **Sub-300ms Offline Bill & UPI Receipt Scanner (`CameraX + ML Kit`):** Point the camera at a handwritten bill, supplier invoice, or customer UPI screenshot to extract amount, UTR/reference ID, timestamp, and line items completely offline.
2. **On-Device UPI Fraud Guard (`LiteRT-LM / Gemma`):** Cross-checks visual font/layout anomalies, duplicate UTR numbers in local Room SQLite history, timestamp drift, and payer-name consistency, issuing an instant red/green audio-visual verdict before goods leave the counter.
3. **Hands-Free Indic Voice Ledger (`Microphone + Hybrid ASR/SLM`):** Shopkeepers speak naturally in Hindi, Hinglish, or English (*"Sharma ji ka 450 udhaar add karo aur sham ko reminder bhejo"*) to log credit, reconcile cash vs UPI, and open a pre-filled WhatsApp payment nudge.
4. **Thermal & Battery-Aware Edge-Cloud Governor (`PowerManager + BatteryManager`):** Dynamically scales CameraX analysis FPS (`5-15 FPS`) and routes simple extraction to on-device LiteRT-LM when cool/offline while offloading heavy weekly GST/margin summaries to cloud LLM only when online and thermally safe.

---

## 🏗️ Technical Architecture

### 1. End-to-End Mobile-First Pipeline

```mermaid
flowchart TB
    subgraph Sensors["iQOO 16 Hardware Inputs"]
        CAM["CameraX Live Stream<br/>(Smart-Skip 5-15 FPS)"]
        MIC["Microphone<br/>(Hindi · Hinglish · English)"]
        TH["PowerManager Thermal API<br/>+ BatteryManager"]
    end

    subgraph Edge["On-Device AI Engine (Zero Cloud Required)"]
        OCR["Google ML Kit<br/>On-Device Text / Script OCR"]
        FRAUD["UPI Tamper & Duplicate UTR<br/>Anomaly Checker"]
        SLM["LiteRT-LM / MediaPipe<br/>Quantized Local SLM"]
    end

    subgraph Router["Thermal & Connectivity Governor"]
        GOV{"Offline or<br/>Cool Thermal State?"}
        CLOUD["Cloud LLM Burst<br/>(Weekly GST & Margin Forecast)"]
    end

    subgraph Data["Local-First Ledger & Actions"]
        ROOM[("Room SQLite<br/>Bills · Udhaar · UTR History")]
        HUD["Live Telemetry HUD<br/>(FPS · Thermal · Latency · Battery)"]
        WA["1-Tap WhatsApp<br/>Payment Reminder Intent"]
    end

    CAM --> OCR --> FRAUD --> SLM
    MIC --> SLM
    TH --> GOV
    SLM --> GOV
    GOV -->|"On-Device Fast Path"| ROOM
    GOV -->|"Online + Heavy Analytics"| CLOUD --> ROOM
    ROOM --> WA
    TH --> HUD
```

### 2. Thermal & Battery-Aware State Machine (HackTracker-Ready)

```mermaid
stateDiagram-v2
    [*] --> Optimal
    Optimal --> Optimal: THERMAL_STATUS_NONE & Battery > 25% (15 FPS OCR + On-Device SLM)
    Optimal --> Balanced: THERMAL_STATUS_LIGHT / MODERATE (5 FPS Smart-Skip + Compact Context)
    Balanced --> Optimal: Device cools down
    Balanced --> PowerSave: THERMAL_STATUS_SEVERE or Battery < 15% (Tap-to-Scan Only)
    PowerSave --> Balanced: Cooled or charging
```

---

## 📱 iQOO 16 Hardware & HackTracker Alignment

| Scoring Dimension | How DukaanLens Maximizes Phone Performance |
| :--- | :--- |
| **Camera + Vision** | `CameraX` `ImageAnalysis` with adaptive frame-dropping (`ImageProxy.close()` discipline) and offline `ML Kit` OCR. |
| **Voice + Indic UX** | Local-first voice capture for Hindi/Hinglish/English counter commands with immediate spoken confirmation. |
| **On-Device AI** | Quantized local inference via `LiteRT-LM` / `MediaPipe Tasks` for private, zero-latency bill parsing and UTR validation. |
| **Thermal & Battery Efficiency** | Live `PowerManager.OnThermalStatusChangedListener` + `BatteryManager` governor prevents thermal throttling and keeps UI locked at smooth 60 FPS. |
| **Live Telemetry HUD** | Built-in toggleable overlay exposing real-time inference latency (ms), FPS, thermal state, and edge-vs-cloud route for transparent verification. |

---

## 💰 Business Viability & India Scale

- **Target Market:** 60M+ Indian kirana stores, pharmacies, hardware shops, and small wholesalers transacting via UPI + informal credit.
- **Monetization:**
  - **Free Tier:** Unlimited offline bill scanning, voice udhaar ledger, and duplicate-UTR fraud alerts.
  - **Pro MSME Tier (INR 99/month):** Automated GST filing exports, multi-staff counter sync, supplier credit-score reports, and bulk WhatsApp collection reminders.
  - **B2B Embedded Lending:** Verified cash-flow + supplier-invoice history unlocks instant working-capital credit lines with NBFC partners.

---

## 🗓️ Round 2 Build Plan (Dec 16-20, 2026)

| Member | Ownership | Deliverable |
| :--- | :--- | :--- |
| **Aarush Bharti (Lead)** | On-Device `LiteRT-LM` parser, UPI Fraud/UTR anomaly engine, Indic voice intent pipeline | Hybrid Edge-Cloud AI core + unit tests |
| **Nishanth Selvaraju** | `CameraX` + `ML Kit` OCR analyzer, `PowerManager` thermal & battery governor, Live HUD | Sub-300ms offline scanner + telemetry HUD |
| **Vansh Parmar** | Jetpack Compose Material 3 UI, `Room` SQLite offline ledger, WhatsApp nudge intent | Clean 60 FPS Android APK + demo walkthrough |

---

## 👥 Team `185JBP`

- **Aarush Bharti** (Team Lead) · IIIT Bhopal · [GitHub](https://github.com/Aarush-bigO) · [LinkedIn](https://www.linkedin.com/in/aarush-bharti-667a43324/)
- **Nishanth Selvaraju**
- **Vansh Parmar**

---

## 📄 License

MIT License (open-source attribution for official Android, CameraX, ML Kit, and Google AI Edge / LiteRT-LM SDKs).
