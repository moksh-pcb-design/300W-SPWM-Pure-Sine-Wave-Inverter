# 300W SPWM Pure Sine Wave Inverter PCB

## Project Overview

A 300W SPWM (Sinusoidal Pulse Width Modulation) Pure Sine Wave Inverter PCB designed in KiCad 10.

The PCB implementation was developed based on a reference EGS002 inverter schematic. The project involved PCB floorplanning, component placement, routing, copper pour implementation, ERC/DRC verification, BOM generation, Gerber generation, and manufacturing file preparation.

This project demonstrates practical PCB design skills for power electronics applications involving high-current routing, transformer interfacing, MOSFET power stages, and control circuitry integration.

---

## Project Specifications

| Parameter | Value |
|------------|---------|
| PCB Software | KiCad 10 |
| PCB Type | Through-Hole Power Electronics PCB |
| Layer Count | 2 Layers |
| Output Power | 300W |
| Inverter Type | SPWM Pure Sine Wave |
| Controller | EGS002 |
| Power MOSFETs | IRF3205 |
| Verification | ERC Passed, DRC Passed |
| Manufacturing Outputs | Generated |

---

## Project Purpose

The objective of this project was to implement a manufacturable PCB for a 300W SPWM Pure Sine Wave Inverter using a proven inverter architecture.

The focus was on:

- PCB layout implementation
- High-current routing
- Power stage placement
- Control circuit integration
- Manufacturing readiness
- Design verification

---

## Design Contribution

### My Contribution

The inverter architecture and schematic were based on a reference EGS002 inverter design.

My contribution included:

- PCB Floorplanning
- Component Placement
- PCB Routing
- Copper Pour Implementation
- Ground Strategy Implementation
- ERC Verification
- DRC Verification
- BOM Generation
- Gerber Generation
- Manufacturing File Preparation

---

## Inverter Architecture

```text
DC Input
    │
    ▼
Control Section (EGS002)
    │
    ▼
Gate Driver Stage
    │
    ▼
IRF3205 MOSFET Power Stage
    │
    ▼
Transformer Interface
    │
    ▼
AC Output
```

---

## Major Components

- EGS002 Controller Module
- IRF3205 MOSFETs
- Transformer Interface Connectors
- Fan Control Circuit
- Feedback Network Components
- Electrolytic Capacitors
- Resistors
- Diodes
- Terminal Blocks
- Connectors

---

## PCB Design Features

- 2-Layer PCB Layout
- High Current Routing
- Ground Copper Pour
- Power Electronics Layout Strategy
- MOSFET Power Stage Placement
- Transformer Interface Routing
- Cooling Fan Control Circuit
- Feedback Circuit Integration
- ERC Verification
- DRC Verification

---

# PCB Layout

## Top View

![Top View](FRONT_VIEW.png)

---

## Bottom View

![Bottom View](BOTTOM_VIEW.png)

---

## Complete PCB View

![Final View](FINAL_VIEW.png)

---

# 3D Visualization

## Front View 1

![3D Front View](3D_FRONT_VIEW_1.png)

---

## Front View 2

![3D Front View](3D_FRONT_VIEW_2.png)

---

## Back View

![3D Back View](3D_BACK_VIEW.png)

---

## Power Electronics Considerations

### High Current Routing

- Wide copper traces used in power paths
- Power stage routing optimized for current flow
- Transformer interface traces designed for power handling

### MOSFET Placement

- Power MOSFETs grouped together
- Layout optimized for simplified heatsink mounting
- Routing optimized to minimize unnecessary power path length

### Ground Strategy

- Ground copper pour implemented
- Signal and power return paths considered during layout

---

## Design Validation

### Electrical Rule Check (ERC)

- ERC Performed
- Schematic verification completed

### Design Rule Check (DRC)

- DRC Performed
- PCB layout verified successfully

---

## Manufacturing Outputs

Included manufacturing files:

- Gerber Package
- Drill Files
- Bill of Materials (BOM)
- KiCad Project Files
- ERC Report
- DRC Report

---

## Repository Contents

- PCB Layout Files
- Schematic Files
- Manufacturing Outputs
- Design Reports
- PCB Images
- 3D Render Images

---

## Skills Demonstrated

### PCB Design

- PCB Floorplanning
- Component Placement
- Routing Optimization
- Power Electronics PCB Layout
- Copper Pour Implementation
- Design Verification

### Manufacturing Preparation

- Gerber Generation
- BOM Generation
- Manufacturing File Preparation

### Engineering Skills

- Power Electronics PCB Design
- High Current Routing
- Power Stage Layout Planning
- Design Rule Verification

---

## Future Improvements

- Fabricated Hardware Validation
- Thermal Performance Evaluation
- Load Testing
- Design Optimization
- Future Hardware Revisions

---

## Author

**Moksh Prajapati**

Electronics Engineering Student

PCB Design | KiCad | Altium Designer | Power Electronics PCB Design
