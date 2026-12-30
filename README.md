# CrowdSafe: Real-Time Crowd Monitoring Dashboard

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.25%2B-red.svg)](https://streamlit.io)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An AI-powered dashboard for real-time crowd detection, counting, and alerting using YOLOv8 and Streamlit.

---

## 📋 Features

* **Live Video Analysis**: Processes a video stream to detect and count people in real-time.
* **IoT Sensor Simulation**: Simulates data from entry/exit sensors for a comprehensive view.
* **Real-Time Statistics**: Displays the current crowd count, density status (Low, Moderate, High), and total people detected.
* **Incident Management**: Automatically detects high-density events and creates an incident.
* **SMS Alert System**: Instantly dispatches alerts to authorities via Twilio when a high-density incident is detected.
* **Firebase Integration**: Pushes real-time crowd data to a Firebase Realtime Database.
* **Configurable Controls**: Easily adjust detection confidence, cluster size, and alert thresholds from the sidebar.

---

## 🛠️ Technology Stack

* **Dashboard**: Streamlit
* **AI/Detection**: YOLOv8, PyTorch, OpenCV
* **Backend & Database**: Firebase Realtime Database
* **Alerting**: Twilio SMS API
* **Data Handling**: Pandas, NumPy

---

## 🚀 Getting Started

Follow these steps to set up and run the project on your local machine.

### Prerequisites

Use Git and Python 3.10–3.12. Only load model weights from sources you trust.

### Install

```sh
git clone https://github.com/akul9rev/CrowdSafe.git
cd CrowdSafe
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS and Linux. Then run the following commands.

```sh
python -m pip install -r requirements.txt
python -m pip check
python -m streamlit run app.py
```

### Optional services

The dashboard uses `local_train.mp4` by default. Set `VIDEO_PATH` to change it. Firebase and SMS are optional. Leave SMS disabled for local testing.

The scripts read environment variables. Use your hosting service's secret settings or export variables in your shell. If you prefer a local environment file, keep it outside the repository. An example with all external services disabled follows.

```env
FIREBASE_KEY_PATH=
FIREBASE_DB_URL=
CROWDSAFE_SMS_ENABLED=0
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=
AUTHORITY_NUMBERS=
CITIZEN_PHONE_NUMBERS=
```

To use that file, install `python-dotenv[cli]==1.2.2` and run `python -m dotenv -f /path/to/private.env run -- python -m streamlit run app.py`. Replace the example path with your own.

The IoT simulator requires Firebase. Set `FIREBASE_KEY_PATH` to the absolute path of a dedicated service account JSON file outside the checkout and `FIREBASE_DB_URL` to your HTTPS database URL. Use a separate test project with minimal permissions. Run `python iot_simulation.py` with those variables set. The simulator writes to the configured database.

SMS requires an explicit `CROWDSAFE_SMS_ENABLED=1` and Twilio credentials. The dashboard uses `AUTHORITY_NUMBERS` and the simulator uses `CITIZEN_PHONE_NUMBERS`. Use only consenting recipients. Messages can incur charges.

Never commit keys, private environment files or logs. Ignore rules cannot remove secrets from previous commits. Revoke any exposed credentials at the provider.

## 📊 Data Flow

The system processes data from two main sources and channels it to the dashboard and alert systems via Firebase.

```
CCTV Video → YOLOv8 → People Count → Firebase
                                        ↓
IoT Sensors → Entry/Exit Events → Firebase
                                        ↓
Firebase → Real-time Updates → Dashboard
                                        ↓
High Crowd → Alert System → Twilio SMS
```
