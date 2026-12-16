# Simulation of Safety-Critical V2V Communication in VEINS

> **Award:** Winner — Best Overall in Cybersecurity, Privacy & Networked Systems (Undergraduate), University of Windsor 15th CS Demo Day (Fall 2026)  
> **Course:** COMP 4990 Project Management | **Supervisor:** Dr. Ikjot Saini | University of Windsor

## Overview
In Vehicular Ad-Hoc Network (VANET) research, continuous mixed-density traffic runs introduce confounding transmission variables that make it difficult to isolate protocol latencies from ambient network load. 

This repository contains a **decoupled, reproducible urban mobility and safety anomaly test suite** built on a sanitized digital twin of **Downtown Windsor, Ontario** (`windsor_urban.net.xml`). Each scenario models isolated physical traffic dynamics and road hazards in **SUMO 1.11.0**, providing deterministic mobility triggers for **OMNeT++** and **Veins** V2V safety message evaluation.

---

## Prerequisites & Environment Setup

To run, inspect, or regenerate the scenarios in this repository, ensure the following dependencies are installed and configured:

### 1. Operating System & Hardware
- **OS:** Linux environment (Ubuntu 20.04 / 22.04 LTS or Fedora recommended; tested on Linux)
- **Display Server:** X11 / Wayland support for rendering `sumo-gui`

### 2. Traffic & Mobility Simulation Stack
- **SUMO (Simulation of Urban MObility):** Version `1.11.0`
  - Must be added to your system `PATH` with the `SUMO_HOME` environment variable exported (e.g., `export SUMO_HOME=/usr/share/sumo`).
  - **Required SUMO Binaries & Tools:**
    - `sumo` & `sumo-gui` — Headless and graphical simulation execution
    - `netconvert` — OpenStreetMap (`.osm`) vector extraction and topological junction normalization
    - `duarouter` — Dynamic user assignment and route compilation
    - `randomTrips.py` — Vehicular and pedestrian demand generation (located under `$SUMO_HOME/tools/`)

### 3. Scripting & XML Automation
- **Python:** Python `3.8+`
  - Standard library modules: `xml.etree.ElementTree` (used for programmatic anomaly injection such as stalled-vehicle triggers in `accident.rou.xml`) and `subprocess`.

### 4. V2V Network & Middleware Stack (For Full Wireless Coupling)
- **OMNeT++:** Discrete event network simulator (`v5.6.2` or `v6.x` compatible with your Veins build)
- **Veins Framework:** Open-source vehicular network simulation framework (`v5.2`+) implementing the IEEE 802.11p / 5.9 GHz WAVE physical and MAC layers
- **TraCI (Traffic Control Interface):** `sumo-launchd.py` daemon for bidirectional TCP coupling between SUMO vehicle kinematics and OMNeT++ nodes

### Quick Environment Verification
Run the following commands in your terminal to confirm your local environment is ready:
```bash
echo $SUMO_HOME
sumo --version          # Expected: Eclipse SUMO sumo Version 1.11.0
sumo-gui --version      # Confirms GUI binary is accessible in PATH
python3 --version       # Expected: Python 3.8+
