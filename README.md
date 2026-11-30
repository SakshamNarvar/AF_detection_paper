# Detection of Undiagnosed Atrial Fibrillation
This repository contains the manuscript **“Detection of Undiagnosed Atrial Fibrillation: A Fog Computing, Blockchain, and IoT-Based Constant Monitoring System.”** The paper presents a conceptual remote-monitoring framework for detecting atrial fibrillation (AF) from wearable, single-lead ECG signals.
## Paper status
Currently submitted to the IEEE conference ICCISCS-2026, paper presentation pending.
## Overview
The proposed architecture combines wearable IoT sensors, fog-based signal processing and machine-learning inference, and cloud storage with a permissioned blockchain for integrity and access logging. The manuscript discusses CNN and random-forest approaches and reports detection accuracy above 93% and end-to-end latency below 500 ms.
These figures are claims reported in the manuscript; this repository does not include implementation code, trained models, ECG datasets, or scripts to reproduce the results.
## Architecture

![System architecture diagram](architecture.png)

## Repository contents
| File | Description |
| --- | --- |
| `main.tex` | IEEE conference-style manuscript source |
| `Image files` | Figures referenced by the manuscript |
## Build the manuscript
Install a LaTeX distribution that includes the `IEEEtran` document class, then compile from the repository root:
```sh
pdflatex main.tex
pdflatex main.tex
```
The second pass resolves cross-references. The generated `main.pdf` is not committed to this repository.
## Authors
Charu Awasthi, Aniket Misra, Saksham Narvar, Aditya Verma, Ayush Choudhary, and Devansh Kataria  
Department of Information Technology, JSS Academy of Technical Education, Noida, India
