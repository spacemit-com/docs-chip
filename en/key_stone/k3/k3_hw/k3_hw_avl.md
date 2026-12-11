sidebar_position: 3

# K3 Hardware AVL

## Version History

| Version | Date | Notes |
| --- | --- | --- |
| V1.1 | 2026.12.11 | 1. Removed RS4G32LO5D8FDB-31BT: original batch EOL'd and new batch is incompatible;<br>2. Regular component updates with application restriction notes added |
| V1.0 | 2026.07.16 | First Release |

## Overview

### Purpose

This document is the Approved Vendor List (AVL) of key components for K3 series products. It lists the components and vendors that have passed compatibility verification on the K3 platform, serving as a selection reference for R&D, procurement and manufacturing teams.

### Scope

This document applies to product design and manufacturing based on the SpacemiT K3 RISC-V AI CPU.

## Approved Vendor List

| Category | Number | Model | Capacity (GB) | Chip Surface Temp (℃) | Manufacturer | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| **LPDDR5** | 1 | RS1G32LO5D2FDB-31BT | 4 | -25~85 | Rayson | |
| | 2 | RS2G32LO5D4FDB-31BT | 8 | -25~85 | Rayson | |
| | 3 | CXDD5DCBM-MC-M | 4 | -25~85 | CXMT | Merged power, ripple@Vpp≤60mV |
| | 4 | CXDD6DCBM-MC-M | 8 | -25~85 | CXMT | Merged power, ripple@Vpp≤60mV |
| **LPDDR4X** | — | — | — | — | — | — |
| **UFS** | 1 | YMUS8B5TH1A1C1 | 128 | -25~85 | YMTC | |
| | 2 | KLUCG2U1DC-B0F1 | 128 | -25~85 | Samsung | |
| | 3 | BWU2AZ116F128G | 128 | -25~85 | Biwin | |
| **eMMC** | 1 | EMMC16G-MW28-GA01 | 16 | -25~85 | Kingston | |

> **Note:** The temperature range refers to the chip surface operating temperature; thermal design should be evaluated against the specific product solution.

## Usage & Disclaimer

- All listed models have passed compatibility verification on the K3 platform and can be selected directly.
- For models with notes (e.g., "Merged power"), the application restrictions in the notes must be satisfied.
- For models not in this list, please contact the hardware team for compatibility evaluation before use.
- This list is updated as verification progresses; please refer to the latest version.
