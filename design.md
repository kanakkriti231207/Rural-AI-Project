# Technical Design Document
## AI-Powered Smart Irrigation and Soil Health Monitoring System

### 1. System Architecture Overview

#### 1.1 High-Level Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                        Cloud Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   AI/ML      │  │   Database   │  │   Web API    │     │
│  │   Engine     │  │   (TimeSeries)│  │   Gateway    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ HTTPS/MQTT
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Edge Gateway Layer                      │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Local AI Inference │ Data Aggregation │ Protocol    │  │
│  │  Rule Engine        │ Data Buffering   │ Translation │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ LoRa/Zigbee/WiFi
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Sensor & Control Layer                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Sensor Nodes │  │ Control Nodes│  │ Actuator     │     │
│  │ (Monitoring) │  │ (Processing) │  │ Nodes        │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ Physical Interface
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Physical Layer (Field)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Sensors    │  │  Irrigation  │  │    Soil      │     │
│  │              │  │  System      │  │              │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 2. Hardware Design

#### 2.1 Sensor Node Architecture

**Components:**
- Microcontroller: ESP32 or STM32 (32-bit ARM Cortex-M)
- Sensors:
  - Capacitive soil moisture sensor (e.g., DFRobot SEN0193)
  - DS18B20 waterproof temperature sensor
  - Analog pH sensor with BNC connector
  - TDS/EC sensor for nutrient measurement
- Power: 18650 Li-ion battery (3.7V, 3000mAh) + solar panel (6V, 6W)
- Communication: LoRa SX1278 module (433MHz/868MHz/915MHz)
- Enclosure: ABS weatherproof box (IP65)

**Sensor Node Circuit Design:**
```
Solar Panel (6V) ──┬──> Charge Controller (TP4056) ──> Battery (3.7V)
                   │                                        │
                   └────────────────────────────────────────┤
                                                            │
                                                            ▼
                                                    Voltage Regulator
                                                       (3.3V LDO)
                                                            │
                   ┌────────────────────────────────────────┤
                   │                                        │
                   ▼                                        ▼
            Microcontroller (ESP32)                  Sensor Array
                   │                                        │
                   │◄───────────────────────────────────────┘
                   │         (I2C/SPI/Analog)
                   │
                   ▼
            LoRa Module (SX1278)
```

**Sensor Placement Strategy:**
- Moisture sensors: 3 depths (10cm, 25cm, 40cm) per monitoring point
- Temperature sensors: Co-located with middle-depth moisture sensor
- pH/EC sensors: One per zone, at 15cm depth
- Spacing: One sensor node per 0.5-1 acre depending on soil uniformity

#### 2.2 Irrigation Control Node

**Components:**
- Main Controller: Raspberry Pi Zero 2W or ESP32
- Relay Module: 8-channel 12V relay board (10A per channel)
- Solenoid Valves: 12V DC, normally closed, 3/4" inlet
- Flow Sensors: YF-S201 Hall effect flow meter
- Pressure Sensor: 0-1.2MPa pressure transducer
- Power Supply: 12V 5A SMPS with battery backup
- Communication: LoRa + 4G LTE module (SIM7600)

**Control Node Circuit Design:**
```
Main Power (230V AC) ──> SMPS (12V 5A) ──┬──> Relay Board
                                          │
                                          ├──> Solenoid Valves
                                          │
                                          ├──> Controller (12V→5V)
                                          │
                                          └──> Battery Backup (12V 7Ah)

Controller GPIO ──> Relay Channels (1-8) ──> Solenoid Valves ──> Irrigation Zones

Flow Sensors ──> Pulse Counter (GPIO) ──> Controller
Pressure Sensor ──> ADC Input ──> Controller
```

#### 2.3 Mechanical Irrigation System Design

**Main Components:**

