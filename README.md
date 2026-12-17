# Cloud-Native AI Assistant for Real-Time Fleet Anomaly and Mileage Diagnostics

Amity University Online — MCA Major Project (6-Month / 24-Week Scope)  
**Student:** Sanketkumar Shah (`A9929725000058(el)`)  
**Project Guide / Mentor:** Hareshbhai Prajapati (Founder & CEO, Chief AI Evangelist & Tech Strategist, Masterly Solutions Pvt. Ltd.)

## Architecture Overview
A 5-layer AWS cloud-native platform combining a deterministic 4-stage anomaly detection pipeline (7 integrity rules) with an Amazon Bedrock Agent (Claude 3.5 Sonnet):
1. **FuelStopGrouper (60-min window):** Collapses split refueling swipes.
2. **90-Day Baseline & Settling State Machine:** Suppresses onboarding false positives.
3. **Seven-Point MileageRule Engine (R1–R7):** Flags placeholders, far-lower/higher mismatches, backward/unchanged readings, low MPG (< 3.0), and **Rule 7 (Fuel Tank Capacity Overfill Guard)**.
4. **Rolling 3-of-5 Driver Window Manager:** Tracks repeat anomalies across vehicles.

## Project Structure
```text
fleet-ai-mileage-diagnostics-v2/
├── README.md
├── .gitignore
├── requirements.txt
├── .github/
│   └── workflows/
│       └── ci.yml
├── database/
│   └── schema.sql
├── engine/
│   ├── __init__.py
│   ├── mileage_rules.py
│   ├── simulator.py
│   └── test_pipeline.py
├── bedrock/
│   ├── openapi_schema.yaml
│   └── lambda_handler.py
├── dashboard/
│   └── app.py
└── infra/
    └── template.yaml
```

## Quick Start
```bash
pip install -r requirements.txt

# 1. Run automated unit tests
pytest -v

# 2. Run batch CSV/POS replay simulator (generates reproducible metrics)
python -m engine.simulator

# 3. Launch interactive evaluation dashboard
streamlit run dashboard/app.py
```
