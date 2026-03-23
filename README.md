# Smart Hospital AI v2
## Hybrid Computer Vision + Check-In Queue Management

---

## Folder Structure

```
smart_hospital_ai/
├── ai/
│   └── detector.py         YOLOv8 detector (webcam / video file / mock)
├── backend/
│   └── api.py              FastAPI REST API
├── database/
│   └── models.py           SQLAlchemy: Patient, Appointment, CheckIn, QueueLog
├── logic/
│   └── queue_logic.py      Hybrid count formula + delay rules
├── notifications/
│   └── sms.py              Twilio SMS (console fallback if no credentials)
├── dashboard/
│   └── app.py              Streamlit live dashboard
├── mockvideo/
│   └── mockvideo.mp4       ← PUT YOUR TEST VIDEO HERE
│   └── README.txt          Instructions
├── mobile_app/             React Native app
├── docs/                   Academic report
├── main.py                 Integration runner
├── run.py                  Backend launcher
├── requirements.txt
├── .env                    Credentials
├── setup.bat               Windows first-time setup
└── start_all.bat           Windows one-click start
```

---

## Quick Start (Windows)

### Step 1 — Setup (run once)
```cmd
cd smart_hospital_ai
setup.bat
```

### Step 2 — Start everything
```cmd
start_all.bat
```

Open **http://localhost:8501** for the dashboard.
Open **http://localhost:8000/docs** for the API.

---

## Running Modes

### Mode 1 — Live Webcam
```cmd
call venv\Scripts\activate
python run.py                                    (Window 1 - backend)
streamlit run dashboard/app.py                   (Window 2 - dashboard)
python main.py --no-backend                      (Window 3 - detection)
```

### Mode 2 — Video File (mockvideo.mp4)
```cmd
1. Drop your video file into the  mockvideo\  folder
2. Rename it to  mockvideo.mp4
3. Run:
python main.py --video --no-backend
```

### Mode 3 — Custom Video Path
```cmd
python main.py --file "C:\Videos\waiting_room.mp4" --no-backend
```

### Mode 4 — Mock Data (no camera, no video)
```cmd
python main.py --mock --no-backend
```

---

## All Command Flags

```
python main.py                    Live webcam + start backend
python main.py --video            Use mockvideo/mockvideo.mp4
python main.py --file path.mp4    Use custom video file
python main.py --mock             Random mock data
python main.py --no-backend       Don't start backend (already running)
python main.py --force-cpu        Disable GPU
python main.py --interval 10      Push to backend every 10 seconds
```

---

## Queue Delay Rules

| Active Patients | Severity | Delay    |
|-----------------|----------|----------|
| 0 – 2           | Low      | 0 min    |
| 3 – 5           | Moderate | +15 min  |
| 6 – 8           | High     | +30 min  |
| 9+              | Critical | +45 min  |

---

## Hybrid Patient Count

Not everyone in the waiting room is a patient (companions exist).

```
Active = max(CheckedIn, round(0.4 × Detected + 0.6 × CheckedIn))
Companions = max(0, Detected − CheckedIn)
```

---

## API Endpoints

| Method | Endpoint                  | Description              |
|--------|---------------------------|--------------------------|
| POST   | /patients                 | Register patient         |
| GET    | /patients                 | List patients            |
| POST   | /appointments             | Book appointment         |
| GET    | /appointments             | List appointments        |
| GET    | /appointments/{id}/cancel | Cancel appointment       |
| POST   | /checkin                  | Patient check-in         |
| POST   | /checkout/{id}            | Patient check-out        |
| GET    | /checkins/active          | Active check-ins         |
| PUT    | /queue/update             | AI detection push        |
| GET    | /queue/status             | Current queue state      |
| GET    | /queue/history            | Historical logs          |
| GET    | /stats                    | Dashboard stats          |

---

## Twilio SMS (Optional)

Edit `.env`:
```
TWILIO_ACCOUNT_SID=ACxxxxxxxx
TWILIO_AUTH_TOKEN=your_token
TWILIO_PHONE_NUMBER=+1234567890
```
Leave blank to use console fallback (SMS prints to terminal instead).

---

## Mobile App

```cmd
cd mobile_app
npm install
npx react-native start
npx react-native run-android
```

For physical device: edit `src/services/api.js` and change `BASE_URL` to your LAN IP.
