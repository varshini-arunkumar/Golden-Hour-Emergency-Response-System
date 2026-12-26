# Golden-Hour-Emergency-Response-System
An intelligent crash detection and emergency response system featuring ESP32 simulation, CSV-based sensor replay, automatic accident detection, GPS-based SOS alerts, false-alarm cancellation, ambulance and hospital selection, offline alert recovery, and green corridor visualization. Developed for Road Safety Hackathon 2027.
# Golden Hour
### Intelligent Crash Detection & Emergency Response System

**Road Safety Hackathon 2027**  
**Theme 3: Emergency Care that Saves Crash Victims**

**Project Status:** Simulated Proof of Concept

### Project Links

- [Software Dashboard Simulation](file:///C:/Users/Administrator/Desktop/Project/separate/Golden%20Hour%20_%20Emergency%20Response%20Demo.html)
- [ESP32 Wokwi Simulation](https://wokwi.com/projects/484472228902614017)
- [Sensor Dataset](dataset/sensor_replay.csv)
- [Demo Video](YOUR_GOOGLE_DRIVE_VIDEO_LINK)
- [Project Pitch](documentation/Project_Pitch.pptx)
- [Idea Submission](documentation/Idea_Submission.pdf)

## 1. Theme and Problem Definition

Victims of serious road accidents may be unable to communicate their location or independently request emergency assistance. Delays in accident identification, location reporting and emergency coordination can affect access to time-sensitive medical care.

Golden Hour aims to reduce the delay between accident occurrence and emergency responder awareness, particularly for road users in isolated and low-connectivity areas.

## 2. Solution Overview

Golden Hour is an intelligent crash detection and emergency response proof of concept combining embedded systems, sensor data analysis and an interactive software dashboard.

The project consists of two independent simulations that use a common synthetic sensor dataset:

- Software-based emergency response dashboard.
- ESP32-based virtual hardware prototype developed using Wokwi.

### Key Features

- Automatic collision and rollover detection.
- Multi-parameter sensor analysis.
- 10-second false-alarm cancellation.
- GPS-based accident location reporting.
- Simulated automatic SOS notifications.
- Ambulance and trauma-capable hospital selection.
- Offline alert queuing and retry.
- Green corridor visualization.
- Downloadable incident reports.

### Novelty

Golden Hour proposes an affordable retrofit-oriented approach that combines crash detection, false-alarm cancellation, offline alert recovery and resource-aware emergency coordination within a unified workflow.

## 3. System Architecture and Methodology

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
      Continue        10-second
      Monitoring      Cancellation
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

### Detection Logic

The system uses a multi-parameter detection algorithm
combining resultant acceleration, vehicle tilt and
speed reduction to identify suspected accidents.

#### Programmed Thresholds

| Parameter | Collision | Rollover |
|---|---:|---:|
| Acceleration magnitude | ≥ 5g | ≥ 3g |
| Speed reduction | ≥ 25 km/h | ≥ 15 km/h |
| Absolute tilt | Not required | ≥ 65° |

All required conditions within a detection rule must
be satisfied simultaneously to trigger an alert.

#### Sensor Dataset Analysis

The following values were calculated from the 755
synthetic sensor readings used in both simulations.

| Scenario | Peak Acceleration (g) | Maximum Tilt (°) | Maximum Speed Reduction (km/h) | Detection |
|---|---:|---:|---:|---|
| Normal driving | 1.035 | 3.50 | 0 | No SOS |
| Pothole | 3.738 | 7.00 | 1.073 | No SOS |
| Hard braking | 1.320 | 5.00 | 52.688 | No SOS |
| Collision | 7.696 | 35.00 | 60.000 | Crash detected |
| Rollover | 4.259 | 82.00 | 38.000 | Crash detected |

Maximum values are calculated across each complete
scenario and may occur at different timestamps.

#### Readings at the Moment of Detection

| Parameter | Collision | Rollover |
|---|---:|---:|
| Detection timestamp | 1.140 s | 1.160 s |
| Resultant acceleration | 7.696g | 4.148g |
| Tilt angle | 25° | 82° |
| Previous peak speed | 60 km/h | 38 km/h |
| Current speed | 34.808 km/h | 22.184 km/h |
| Speed reduction | 25.192 km/h | 15.816 km/h |
| Detection status | Collision detected | Rollover detected |

#### Mathematical Model

Resultant acceleration:

a = √(ax² + ay² + az²)

Speed reduction:

Δv = Maximum recorded speed up to the current sample
     − Current speed

#### Observations

- Normal driving does not satisfy either detection rule.
- Potholes produce acceleration spikes without sufficient speed loss.
- Hard braking produces significant speed reduction without sufficient impact acceleration.
- Collision satisfies both impact and speed-loss thresholds.
- Rollover satisfies impact, tilt and speed-loss thresholds.

The results demonstrate multi-parameter accident
detection under the supplied synthetic test scenarios.

The thresholds are illustrative and require
representative real-world calibration. Detection
timestamps represent elapsed synthetic replay time,
not verified real-world detection latency.

### Technology Stack

ESP32 · Arduino C++ · Wokwi · HTML · CSS · JavaScript · Python · Node.js · CSV · Embedded Systems · IoT

## 4. Repository Structure and Execution

```text
Golden-Hour-Emergency-Response-System/
│
├── README.md
├── software/
│   └── Golden_Hour_Replay_Demo.html
├── dataset/
│   └── sensor_replay.csv
├── hardware/
│   ├── sketch.ino
│   └── diagram.json
├── documentation/
│   ├── architecture.md
│   ├── demo_instructions.md
│   ├── test_results.md
│   ├── Idea_Submission.pdf
│   └── Project_Pitch.pptx
├── tests/
└── screenshots/
```

### Software Prototype

Open `software/Golden_Hour_Replay_Demo.html` in a web browser and select a driving scenario to observe detection, cancellation and simulated emergency coordination.

No additional server, login or API key is required.

### Hardware Prototype

Access the Wokwi simulation through the project link provided above. The ESP32 firmware replays embedded sensor readings and demonstrates accident detection using LED indicators, a buzzer, a cancellation button and serial output.

Detailed instructions are available in `documentation/demo_instructions.md`.

## 5. Dataset and Hardware Components

### Dataset

The common dataset contains 755 synthetic sensor readings sampled at 50 Hz across five driving scenarios.

| Scenario | Expected Outcome |
|---|---|
| Normal driving | No SOS |
| Pothole | No SOS |
| Hard braking | No SOS |
| Collision | Crash detected |
| Rollover | Crash detected |

Sensor parameters include three-axis acceleration, angular velocity, vehicle tilt, speed, GPS coordinates and timestamps.

**Dataset:** [sensor_replay.csv](dataset/sensor_replay.csv)

### Proposed Physical Hardware

| Component | Estimated Cost |
|---|---:|
| ESP32 | ₹350–₹500 |
| IMU sensor | ₹100–₹180 |
| GNSS/GPS module | ₹350–₹600 |
| LTE communication module | ₹1,200–₹2,500 |
| Buzzer, LEDs and push button | ₹100 |
| Protected power supply and enclosure | ₹300–₹500 |
| **Total** | **₹2,400–₹4,380** |

These are indicative bench prototype costs, excluding installation, recurring connectivity and automotive safety validation.
The current proof of concept has been developed using freely accessible software and virtual hardware simulation tools, without requiring physical component procurement. The estimated hardware cost of ₹2,400–₹4,380 represents the proposed future bench prototype. The estimate excludes cellular subscription charges, installation, automotive-grade sensor upgrades and safety validation.

## 6. Results, Limitations and Road Safety Impact

### Software Validation

| Test Category | Result |
|---|---|
| Core automated software tests | 19/19 passed |
| Mock interface tests | 6/6 passed |
| Desktop firmware mock testing | Passed |
| JavaScript and portable C++ consistency | Matched across 755 readings |
| Browser verification | Pending |
| Online Wokwi verification | Pending |
| Physical hardware validation | Future implementation |

The automated tests cover crash detection, cancellation, offline alert recovery, duplicate prevention, location payloads and emergency resource selection.

### Road Safety Impact

Golden Hour aims to reduce delays in accident reporting, improve location communication and support efficient emergency response coordination.

Future controlled trials will evaluate notification delay, false-alert frequency, missed accident detection, GPS accuracy and delivery success.

### Limitations

- The dataset and GPS coordinates are synthetic.
- Emergency notifications and resource selection are simulated.
- Green corridor visualization does not control actual traffic signals.
- Software and hardware simulations operate independently.
- The offline alert queue is not persistent.
- Real-world detection accuracy and emergency response time improvements have not been established.

### Future Scope

Physical ESP32 implementation, automotive-grade sensors, live GPS, secure cellular communication, persistent alert storage, authorised emergency service integration and controlled pilot deployment.

## 7. Demonstration and Documentation

| Resource | Access |
|---|---|
| Software simulation | [Launch Dashboard](file:///C:/Users/Administrator/Desktop/Project/separate/Golden%20Hour%20_%20Emergency%20Response%20Demo.html) |
| Hardware simulation | [Open Wokwi Project](https://wokwi.com/projects/484472228902614017) |
| Sensor dataset | [View CSV](dataset/sensor_replay.csv) |
| Demo video | [Watch Demo](YOUR_GOOGLE_DRIVE_VIDEO_LINK) |
| Project pitch | [View Pitch Deck](documentation/Project_Pitch.pptx) |
| Idea submission | [View Idea PDF](documentation/Idea_Submission.pdf) |
| Technical architecture | [View Architecture](documentation/architecture.md) |
| Test results | [View Results](documentation/test_results.md) |

## 8. Team and Credits

### Team Members

| Name | Institution | Department |
|---|---|---|
| Varshini Arunkumar | VIT Chennai | ECE |
| Deepika Ravishankar | VIT Chennai | ECE |

**Batch:** 2026 Intake

### Individual Contributions

**Varshini Arunkumar:** Embedded systems, ESP32 simulation,
sensor data analysis, crash detection logic, system architecture
and technical validation.

**Deepika Ravishankar:** Software dashboard verification,
emergency response workflow, road safety research,
project documentation and presentation.

### References

- [World Health Organization — Road Traffic Injuries](https://www.who.int/news-room/fact-sheets/detail/road-traffic-injuries)
- [Road Safety Hackathon 2027](https://coers.iitm.ac.in/road-safety-hackathon-2027/)
- [European Commission — eCall](https://transport.ec.europa.eu/transport-themes/smart-mobility/road/its-directive-and-action-plan/interoperable-eu-wide-ecall_en)
- [Wokwi Documentation](https://docs.wokwi.com/)

### Acknowledgements

The project concept was developed by the team.
AI-assisted tools were used to support software
development, debugging and technical documentation.
---

**Golden Hour — Every Second Matters.**
