🛡️ SOC Dashboard – Mini SOAR Control Panel

A real-time Security Operations Center (SOC) Dashboard built to visualize, manage, and control a Mini SOAR (Security Orchestration, Automation & Response) system.

This dashboard provides:

📊 Live security statistics

🔍 Malware scanning interface

📁 Case management system

🎛️ SOAR automation control modes

📜 Complete audit trail logging

Designed as an enhanced UI layer over an existing Mini SOAR backend — with zero modification to core SOAR logic.

🚀 Quick Start Guide
1️⃣ Start the API Server
cd /home/ender/mainprojfiles/finalbuild
uvicorn api_server:app --host 0.0.0.0 --port 8080 --reload
2️⃣ Access the Dashboard

Open your browser:

http://localhost:8080
📋 Current System Status

Server Port: 8080

API Endpoints: Operational

Current Mode: AUTO

📊 Sample Runtime Stats

Active Cases: 3

Critical Threats: 0

Malware Detections: 1

Blocked IPs: 0

🎯 Quick Demo Scenarios
🧪 Scenario 1: Upload Malware Sample

Navigate to Malware Scanner (🔍)

Upload eicar.txt

View scan results

If malicious:

Case auto-created

Go to Cases View

Review the newly created case

🎛️ Scenario 2: Switch SOAR Mode

Navigate to SOAR Control (🎛️)

Select SEMI-AUTOMATIC mode

Confirm mode change

Observe header mode indicator update

Visit Approvals to see pending actions

📁 Scenario 3: Review Cases

Navigate to Cases (📁)

Click View

Review case timeline

Click Close

Check Activity Logs for closure record

🎨 Dashboard Features
📊 Overview

Real-time statistics

Recent case feed

Auto-refresh every 5 seconds

📁 Cases

Full case management

Detailed modal timeline view

Close case functionality

🔍 Malware Scanner

File upload interface

Automatic case creation on detection

🎛️ SOAR Control

Mode switching

Real-time automation control

✓ Approvals (SEMI Mode)

Analyst approval queue

Manual action confirmation

📜 Activity Logs

Complete audit trail

Event tracking

Case lifecycle visibility

🧠 SOAR Modes

🟢 AUTO

Automatically blocks critical threats

🟡 SEMI

Requires analyst approval before action

🔵 MANUAL

Observe-only mode

No automated response

🧪 API Testing Commands
Get Statistics
curl http://localhost:8080/api/stats
Get All Cases
curl http://localhost:8080/api/cases/
Get Current Mode
curl http://localhost:8080/api/control/mode
Change Mode
curl -X POST "http://localhost:8080/api/control/mode?mode=SEMI"
Upload Test File
curl -X POST http://localhost:8080/api/scan/file \
  -F "file=@eicar.txt"
📁 Project Structure
finalbuild/
├── api_server.py
├── api_cases.py
├── api_scan.py
├── api_control.py
├── api_approvals.py
├── static/
│   ├── index.html
│   ├── style.css
│   └── app.js
└── [existing SOAR backend logic]
🌟 Key Highlights

✅ Zero backend modifications
✅ Real-time UI updates
✅ Premium dark theme (glassmorphism design)
✅ Complete incident lifecycle
✅ Analyst approval workflow
✅ Full audit logging
✅ Responsive design

🔧 Troubleshooting
Port Already in Use
uvicorn api_server:app --host 0.0.0.0 --port 8888 --reload

Access at:

http://localhost:8888
OpenSearch Connection

Ensure OpenSearch is running:

Default:

https://127.0.0.1:9200

Check:

Credentials in config.py

soc-cases index exists

No Cases Showing?

Ensure OpenSearch is active

Verify index exists

Run Mini SOAR engine to generate alerts

📸 Demo Tips

Start with Overview dashboard

Upload eicar.txt for malware detection demo

Switch modes to show automation control

Open case timeline

Show Activity Logs for audit trail

🎓 Learning Value

This project demonstrates:

SOC workflow design

SOAR automation modes

Case lifecycle management

REST API integration

Malware scanning workflow

Audit logging architecture

Real-time dashboard development

📌 Project Status

🧪 Functional Prototype
🛡️ SOC Automation Interface
🚀 Expandable to Enterprise-Scale SOAR
