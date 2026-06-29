# air-quality-dashboard
An end-to-end IoT tracking platform that simulates hardware air quality sensors, securely streams live data to a cloud database, and displays metrics on a real-time React web interface.

## 🛠️ Tech Stack
- **Frontend:** React.js, Tailwind CSS Engine
- **Backend/Simulation:** Python 3, Firebase Admin SDK
- **Cloud Database:** Google Firebase Firestore

## 🚀 Key Features
- **Real-Time Data Pipeline:** Telemetry packets (`CO2` in ppm, `PM2.5` in µg/m³) are pushed every 5 seconds.
- **Live Sync Updates:** Frontend dashboard utilizes event-driven snapshots to render new metrics instantly without refreshing.
