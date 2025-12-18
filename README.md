# Obstacle Avoidance Robot 🤖

An autonomous obstacle-avoiding robot with real-time web dashboard control, built using ESP32, ultrasonic sensors, and Firebase for IoT communication.

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

**🌐 Live Dashboard**: [obstacle-avoidance-robot.web.app](https://obstacle-avoidance-robot.web.app)

---

### Team Number: 10
### Team Name: ADSM

> This was a collaborative team project combining hardware engineering, embedded systems programming, and web development.

---

![Robot](Demos/robot1.jpeg)

## Features

### Dual Operating Modes
| Mode | Description |
|------|-------------|
| **Manual** | Real-time control via web dashboard with D-pad interface |
| **Autonomous** | Intelligent obstacle avoidance using cone-based path planning |

### Hardware Capabilities
- **Ultrasonic Sensing**: HC-SR04 sensor with 180° servo sweep for environmental scanning
- **MPU6050 IMU**: Gyroscope-based heading tracking with drift compensation
- **Dual Motor Control**: PWM speed control with differential steering
- **Encoder Feedback**: Wheel encoders for odometry and position tracking

### Web Dashboard
- Real-time telemetry display (distance, connection status, commands)
- Manual control console with keyboard and touch support
- Live steering wheel simulation
- Event logging system
- Customizable themes and accent colors
- Firebase Realtime Database integration

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    System Architecture                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐         ┌─────────────┐         ┌──────────┐ │
│   │   Web App   │◄───────►│  Firebase   │◄───────►│  ESP32   │ │
│   │  Dashboard  │  RTDB   │   Cloud     │  WiFi   │  Robot   │ │
│   └─────────────┘         └─────────────┘         └──────────┘ │
│         │                                               │       │
│         ▼                                               ▼       │
│   ┌─────────────┐                               ┌──────────────┐│
│   │  Commands   │                               │   Sensors    ││
│   │  Telemetry  │                               │   Motors     ││
│   │  Mode Ctrl  │                               │   Servo      ││
│   └─────────────┘                               └──────────────┘│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Hardware Components

| Component | Purpose |
|-----------|---------|
| ESP32 DevKit | Main microcontroller with WiFi |
| L298N Motor Driver | Dual H-bridge for motor control |
| HC-SR04 Ultrasonic | Distance measurement (2-400cm) |
| SG90 Servo | 180° sensor sweep for scanning |
| MPU6050 | 6-axis IMU for orientation |
| Wheel Encoders | Odometry and speed feedback |
| 2x DC Motors | Differential drive system |

### Pin Configuration
```cpp
// Motor Control
motorA_IN1 = 2;   motorA_IN2 = 4;
motorB_IN3 = 12;  motorB_IN4 = 14;
motorA_ENA = 16;  motorB_ENB = 27;

// Sensors
trigPin = 5;      echoPin = 34;
servoPin = 32;

// Encoders
ENCODER_LEFT = 25;  ENCODER_RIGHT = 26;
```

## Autonomous Navigation Algorithm

### Cone-Based Path Planning
The robot divides its field of view into 9 directional cones for obstacle detection:

```
        Hard-Left   Med-Left   Soft-Left   Front-Left   FRONT   Front-Right   Soft-Right   Med-Right   Hard-Right
            │          │          │           │          │          │            │            │           │
            ▼          ▼          ▼           ▼          ▼          ▼            ▼            ▼           ▼
         160-180°   140-159°   120-139°    100-119°   80-99°    60-79°       40-59°       20-39°      0-19°
```

### Scoring Weights
| Factor | Weight | Description |
|--------|--------|-------------|
| Clearance | 40% | Distance to nearest obstacle |
| Forward Bias | 30% | Preference for straight path |
| Continuity | 20% | Smooth direction changes |
| Safety | 10% | Buffer zone consideration |

### Distance Thresholds
- **Safe Distance**: 60cm - Begin scanning
- **Critical Distance**: 25cm - Emergency avoidance
- **Maximum Range**: 400cm - Sensor limit

## Web Dashboard

### Control Interface
```
┌──────────────────────────────────────┐
│        Manual Control Console        │
│                                      │
│              [ ▲ ]                   │
│         [ ◄ ] [■] [ ► ]              │
│              [ ▼ ]                   │
│                                      │
│   Arrow keys / WASD / Touch enabled  │
└──────────────────────────────────────┘
```

### Telemetry Display
- **Ultrasonic Distance**: Real-time obstacle distance
- **Connection Status**: Robot online/offline indicator
- **Last Command**: Current movement instruction
- **Motor Speed**: PWM control slider (180-255)

### Firebase Integration
```javascript
// Real-time command updates
ref(db, 'robot/command')
ref(db, 'robot/mode')
ref(db, 'robot/sensors/distance')
ref(db, 'robot/status/heartbeat')
```

## Project Structure

```
Obstacle-Avoidance-Robot/
├── Code/
│   ├── dual_mode.ino         # Main robot firmware (manual + auto)
│   ├── path_planning.ino     # Standalone path planning tests
│   └── website/
│       ├── index.html        # Dashboard layout
│       ├── styles.css        # Responsive styling
│       ├── app.js            # Control logic and Firebase
│       ├── simulation.js     # Steering wheel animation
│       ├── firebase.js       # Firebase SDK setup
│       └── firebaseConfig.js # Firebase credentials
├── Demos/
│   ├── robot1.jpeg           # Robot photos
│   └── robot2.jpeg
├── Presentation/             # Final presentation slides
├── Report/                   # Project documentation
└── README.md
```

## Setup

### Hardware Assembly
1. Connect ESP32 to L298N motor driver
2. Wire HC-SR04 ultrasonic sensor
3. Attach servo for sensor sweep
4. Connect MPU6050 via I2C (SDA=21, SCL=22)
5. Install wheel encoders

### Firmware Upload
```bash
# Install Arduino IDE with ESP32 board support
# Required libraries:
# - Firebase_ESP_Client
# - ESP32Servo
# - Adafruit_MPU6050
# - Adafruit_Sensor

# Update WiFi credentials in dual_mode.ino
const char* ssid = "your_wifi";
const char* password = "your_password";

# Upload to ESP32
```

### Web Dashboard Deployment
```bash
cd Code/website

# Install Firebase CLI
npm install -g firebase-tools

# Deploy to Firebase Hosting
firebase login
firebase init hosting
firebase deploy
```

## Usage

### Manual Mode
1. Open [obstacle-avoidance-robot.web.app](https://obstacle-avoidance-robot.web.app)
2. Ensure robot is powered and connected
3. Use D-pad buttons or keyboard (WASD / Arrow keys)
4. Adjust speed with slider

### Autonomous Mode
1. Toggle mode switch to "Auto"
2. Robot scans environment using servo sweep
3. Cone-based algorithm selects optimal path
4. Automatic obstacle avoidance engaged

## Technical Highlights

### My Contributions
- **Dashboard Development**: Built the complete web interface with real-time controls
- **Firebase Integration**: Implemented bidirectional IoT communication
- **Arduino Logic**: Developed autonomous navigation algorithms
- **Hardware Debugging**: Sensor calibration and motor tuning

### Key Technical Challenges Solved
- Gyroscope drift compensation using running average
- Stuck detection with heading change monitoring
- Non-blocking sensor updates for responsive control
- SSL error recovery for stable Firebase connection

## Team

**Team ADSM - Team 10**

This project was a collaborative effort combining:
- Hardware design and assembly
- Embedded systems programming
- Web development and UI/UX
- Cloud integration and IoT