1. **Water Source Interface:**
   - Inlet filter (120 mesh, 1" diameter)
   - Foot valve with strainer (for well/pond sources)
   - Pressure gauge (0-4 bar)
   - Main shutoff valve (manual ball valve)

2. **Distribution Network:**
   - Main line: HDPE pipe (32mm diameter, PN 4)
   - Sub-main lines: HDPE pipe (25mm diameter)
   - Lateral lines: LDPE pipe (16mm diameter)
   - Pressure regulator: 1.5 bar output
   - Air release valves at high points

3. **Emitter System:**
   - Inline drip emitters (2 L/hr, 30cm spacing)
   - Pressure-compensating design
   - Self-flushing capability
   - Anti-siphon feature

4. **Control Manifold:**
```
Main Line (32mm)
    │
    ├──> Filter ──> Pressure Regulator ──> Flow Meter
    │                                           │
    ├───────────────────────────────────────────┤
    │                                           │
    ├──> Zone 1: Solenoid Valve ──> Lateral Lines ──> Drip Emitters
    │
    ├──> Zone 2: Solenoid Valve ──> Lateral Lines ──> Drip Emitters
    │
    ├──> Zone 3: Solenoid Valve ──> Lateral Lines ──> Drip Emitters
    │
    └──> Zone N: Solenoid Valve ──> Lateral Lines ──> Drip Emitters
```

5. **Valve Control Box:**
   - Weatherproof enclosure (300x400x150mm)
   - DIN rail mounting for electronics
   - Cable glands for wire entry
   - Ventilation with dust filter
   - Mounting bracket for pole/wall installation

### 3. Software Architecture

#### 3.1 System Components

**Edge Software Stack:**
```
┌─────────────────────────────────────────┐
│        Application Layer                │
│  - Irrigation Controller                │
│  - Local AI Inference                   │
│  - Alert Manager                        │
├─────────────────────────────────────────┤
│        Middleware Layer                 │
│  - MQTT Broker (Mosquitto)              │
│  - Time-Series DB (InfluxDB Lite)       │
│  - Rule Engine                          │
├─────────────────────────────────────────┤
│        Communication Layer              │
│  - LoRa Gateway Driver                  │
│  - 4G/WiFi Manager                      │
│  - Protocol Handlers                    │
├─────────────────────────────────────────┤
│        Operating System                 │
│  - Linux (Raspberry Pi OS) / FreeRTOS   │
└─────────────────────────────────────────┘
```

**Cloud Software Stack:**
```
┌─────────────────────────────────────────┐
│        Presentation Layer               │
│  - Web Dashboard (React)                │
│  - Mobile App (React Native)            │
│  - REST API Gateway                     │
├─────────────────────────────────────────┤
│        Application Layer                │
│  - AI/ML Service (TensorFlow)           │
│  - Analytics Engine                     │
│  - Notification Service                 │
│  - Report Generator                     │
├─────────────────────────────────────────┤
│        Data Layer                       │
│  - TimescaleDB (PostgreSQL)             │
│  - Redis Cache                          │
│  - Object Storage (S3)                  │
├─────────────────────────────────────────┤
│        Infrastructure Layer             │
│  - Container Orchestration (Docker)     │
│  - Message Queue (RabbitMQ)             │
│  - Load Balancer                        │
└─────────────────────────────────────────┘
```

#### 3.2 Data Flow Architecture

```
Sensors ──> Sensor Node MCU ──> LoRa ──> Gateway ──> Local Processing
                                                           │
                                                           ├──> Local DB
                                                           │    (Buffering)
                                                           │
                                                           ├──> Rule Engine
                                                           │    (Immediate Actions)
                                                           │
                                                           ▼
                                                    Cloud Sync (MQTT/HTTPS)
                                                           │
                                                           ▼
                                                    Cloud Platform
                                                           │
                                                           ├──> Data Storage
                                                           ├──> AI Processing
                                                           ├──> Analytics
                                                           │
                                                           ▼
                                                    User Applications
                                                    (Web/Mobile)
```

#### 3.3 AI/ML Model Architecture

**Model Pipeline:**

1. **Data Preprocessing:**
   - Outlier detection and removal
   - Missing data interpolation
   - Feature normalization
   - Time-series windowing

2. **Feature Engineering:**
   - Soil moisture trends (24h, 7d, 30d)
   - Temperature variations
   - Evapotranspiration calculation
   - Crop growth stage indicators
   - Weather forecast integration

3. **ML Models:**

   a) **Irrigation Prediction Model (LSTM):**
   ```
   Input Layer (Features: 15)
        ↓
   LSTM Layer 1 (64 units)
        ↓
   Dropout (0.2)
        ↓
   LSTM Layer 2 (32 units)
        ↓
   Dense Layer (16 units, ReLU)
        ↓
   Output Layer (3 units: duration, timing, volume)
   ```

   b) **Soil Health Classification (Random Forest):**
   - Input: pH, EC, moisture, temperature, historical yield
   - Output: Health score (0-100) + recommendations

   c) **Anomaly Detection (Autoencoder):**
   - Detects sensor failures
   - Identifies unusual soil patterns
   - Alerts for pest/disease risk

