# Windows Performance 3D

Real-time, local-only Windows performance monitoring dashboard with 3D hardware visualization.

## Overview

Windows Performance 3D is a PowerShell-based Windows system monitoring dashboard designed to provide a real-time view of system performance, hardware telemetry, and resource utilization.

The dashboard runs locally on the Windows machine and does not upload monitoring data to an external service.

## Features

- Real-time CPU utilization
- RAM usage and memory pressure detection
- System drive free-space monitoring
- CPU and GPU temperature monitoring
- NVIDIA GPU utilization and VRAM telemetry
- Network download and upload activity
- Battery charge and battery health
- System uptime and process count
- Top processes by memory usage
- Startup application overview
- Live CPU, RAM, and disk activity graphs
- Temperature history
- Hardware information
- 3D hardware visualization
- Automatic troubleshooting recommendations
- Local-only monitoring

## GPU Monitoring

NVIDIA GPU telemetry is supported through NVIDIA SMI when an NVIDIA GPU and compatible NVIDIA driver are available.

NVIDIA-specific metrics such as GPU utilization, GPU temperature, and VRAM usage may not be available on systems without NVIDIA hardware.

The core Windows performance monitoring features do not require an NVIDIA GPU and can continue to operate on supported Windows laptops, desktops, and workstations.

## Privacy

This project is designed for local monitoring.

- No performance data is uploaded.
- No cloud service is required.
- No account or API key is required.
- Monitoring data is collected from the local Windows system.

## Requirements

- Windows 10 or Windows 11
- PowerShell
- Web browser
- NVIDIA GPU telemetry is optional and requires a compatible NVIDIA driver and NVIDIA SMI

The dashboard is designed to work across Windows laptops, desktops, and workstations.

## How to Run

1. Download `WindowsPerformance3D_UNIVERSAL_FINAL_HARDENED.ps1` from this repository.
2. Open PowerShell.
3. Navigate to the directory containing the script.
4. Run the script.
5. The local dashboard will open in your web browser.

The PowerShell window should remain open while the dashboard is running.

The dashboard is read-only and is intended for monitoring and diagnostics.

## Dashboard

The dashboard provides a consolidated view of:

- System resources
- Hardware telemetry
- Network activity
- Battery information
- Temperature history
- Running processes
- Startup applications

## Project Status

This project is actively being tested on Windows hardware and is intended as a lightweight local monitoring and visualization tool.

## License

This project is licensed under the MIT License.
