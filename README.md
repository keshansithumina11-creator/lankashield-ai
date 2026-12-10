# LankaShield AI

**All-Island Multi-Agent Climate, Landslide & Flash-Flood Response Network for Sri Lanka**  
Built for **DevFest Sri Lanka 2026: AI Kasthiram**

## Overview
LankaShield AI is a zero-hardware, all-island civic and agricultural resilience network covering all **25 districts and 331 Divisional Secretariat (DS) divisions** of Sri Lanka. Instead of displaying passive weather numbers, the platform orchestrates four chained Google AI agents underneath a single-page web interface to verify hazards, inspect field photos, route structured emergency dispatches to local Sri Lankan authorities, and advise communities in **English, Sinhala, Singlish, and Tamil**.

## Core Google AI Agent Architecture (`Gemini 3.5 Lite`)
1. **Agent 01 (All-Island Geo & Hydro Sentinel):** Resolves any searched village, GPS coordinate, or map click across Sri Lanka to its exact locality, DS division, and responsible District Disaster Management Coordinating Unit (DDMCU), while streaming live 72-hour antecedent rainfall, root-zone soil moisture (`0-28 cm`), wind gusts, and river basin discharge.
2. **Agent 02 (Met / DMC / NBRO Grounding & Vision Verifier):** Uses **Gemini 3.5 Lite** with **Google Search Grounding** and **Multimodal Vision** to inspect user-uploaded field photos (slope cracks, turbid runoff, rising river water, or crop damage) and cross-check live Department of Meteorology, DMC, and NBRO bulletins alongside local response offices.
3. **Agent 03 (Autonomous Authority Routing Agent):** Uses **Native Gemini Function Calling** (`route_district_ddmcu_and_dmc_dispatch`, `route_nbro_landslide_unit_alert`, and `route_agrarian_and_irrigation_notice`) to generate official Situation Reports (SitReps) with one-click Call, Email, SMS, and WhatsApp relays to **DMC EOC (`117`)**, the district **DDMCU**, **NBRO (`011-2588946`)**, and **Agrarian / AAIB (`1918`)**.
4. **Agent 04 (4-Language Community & Grama Niladhari Co-Pilot):** Provides real-time two-way guidance and browser voice alerts in **English**, **සිංහල (Sinhala)**, **Singlish**, and **தமிழ் (Tamil)** grounded in live local telemetry.

## External Real-Time Data & Geo APIs
- **Open-Meteo Weather Forecast API:** 72-hour cumulative precipitation, `0-7 cm` and `7-28 cm` soil moisture saturation, and 48-hour wind gust forecasts.
- **Open-Meteo Global Flood API (GloFAS):** Live river discharge (`m³/s`) compared against historical basin averages.
- **OpenStreetMap Nominatim & Esri World Topo Map:** All-island place search, reverse geocoding, and topographic rendering.

## How to Run Locally
1. Download or clone this repository.
2. Open `index.html` directly in Google Chrome or Microsoft Edge (zero build tools or backend servers required).
3. Enter a free **Google AI Studio API key** in the top bar, search any village or click anywhere on the Sri Lanka map, optionally attach a field photo, and click **Activate AI Agents & Connect Local Authorities**.

## AI Tools Disclosure
- **Google Gemini API (`gemini-3.5-lite`)** via Google AI Studio for multimodal vision analysis, Google Search grounding, native function-calling authority dispatch, and four-language community assistance.
- **AI Coding Assistance (Gemini)** used for rapid frontend UI prototyping, API integration, and multilingual localization scaffolding.
