# Architecture — Windows Performance 3D

A concise, high-level architecture designed so anyone can understand how the tool works.

## Summary
This tool is a single PowerShell script that runs locally on a Windows machine, starts a small HTTP server, collects system telemetry from Windows APIs (and optionally nvidia-smi), and serves an interactive HTML/JS dashboard in the user's browser that polls a local /api endpoint for live telemetry.

## Components
- PowerShell script (WindowsPerformance3D_UNIVERSAL_FINAL_HARDENED.ps1)
  - Http server (System.Net.HttpListener)
  - Telemetry collectors (CIM/WMI, Get-Counter, Get-Process, powercfg)
  - Optional: nvidia-smi integration for NVIDIA telemetry
  - Exposes a JSON API at /api
- Browser UI (embedded HTML/CSS/JS inside the script)
  - Polls /api every ~2s
  - Renders charts, 3D hardware map, KPI cards
  - Performs simple diagnostics and scoring

## High-level data flow
1. Script starts on the Windows host and opens http://localhost:<port>/ in the default browser.
2. The HttpListener accepts requests:
   - GET /          -> serves the dashboard HTML (embedded in the script)
   - GET /api       -> runs Get-PerfData, returns a JSON snapshot of telemetry
3. Get-PerfData orchestrates collectors (Get-GpuInfo, Get-CpuTemperature, Get-NetworkInfo, Get-BatteryInfo, Get-StartupInfo, etc.) and assembles a JSON object.
4. The browser UI polls /api every ~2 seconds, updates charts and KPIs, and stores short history for graphs.
5. Optional path: when an NVIDIA GPU is present and nvidia-smi is available, the script calls nvidia-smi to get detailed GPU telemetry.

## Diagram
A simple diagram is included in docs/architecture.svg (visual box-and-arrow showing script, collectors, HttpListener, and browser client).

## Why this document first?
Creating ARCHITECTURE.md (plus a small diagram) gives a clear, reviewable description of the current design without changing code. It helps maintainers and contributors understand the system and decide whether a code refactor (extracting UI, splitting collectors, adding tests) is valuable.

## How to run (short)
1. Open PowerShell on Windows 10/11 (PowerShell 5.1+ or PowerShell 7+ on Windows).
2. From the folder with the script, run:

```powershell
PowerShell -ExecutionPolicy Bypass -File .\WindowsPerformance3D_UNIVERSAL_FINAL_HARDENED.ps1
```

3. The script opens your browser to http://localhost:<port>/ and begins updating every ~2s.

## Next steps (pick one)
- I can create a small PR that extracts the embedded HTML into ui/index.html and ui/app.js and moves collectors into modules/collectors.ps1 (best for long-term maintainability).
- Or I can create an architecture diagram in PNG/SVG (done here) and leave the code unchanged.

