<div align="center">

# RayDx Frontend

**React and Tailwind CSS web client for uploading chest X-rays and reviewing real-time pneumonia detection results from RayDx.**

![React](https://img.shields.io/badge/React-19-0F172A?style=flat-square&logo=react&logoColor=61DAFB)
![React Router](https://img.shields.io/badge/Router-React_Router_7-0F172A?style=flat-square&logo=reactrouter&logoColor=CA4245)
![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
[![Backend](https://img.shields.io/badge/Backend-raydx--backend-0F172A?style=flat-square&logo=flask&logoColor=E2E8F0)](https://github.com/ysham123/raydx-backend)

[Overview](#overview) · [Routes](#routes) · [Quick start](#quick-start) · [Project structure](#project-structure) · [Backend repo](https://github.com/ysham123/raydx-backend)

</div>

---

## Overview

RayDx Frontend provides the browser interface for the [RayDx chest X-ray pneumonia detection system](https://github.com/ysham123/raydx-backend). Users can upload a chest X-ray image — or click one of four built-in sample scans (`normal1`, `normal2`, `pneumonia1`, `pneumonia2`) — submit it to the Flask inference API (`POST /predict`), and inspect the classification, confidence score, and generated radiological report.

```mermaid
flowchart LR
    U["Upload Page (/)<br/>File Picker or Sample X-Ray"] -->|"POST /predict (multipart)"| BE["raydx-backend<br/>MobileNetV2 + Report API"]
    BE -->|"JSON result"| R["Result View (/result)<br/>Prediction · Confidence · Report"]
    R --> H["Scan History (/history)"]
```

> **Note:** RayDx is an educational and research prototype, not a clinical diagnostic tool.

## Routes

| Route | Component | Purpose |
| :--- | :--- | :--- |
| `/` | `src/Upload.js` | Upload a chest X-ray or run one-click analysis on bundled Normal / Pneumonia sample images |
| `/result` | `src/Result.js` | Display the predicted class, confidence score, and AI-generated radiological summary |
| `/history` | `src/History.js` | Browse previously analyzed scans |
| `/process` | `src/Process.js` | Walkthrough of the MobileNetV2 inference and reporting pipeline |

## Quick start

### Prerequisites

- Node.js 18+ and npm
- Running instance of [`raydx-backend`](https://github.com/ysham123/raydx-backend) (the upload form defaults to the hosted endpoint in `src/Upload.js`; switch the fetch URL to `http://127.0.0.1:8000/predict` for local backend development)

### Install and run

```bash
git clone https://github.com/ysham123/raydx-frontend.git
cd raydx-frontend
npm install
npm start
```

The development server starts at `http://localhost:3000`.

### Build and test

```bash
npm test         # Run React Testing Library suite
npm run build    # Create optimized production bundle in build/
```

## Project structure

```text
raydx-frontend/
├── public/                 # Static HTML shell and icons
├── src/
│   ├── App.js              # Router layout (/, /result, /history, /process)
│   ├── Navbar.js           # Top navigation bar
│   ├── Upload.js           # File upload, sample X-rays, and POST /predict client
│   ├── Result.js           # Prediction and radiological report view
│   ├── History.js          # Past analysis records
│   ├── Process.js          # Model pipeline explainer
│   └── assets/             # Sample chest X-rays and MobileNetV2 diagram
├── package.json
└── tailwind.config.js
```
