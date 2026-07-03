# Patch Prioritization Engine

## Problem
Patch queues become unmanageable without a repeatable way to rank vulnerabilities by exploitability and business impact.

## Approach
The engine blends CVE severity, EPSS, asset exposure, and criticality into a single remediation score.

## Architecture
```mermaid
flowchart LR
    A[Demo data] --> B[Parser]
    B --> C[Heuristics and scoring]
    C --> D[HTML and JSON report]
    D --> E[Audit artifacts]
```

## How to Run
1. Create a virtual environment if desired.
2. Install dependencies with `pip install -r requirements.txt`.
3. Run `python app.py --html`.
4. Open the generated `output/patch-prioritization-engine-report.html` file.

## MITRE ATT&CK Mapping
T1190 (Exploit Public-Facing Application), T1210 (Exploitation of Remote Services)

## Results
The demo produces a ranked patch list that highlights externally exposed high-value systems first.

## Next Steps
Pull real CVE and EPSS feeds, integrate CMDB tags, and add patch window awareness.
