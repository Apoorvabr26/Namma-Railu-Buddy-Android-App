# 🚂 Namma-Railu Buddy

**Your Local Train Companion** — A community-powered passenger guide for small-station travelers on Karnataka's local train network.

---

## Features

| Feature | Description |
|---|---|
| 🚉 **Station Selector** | Search 25+ Karnataka stations by name, code, or district |
| 🚂 **Train Schedules** | View trains at your selected station with timings |
| 🟡 **Coach Layout** | Visual vertical layout showing General, Ladies, Sleeper coach positions |
| 📍 **Platform Ping** | Crowdsourced real-time platform number & delay reports via Firebase |
| ⏰ **Destination Alarm** | GPS-based wake-up alarm that triggers within 5 km of your destination |

---

## Architecture

```
app/
├── model/          # Data classes: Station, Train, Coach, PlatformPing, AlarmConfig
├── data/           # Repositories: StationRepository, TrainRepository, FirebaseRepository
├── viewmodel/      # StationViewModel, AlarmViewModel
├── service/        # LocationTrackingService (foreground GPS service)
├── receiver/       # AlarmReceiver, BootReceiver
└── ui/
    ├── splash/     # SplashActivity
    ├── main/       # MainActivity + BottomNav
    ├── station/    # StationFragment + StationAdapter
    ├── trains/     # TrainsFragment + TrainAdapter + PlatformPingDialog
    ├── coach/      # CoachLayoutFragment + CoachAdapter
    └── alarm/      # AlarmFragment
```

**Tech Stack:**
- Kotlin + Android Jetpack (Navigation, ViewModel, LiveData)
- Firebase Firestore (real-time Platform Pings)
- Google Play Services Location (GPS + Geofencing)
- Material Design 3 components

---

## Setup Instructions

### 1. Firebase Setup
1. Create a project at [Firebase Console](https://console.firebase.google.com)
2. Add an Android app with package name `com.nammarailu.buddy`
3. Download `google-services.json` and replace `app/google-services.json`
4. Enable **Firestore Database** in the Firebase console
5. Deploy the security rules: `firebase deploy --only firestore:rules`

### 2. Firestore Collection Structure
```
platform_pings/
  {pingId}/
    trainNumber:    "56201"
    stationId:      "MDA"
    platformNumber: 2
    reportedBy:     "anon-abc123"
    timestamp:      Timestamp
    confirmations:  3
    isActive:       true
    delayMinutes:   0
    message:        "Train is at platform 2, front side"
```

### 3. Build & Run
```bash
./gradlew assembleDebug
```
Or open in Android Studio and run on a device/emulator (API 24+).

---

## User Flow

```
Launch App
    └── Select Station (e.g., Mandya)
            └── View Trains at Mandya
                    ├── Tap 📍 → Report Platform Number (Firebase Ping)
                    └── Tap Train → Coach Layout
                                        ├── See General/Ladies coach positions
                                        └── Set Destination Alarm
                                                └── GPS tracks location
                                                        └── Alert at 5 km radius ⏰
```

---

## Accessibility & UI Design

- **High-contrast colors**: Yellow for General coaches, Blue for Ladies, Red for Guard
- **Large text sizes**: Minimum 13sp, headers at 18–24sp
- **Emoji indicators**: Visual cues that work without color perception
- **Simple navigation**: 4-tab bottom nav, no deep hierarchies

---

## Success Criteria

- ✅ Destination Alarm triggers within 5 km radius (GPS accuracy ~10m)
- ✅ Platform Ping shows confirmation count from multiple users
- ✅ High-contrast UI readable in bright outdoor/station conditions
- ✅ Works offline for coach layout (local data), online for Platform Pings

---

## Impact

- 🚌 **Efficient Transport**: Reduces missed trains for rural-to-city workers
- 🤝 **Community Powered**: Passengers help each other with real-time updates
- 🌍 **Inclusive**: Simple UI for first-time and infrequent travelers
