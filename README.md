# Golden-Hour-Emergency-Response-System
An intelligent crash detection and emergency response system featuring ESP32 simulation, CSV-based sensor replay, automatic accident detection, GPS-based SOS alerts, false-alarm cancellation, ambulance and hospital selection, offline alert recovery, and green corridor visualization. Developed for Road Safety Hackathon 2027.
# Golden Hour
## Intelligent Crash Detection & Emergency Response System

**Road Safety Hackathon 2027**  
**Theme 3: Emergency Care that Saves Crash Victims**

## 1. Problem Definition

Victims of serious road accidents may be unable to communicate their location or independently request emergency assistance. Delays in accident identification, location reporting and emergency response coordination can affect access to time-sensitive medical care during the Golden Hour.

Golden Hour aims to address these challenges through an automated crash detection and emergency response coordination system.

## 2. Solution Overview

Golden Hour integrates embedded systems, sensor-based accident detection and an interactive software dashboard to demonstrate intelligent emergency response coordination.

The system consists of two independent simulations:

- A software-based emergency response dashboard.
- An ESP32-based virtual hardware prototype using Wokwi.

Both simulations replay a common synthetic sensor dataset and implement consistent crash detection logic.

## 3. Key Features

- Automatic accident and rollover detection
- Multi-parameter sensor analysis
- Common CSV-based sensor data replay
- Real-time sensor visualization
- 10-second false-alarm cancellation window
- GPS-based accident location reporting
- Simulated automatic SOS notifications
- Available ambulance selection
- Trauma-capable hospital selection
- Offline emergency alert queuing
- Automatic retry after network restoration
- Green corridor visualization
- Downloadable incident reports

## 4. System Architecture

```text
       Common CSV Sensor Dataset
                  |
         Sensor Data Replay
                  |
         Crash Detection Logic
                  |
          Suspected Accident?
           /              \
         No               Yes
         |                 |
      Continue         Warning and
      Monitoring       Cancellation
                           |
                   10-second Countdown
                           |
                    Simulated SOS
                           |
                  Emergency Coordination
                     /            \
              Ambulance          Hospital
              Selection          Selection
                     \            /
                  Green Corridor
                   Visualization
```

### Crash Detection Methodology

The system analyses acceleration magnitude, vehicle tilt and speed reduction to identify suspected accidents.

| Parameter | Collision | Rollover |
|---|---:|---:|
| Acceleration | ≥ 5g | ≥ 3g |
| Speed reduction | ≥ 25 km/h | ≥ 15 km/h |
| Absolute tilt | Not required | ≥ 65° |

These thresholds are illustrative and require real-world calibration before deployment.

## 5. Repository Structure

```text
Golden-Hour-Emergency-Response-System/
│
├── README.md
├── software/
│   └── Golden_Hour_Replay_Demo.html
│
├── dataset/
│   └── sensor_replay.csv
│
├── hardware/
│   ├── sketch.ino
│   └── diagram.json
│
├── documentation/
│   ├── architecture.md
│   ├── demo_instructions.md
│   ├── test_results.md
│   ├── Idea_Submission.pdf
│   └── Project_Pitch.pptx
│
├── tests/
│   └── Automated test scripts and results
│
└── screenshots/
```

## 6. Dataset

The project uses a common synthetic dataset containing 755 sensor readings sampled at 50 Hz across five scenarios.

| Scenario | Expected Outcome |
|---|---|
| Normal driving | No emergency alert |
| Pothole | No emergency alert |
| Hard braking | No emergency alert |
| Major collision | Crash detected |
| Vehicle rollover | Crash detected |

### Sensor Parameters

- Three-axis acceleration
- Three-axis angular velocity
- Vehicle tilt angle
- Vehicle speed
- GPS latitude and longitude
- Timestamp
- Scenario classification

The dataset is synthetically generated to demonstrate representative driving and accident conditions. It does not contain actual recorded crash measurements.

## 7. Setup and Execution

### Software Simulation

1. Download or clone the repository.
2. Open `software/Golden_Hour_Replay_Demo.html` in Chrome, Edge or Firefox.
3. Select a driving scenario.
4. Observe the sensor readings and detection status.
5. Select Collision or Rollover to initiate the emergency countdown.
6. Cancel the alert or allow the countdown to expire.
7. Observe the simulated ambulance and hospital selection.
8. Enable network outage simulation to test alert queuing and recovery.
9. Download the generated incident report.

No additional server, API key or software installation is required.

### Hardware Simulation Using Wokwi

1. Visit https://wokwi.com/.
2. Create a new ESP32 project.
3. Copy the contents of `hardware/sketch.ino` into the Arduino sketch editor.
4. Replace the diagram configuration with `hardware/diagram.json`.
5. Start the simulation.
6. Use the serial monitor to select a driving scenario.
7. Observe the LED indicators, buzzer, crash detection status and emergency alert output.

The ESP32 firmware uses sensor readings embedded from the common CSV dataset. The software dashboard and Wokwi simulations operate independently.

## 8. Technologies Used

- ESP32
- Arduino C++
- Wokwi
- HTML5
- CSS3
- JavaScript
- Python
- Node.js
- CSV-based sensor replay
- Rule-based crash detection
- Finite state machine
- Haversine distance algorithm
- Embedded systems and IoT

## 9. Proposed Hardware Implementation