4. **Model Deployment:**
   - Edge: TensorFlow Lite models for real-time inference
   - Cloud: Full models for training and complex predictions
   - Update frequency: Weekly retraining with new data

### 4. Communication Protocol Design

#### 4.1 Sensor-to-Gateway Protocol (LoRa)

**Message Format:**
```
┌──────┬──────┬──────────┬─────────┬──────────┬─────┐
│ Node │ Msg  │ Timestamp│ Sensor  │ Payload  │ CRC │
│  ID  │ Type │  (4B)    │ Count   │ (N bytes)│ (2B)│
│ (2B) │ (1B) │          │  (1B)   │          │     │
└──────┴──────┴──────────┴─────────┴──────────┴─────┘
```

**Payload Structure:**
```json
{
  "node_id": "SN001",
  "timestamp": 1708012800,
  "battery": 3.7,
  "sensors": [
    {"type": "moisture", "depth": 10, "value": 45.2},
    {"type": "moisture", "depth": 25, "value": 52.1},
    {"type": "moisture", "depth": 40, "value": 58.3},
    {"type": "temperature", "value": 24.5},
    {"type": "ph", "value": 6.8},
    {"type": "ec", "value": 1.2}
  ]
}
```

#### 4.2 Gateway-to-Cloud Protocol (MQTT)

**Topic Structure:**
```
farm/{farm_id}/zone/{zone_id}/sensor/{sensor_type}
farm/{farm_id}/zone/{zone_id}/control/{action}
farm/{farm_id}/alert/{alert_type}
farm/{farm_id}/status
```

**QoS Levels:**
- Sensor data: QoS 0 (fire and forget)
- Control commands: QoS 2 (exactly once)
- Alerts: QoS 1 (at least once)

### 5. Control Algorithm Design

#### 5.1 Irrigation Decision Logic

```python
def calculate_irrigation_need(zone_data):
    # Get current soil moisture
    current_moisture = zone_data['moisture_avg']
    
    # Get crop-specific thresholds
    crop_type = zone_data['crop_type']
    optimal_range = CROP_THRESHOLDS[crop_type]
    
    # Calculate deficit
    moisture_deficit = optimal_range['target'] - current_moisture
    
    # Factor in weather forecast
    rain_forecast = get_weather_forecast(zone_data['location'])
    if rain_forecast['probability'] > 70:
        return {'irrigate': False, 'reason': 'rain_expected'}
    
    # Factor in evapotranspiration
    et_rate = calculate_et(zone_data['temperature'], 
                           zone_data['humidity'],
                           zone_data['wind_speed'])
    
    # AI model prediction
    ai_recommendation = ml_model.predict(zone_data)
    
    # Decision logic
    if current_moisture < optimal_range['min']:
        duration = calculate_duration(moisture_deficit, 
                                     zone_data['flow_rate'],
                                     zone_data['area'])
        return {
            'irrigate': True,
            'duration': duration,
            'priority': 'high',
            'reason': 'below_threshold'
        }
    elif ai_recommendation['confidence'] > 0.8:
        return ai_recommendation
    else:
        return {'irrigate': False, 'reason': 'optimal_moisture'}
```

#### 5.2 Safety Mechanisms

1. **Over-irrigation Prevention:**
   - Maximum daily water limit per zone
   - Soil saturation detection (>90% moisture)
   - Flow rate monitoring for leak detection

2. **System Failure Handling:**
   - Automatic valve closure on pressure drop
   - Sensor redundancy (multiple readings)
   - Manual override capability
   - Watchdog timer for controller reset

3. **Power Management:**
   - Low battery mode (reduce sampling frequency)
   - Solar charging optimization
   - Graceful shutdown on critical battery