| Component | Estimated Cost |
|---|---:|
| ESP32 microcontroller | ₹350–₹500 |
| IMU sensor | ₹100–₹180 |
| GNSS/GPS module | ₹350–₹600 |
| LTE communication module | ₹1,200–₹2,500 |
| Buzzer, LEDs and push button | ₹100 |
| Protected power supply and enclosure | ₹300–₹500 |
| **Total Estimated Cost** | **₹2,400–₹4,380** |

These are indicative bench prototype costs, excluding installation, cellular connectivity, automotive-grade component upgrades and safety validation.

## 10. Test Results

| Test Category | Result |
|---|---|
| Core automated software tests | 19/19 passed |
| Mock interface tests | 6/6 passed |
| Desktop firmware mock testing | Passed |
| JavaScript and portable C++ consistency | Matched across 755 readings |
| Actual browser verification | Pending |
| Online Wokwi verification | Pending |
| Physical hardware testing | Future implementation |

### Scenario Results

| Scenario | Detection Result |
|---|---|
| Normal driving | No SOS |
| Pothole | No SOS |
| Hard braking | No SOS |
| Collision | Crash detected |
| Rollover | Crash detected |

Additional automated checks cover false-alarm cancellation, offline alert recovery, duplicate prevention, resource selection and incident generation.

The results demonstrate deterministic functionality under synthetic test conditions and do not establish real-world accident detection accuracy.

## 11. Novelty

Automatic crash notification systems already exist, including eCall. Golden Hour proposes a combined retrofit-oriented approach incorporating:

- Multiple sensor parameters for crash detection.
- False-alarm cancellation.
- Offline emergency alert recovery.
- Resource-aware ambulance and hospital selection.
- A unified emergency response workflow.
- Common sensor replay for software and embedded system validation.

The proposed design focuses on affordability, adaptability and potential deployment across mixed vehicle fleets.

## 12. Road Safety Impact

Golden Hour aims to:

- Reduce delays in reporting serious accidents.
- Improve accident location communication.
- Minimize unnecessary emergency alerts.
- Support ambulance and hospital coordination.
- Improve access to time-sensitive emergency care.

### Proposed Impact Measurement

Future controlled trials will evaluate:

- Crash detection reliability.
- Missed accident detection rate.
- False alerts per driving hour.
- Crash-to-notification delay.
- Emergency message delivery success.
- GPS location accuracy.
- Emergency resource selection suitability.

No actual reduction in fatalities or emergency response time has been measured at the current stage.

## 13. Feasibility and Scalability

The system is designed as a potential retrofit solution for:

- Two-wheelers
- Passenger vehicles
- Commercial vehicle fleets
- Public transportation
- Rural and highway transportation networks

Future adoption would require collaboration with ambulance providers, hospitals, fleet operators and road safety authorities.

The modular architecture allows the proposed system to be adapted to different vehicle types and geographical regions following appropriate validation.

## 14. Future Enhancements

- Physical ESP32 hardware implementation.
- Automotive-grade crash detection sensors.
- Real-time GPS tracking.
- Secure cellular communication.
- Persistent offline alert storage.
- Authenticated emergency service integration.
- Real-time ambulance availability.
- Hospital capacity and trauma facility updates.
- Authorised intelligent traffic signal coordination.
- Real-world data collection and algorithm calibration.
- Controlled pilot deployment.

## 15. Limitations

Golden Hour is currently a simulated proof of concept.

- Sensor readings and GPS coordinates are synthetic.
- Emergency calls, messages and dispatches are simulated.
- Hospital and ambulance information is fictional.
- Green corridor visualization does not control real traffic signals.
- The offline queue is temporary and resets when the application is restarted.
- Detection thresholds require representative real-world testing.
- Software and hardware simulations operate independently without live communication.
- Physical hardware has not yet been constructed or validated.

The prototype must not be used as an actual emergency response system.

## 16. Demo and Project Documentation

- Demo Video: [Insert Google Drive link]
- Wokwi Simulation: [Insert Wokwi project link]
- Idea Submission: Available in the documentation folder.
- Project Pitch: Available in the documentation folder.
- Technical Architecture: Available in the documentation folder.
- Test Results: Available in the documentation folder.

## 17. Team

### Varshini Arunkumar

B.Tech — Electronics and Communication Engineering  
VIT Chennai | 2026 Intake

Proposed responsibilities:

- Embedded systems and ESP32 simulation
- Sensor data analysis
- Crash detection methodology
- Technical architecture and validation

### Deepika Ravishankar

B.Tech — Electronics and Communication Engineering  
VIT Chennai | 2026 Intake

Proposed responsibilities:

- Software dashboard verification
- Emergency response workflow
- Research and documentation
- Test observations and project presentation

Individual contributions are to be confirmed before final submission.

## 18. References

- World Health Organization — Road Traffic Injuries
- Centre of Excellence for Road Safety — Road Safety Hackathon 2027
- European Commission — Interoperable EU-wide eCall System
- Wokwi — ESP32 and MPU6050 Documentation

## 19. Credits

Original project concept proposed by the team. Prototype implementation and documentation prepared with ChatGPT assistance.

Developed for **Road Safety Hackathon 2027 — Theme 3: Emergency Care that Saves Crash Victims.**

---

**Golden Hour — Every Second Matters.**