### 6. Database Schema Design

#### 6.1 Time-Series Data (InfluxDB/TimescaleDB)

```sql
-- Sensor readings table
CREATE TABLE sensor_readings (
    time TIMESTAMPTZ NOT NULL,
    node_id VARCHAR(20),
    zone_id VARCHAR(20),
    sensor_type VARCHAR(20),
    value DOUBLE PRECISION,
    unit VARCHAR(10),
    quality INTEGER  -- Data quality indicator
);

-- Create hypertable for time-series optimization
SELECT create_hypertable('sensor_readings', 'time');

-- Irrigation events table
CREATE TABLE irrigation_events (
    time TIMESTAMPTZ NOT NULL,
    zone_id VARCHAR(20),
    duration INTEGER,  -- seconds
    volume DOUBLE PRECISION,  -- liters
    trigger_type VARCHAR(20),  -- manual, auto, scheduled
    status VARCHAR(20)  -- completed, failed, interrupted
);
```

#### 6.2 Relational Data (PostgreSQL)

```sql
-- Farms table
CREATE TABLE farms (
    farm_id SERIAL PRIMARY KEY,
    user_id INTEGER,
    name VARCHAR(100),
    location GEOGRAPHY(POINT),
    area DOUBLE PRECISION,
    created_at TIMESTAMP
);

-- Zones table
CREATE TABLE zones (
    zone_id SERIAL PRIMARY KEY,
    farm_id INTEGER REFERENCES farms(farm_id),
    name VARCHAR(50),
    area DOUBLE PRECISION,
    crop_type VARCHAR(50),
    planting_date DATE,
    soil_type VARCHAR(50),
    irrigation_method VARCHAR(20)
);

-- Sensor nodes table
CREATE TABLE sensor_nodes (
    node_id VARCHAR(20) PRIMARY KEY,
    zone_id INTEGER REFERENCES zones(zone_id),
    node_type VARCHAR(20),
    installation_date DATE,
    last_calibration DATE,
    battery_level DOUBLE PRECISION,
    status VARCHAR(20)
);
```

### 7. User Interface Design

#### 7.1 Mobile App Screens

1. **Dashboard:**
   - Farm overview map with zone colors (green/yellow/red)
   - Current moisture levels per zone
   - Active irrigation status
   - Today's water usage
   - Alerts summary

2. **Zone Detail:**
   - Real-time sensor graphs (24h view)
   - Soil health score
   - Irrigation schedule
   - Manual control buttons
   - Historical trends

3. **Settings:**
   - Crop type configuration
   - Threshold adjustments
   - Notification preferences
   - Language selection

#### 7.2 Web Dashboard Features

- Multi-farm management
- Advanced analytics and reporting
- AI recommendation review
- System configuration
- User management
- Data export functionality

### 8. Deployment Architecture

#### 8.1 Field Installation Layout

```
Water Source (Well/Tank)
    │
    ├──> Main Filter & Pressure Regulator
    │
    ├──> Control Manifold (with Gateway)
    │         │
    │         ├──> Zone 1 (Solenoid + Flow Meter)
    │         ├──> Zone 2 (Solenoid + Flow Meter)
    │         └──> Zone N (Solenoid + Flow Meter)
    │
    └──> Sensor Nodes (distributed across zones)
              │
              └──> Solar panels on poles (2m height)
```

#### 8.2 Network Topology

```
                    Internet/Cloud
                          │
                    4G/WiFi Gateway
                          │
                    LoRa Gateway
                    /    |    \
                   /     |     \
            Sensor1  Sensor2  Sensor3 ... SensorN
                   \     |     /
                    \    |    /
                  Control Node
                       │
                  Valve Manifold
```

### 9. Security Design

- End-to-end encryption (TLS 1.3)
- Device authentication (X.509 certificates)
- Role-based access control (RBAC)
- Secure boot for edge devices
- Regular security updates (OTA)
- Data anonymization for analytics
- Audit logging for all control actions

### 10. Testing Strategy

- Unit testing for control algorithms
- Integration testing for sensor-gateway communication
- Field testing for mechanical reliability
- Load testing for cloud infrastructure
- Security penetration testing
- User acceptance testing with farmers
- Long-term reliability testing (6 months minimum)
