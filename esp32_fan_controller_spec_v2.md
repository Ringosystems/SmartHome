# ESP32 Fan Controller Project - Specification v2
## Thread/Matter Support with ESP32-C6

**Date:** November 30, 2025  
**Version:** 2.0  
**Hardware:** ESP32-C6-DevKitC-1-N8  
**Protocol:** Matter over Thread (with HTTP fallback during development)

---

## Executive Summary

This specification defines a smart fan controller for a Vornado fan with 5 speed settings, using an ESP32-C6 microcontroller with native Thread support. The device will integrate with Homey Pro via Matter protocol over a Thread mesh network, providing native Matter Fan Control cluster functionality.

**Key Requirement:** Native Thread/802.15.4 radio support for Thread mesh networking.

---

## Hardware Specifications

### Primary Controller: ESP32-C6-DevKitC-1-N8

**Core Specifications:**
- **CPU:** Single-core RISC-V @ 160MHz
- **RAM:** 512KB SRAM
- **Flash:** 8MB (N8 variant)
- **Wireless:** 
  - WiFi 6 (802.11ax, 2.4GHz)
  - Bluetooth 5.3 (BLE)
  - **IEEE 802.15.4 radio (Thread/Zigbee)**
- **Security:** Hardware secure boot, flash encryption, attestation support
- **USB:** USB-C native (no UART bridge required)
- **GPIO:** Compatible with relay control pins (2, 4, 5, 18, 19)
- **Price:** ~$18-25 CAD

**Why ESP32-C6:**
- Only ESP32 variant with native Thread support AND WiFi
- Official Espressif Matter SDK support
- Hardware security for Matter Device Attestation
- USB-C native for easier development
- Future-proof for Thread mesh expansion

**Rejected Alternatives:**
- ESP32-WROOM-32: No Thread support
- ESP32-S3: More powerful but no Thread radio
- ESP32-C3: No Thread support (WiFi-only Matter)
- ESP32-H2: Thread-only, no WiFi (requires border router for all connectivity)

---

## Complete Parts List (CAD Pricing)

### Core Electronics

| Component | Part Number / Description | Qty | Approx Price CAD | Source | Notes |
|-----------|-------------------------|-----|-----------------|--------|-------|
| ESP32-C6 Dev Board | ESP32-C6-DevKitC-1-N8 | 1 | $18-25 | DigiKey, Mouser, AliExpress | 8MB flash version required |
| 5-Channel Relay Module | 5V Relay Module (JQC-3FF-S-Z) | 1 | $10-16 | Amazon, AliExpress | 5V coil, 10A contacts |
| USB-C Power Supply | 5V 2A USB-C PD adapter | 1 | $8-12 | Amazon | Must support data + power |
| USB-C Cable | USB-C data cable (1-2m) | 1 | $5-10 | Amazon | For programming and power |
| Jumper Wires | Male-to-male breadboard wires (40pc) | 1 | $4-6 | Amazon | 22AWG, assorted colors |
| Solid Wire | 22AWG solid core wire (red/black) | 1 | $5-8 | Amazon, Home Depot | For relay connections |
| Heat Shrink Tubing | Assorted pack (2:1 ratio) | 1 | $3-5 | Amazon, Home Depot | 2-10mm diameter range |

**Core Electronics Subtotal:** ~$53-82 CAD

### Optional but Recommended

| Component | Description | Qty | Approx Price CAD | Notes |
|-----------|-----------|-----|-----------------|-------|
| Project Enclosure | IP40-rated plastic enclosure | 1 | $15-30 | For mounting ESP32 + relays |
| Breadboard | Full-size solderless breadboard | 1 | $5-10 | For prototyping Phase 1 |
| Soldering Kit | Solder + iron + flux | 1 | $20-40 | If not already owned |
| Multimeter | Basic digital multimeter | 1 | $15-25 | Essential for testing |
| Wire Stripper | Precision wire stripper | 1 | $10-15 | For clean connections |

**Complete Project Total:** ~$85-150 CAD

---

## GPIO Pin Assignments

### ESP32-C6 to Relay Module Mapping

```
ESP32-C6          →    5-Channel Relay Module
═══════════════════════════════════════════════
GPIO 2            →    IN1 (Speed 1 - Low)
GPIO 4            →    IN2 (Speed 2 - Medium-Low)
GPIO 5            →    IN3 (Speed 3 - Medium)
GPIO 18           →    IN4 (Speed 4 - Medium-High)
GPIO 19           →    IN5 (Speed 5 - High)
GND               →    GND (Common ground)
5V (USB)          →    VCC (Relay module power)
```

**Pin Selection Rationale:**
- All pins are standard GPIO (not strapping pins)
- No conflicts with boot mode or flash pins
- Pins support output mode with sufficient current
- Compatible with both Arduino and ESP-IDF frameworks

---

## Wiring Architecture

### Power Distribution
```
[USB-C Power Supply 5V 2A]
         │
         ├──→ [ESP32-C6 USB-C Port] → Powers ESP32
         │
         └──→ [5V Pin on ESP32] → [Relay Module VCC]
                                         │
                                         └→ Powers 5 relay coils
```

### Control Signal Flow
```
ESP32-C6 GPIO → Relay Module INx → Relay Coil Activates
                                         │
                                         ↓
                               Relay Contact Closes
                                         │
                                         ↓
                          Simulates Button Press on Vornado PCB
```

### Relay to Vornado Button Interface

For each of the 5 speed buttons:

```
[Vornado Button Pad 1] ←──┐
                           │
                    [Relay COM]
                           │
[Vornado Button Pad 2] ←──┘
                    [Relay NO]
```

**Connection Method:**
- Solder wires to relay COM and NO terminals
- Solder other ends to Vornado button contact pads
- When relay activates, it bridges the two button pads (simulating press)
- 300ms pulse duration to simulate momentary button press

---

## Network Architecture

### Thread Mesh Topology

```
[Homey Pro 2023]  ←──── Thread Border Router
      │
      │ (Thread Network)
      │
      ├──→ [ESP32-C6 Fan Controller] (Thread End Device)
      │
      └──→ [Other Thread Devices...] (Future expansion)
```

**Thread Network Details:**
- **Border Router:** Homey Pro (2023 or later) with Thread support
- **ESP32-C6 Role:** Thread End Device (always-powered, not sleepy)
- **Network Type:** Matter over Thread
- **Commissioning:** Matter QR code or pairing code

### Fallback: Matter over WiFi

If Thread network issues occur:
```
[Home WiFi Router]
      │
      ├──→ [Homey Pro] (Matter Controller)
      │
      └──→ [ESP32-C6 Fan Controller] (Matter over WiFi)
```

---

## Software Architecture

### Development Phases

#### Phase 1: HTTP Endpoint (Arduino IDE)
**Purpose:** Hardware validation and initial testing
**Framework:** Arduino Core for ESP32-C6
**Protocol:** Simple HTTP REST API
**Integration:** Homey flows with HTTP requests

**Features:**
- 5 endpoints for fan speeds (1-5)
- Status endpoint for current state
- Simple web server on port 80
- No commissioning required

**Advantages:**
- Familiar Arduino development
- Quick prototyping
- Easy debugging
- Validates relay hardware

#### Phase 2: Matter Implementation (ESP-IDF)
**Purpose:** Production deployment with native Thread
**Framework:** ESP-IDF v5.1+ with ESP-Matter SDK
**Protocol:** Matter over Thread
**Integration:** Native Homey Matter device

**Features:**
- Matter Fan Control cluster
- Thread commissioning
- Device attestation
- OTA firmware updates
- Persistent state storage

**Matter Device Type:** Fan (Device Type ID: 0x002B)

**Supported Clusters:**
- **Fan Control (0x0202):** Speed control (1-5 mapping to percentage)
- **On/Off (0x0006):** Power state (via wall relay)
- **Identify (0x0003):** Device identification
- **Descriptor (0x001D):** Device capability description

---

## Matter Fan Control Mapping

### Speed Level Translation

```
Vornado Physical Button  →  Matter Fan Speed %  →  GPIO Pin
═══════════════════════════════════════════════════════════
Button 1 (Low)           →  20%                 →  GPIO 2
Button 2 (Medium-Low)    →  40%                 →  GPIO 4
Button 3 (Medium)        →  60%                 →  GPIO 5
Button 4 (Medium-High)   →  80%                 →  GPIO 18
Button 5 (High)          →  100%                →  GPIO 19
```

**Implementation Detail:**
- Matter sends percentage (0-100%)
- ESP32 maps to nearest speed level
- Activates corresponding relay for 300ms
- Reports back actual speed percentage

---

## Development Environment Setup

### Phase 1: Arduino IDE Setup

**Requirements:**
1. Arduino IDE 2.x or VS Code with PlatformIO
2. ESP32 board support (includes C6 support in recent versions)
3. Libraries: WiFi.h, WebServer.h (built-in)

**Installation:**
```bash
# Arduino IDE
# File → Preferences → Additional Board Manager URLs:
https://espressif.github.io/arduino-esp32/package_esp32_index.json

# Then: Tools → Board → Boards Manager → Search "ESP32" → Install
```

### Phase 2: ESP-IDF + Matter SDK Setup

**Requirements:**
1. ESP-IDF v5.1 or later
2. ESP-Matter SDK
3. Python 3.8+
4. CMake, Ninja build tools

**Installation (Linux/Mac):**
```bash
# Install ESP-IDF
mkdir -p ~/esp
cd ~/esp
git clone --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
git checkout v5.1
./install.sh esp32c6

# Install ESP-Matter
cd ~/esp
git clone --recursive https://github.com/espressif/esp-matter.git
cd esp-matter
./install.sh

# Set up environment (add to ~/.bashrc or ~/.zshrc)
alias get_idf='. $HOME/esp/esp-idf/export.sh'
alias get_matter='. $HOME/esp/esp-matter/export.sh'
```

**Windows Setup:**
Use ESP-IDF Windows installer, then follow Matter SDK setup from WSL2 or Git Bash.

---

## Code Structure

### Phase 1: HTTP Implementation (Arduino)

**File: fan_controller_http.ino**
```cpp
#include <WiFi.h>
#include <WebServer.h>

// Configuration
const char* ssid = "YOUR_SSID";
const char* password = "YOUR_PASSWORD";

// GPIO Pin definitions
const int speedPins[5] = {2, 4, 5, 18, 19};
const int buttonPressDuration = 300; // milliseconds

// Web server
WebServer server(80);

// Current state
int currentSpeed = 0;

void setup() {
  Serial.begin(115200);
  
  // Initialize GPIO pins
  for (int i = 0; i < 5; i++) {
    pinMode(speedPins[i], OUTPUT);
    digitalWrite(speedPins[i], LOW);
  }
  
  // Connect to WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nConnected to WiFi");
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());
  
  // Setup HTTP endpoints
  server.on("/fan/speed", HTTP_GET, handleSpeed);
  server.on("/fan/status", HTTP_GET, handleStatus);
  server.begin();
  
  Serial.println("HTTP server started");
}

void loop() {
  server.handleClient();
}

void handleSpeed() {
  if (server.hasArg("level")) {
    int speed = server.arg("level").toInt();
    
    if (speed >= 1 && speed <= 5) {
      setSpeed(speed);
      currentSpeed = speed;
      
      String json = "{\"status\":\"ok\",\"speed\":" + String(speed) + "}";
      server.send(200, "application/json", json);
      
      Serial.print("Speed set to: ");
      Serial.println(speed);
    } else {
      server.send(400, "application/json", "{\"error\":\"speed must be 1-5\"}");
    }
  } else {
    server.send(400, "application/json", "{\"error\":\"missing level parameter\"}");
  }
}

void handleStatus() {
  String json = "{\"speed\":" + String(currentSpeed) + "}";
  server.send(200, "application/json", json);
}

void setSpeed(int speed) {
  // Activate the corresponding relay
  int pinIndex = speed - 1; // Convert 1-5 to 0-4 array index
  
  digitalWrite(speedPins[pinIndex], HIGH);
  delay(buttonPressDuration);
  digitalWrite(speedPins[pinIndex], LOW);
}
```

**Usage:**
```bash
# Set fan to speed 3
curl http://192.168.1.100/fan/speed?level=3

# Get current status
curl http://192.168.1.100/fan/status
```

### Phase 2: Matter Implementation Structure

**Project Structure:**
```
esp32_fan_matter/
├── main/
│   ├── app_main.cpp              # Application entry point
│   ├── fan_control.cpp           # Fan speed logic
│   ├── matter_fan_cluster.cpp   # Matter cluster implementation
│   └── CMakeLists.txt
├── partitions.csv                # Flash partition table
├── sdkconfig.defaults            # ESP-IDF configuration
└── CMakeLists.txt                # Top-level build config
```

**Key Matter Implementation Points:**
- Implement Matter Fan Control Cluster (0x0202)
- Handle speed percentage → button mapping
- Implement commissioning flow
- Store Thread credentials securely
- Handle network reconnection
- Implement OTA update support

---

## Testing & Validation

### Phase 1 Testing (HTTP)

**Hardware Tests:**
1. ✅ Verify each relay triggers individually
2. ✅ Confirm 300ms pulse duration
3. ✅ Test all 5 speed buttons respond correctly
4. ✅ Verify no relay cross-talk or interference
5. ✅ Check power consumption (should be <500mA total)

**Network Tests:**
1. ✅ Verify WiFi connection stability
2. ✅ Test HTTP endpoints from browser/curl
3. ✅ Confirm Homey can reach HTTP endpoints
4. ✅ Test response time (<100ms typical)

**Integration Tests:**
1. ✅ Create Homey flow to set fan speed
2. ✅ Test speed changes from Homey interface
3. ✅ Verify state consistency
4. ✅ Test rapid speed changes (no relay bounce)

### Phase 2 Testing (Matter)

**Commissioning Tests:**
1. ✅ Generate Matter QR code/pairing code
2. ✅ Commission device to Homey via Matter
3. ✅ Verify device appears in Homey device list
4. ✅ Confirm Thread network join (not WiFi fallback)

**Matter Cluster Tests:**
1. ✅ Test Fan Control cluster speed commands
2. ✅ Verify percentage → button mapping accuracy
3. ✅ Test On/Off cluster (via wall relay)
4. ✅ Confirm state reporting to Homey
5. ✅ Test rapid command sequences

**Thread Network Tests:**
1. ✅ Verify Thread connection via Homey diagnostics
2. ✅ Test range/signal strength
3. ✅ Simulate border router restart (auto-reconnect)
4. ✅ Test mesh resilience (if multiple Thread devices)

**OTA Update Tests:**
1. ✅ Build new firmware version
2. ✅ Push OTA update via Matter
3. ✅ Verify successful update and rollback capability

---

## Homey Integration

### Phase 1: HTTP Flow Integration

**Flow Example: Set Fan Speed via Virtual Device**

1. Create virtual device in Homey with slider (1-5)
2. Create flow:
   - **Trigger:** Virtual device slider changed
   - **Action:** HTTP GET request
   - **URL:** `http://[ESP32_IP]/fan/speed?level=[SLIDER_VALUE]`

**Alternative: Direct Flow Cards**
- Create 5 separate flows (one per speed)
- Each flow makes HTTP request with hardcoded speed level

### Phase 2: Native Matter Integration

**Device Discovery:**
1. Homey → Settings → Devices → Add Device
2. Select "Matter" protocol
3. Scan QR code or enter pairing code from ESP32 serial output
4. Device appears as "Fan" with native controls

**Native Features:**
- Fan speed slider (0-100%)
- On/Off toggle (controls wall relay)
- Device tile in Homey dashboard
- Automation flow cards (native Matter actions)

**Flow Example: Temperature-Based Speed**
```
WHEN: Temperature sensor > 24°C
THEN: Set fan speed to 80% (triggers speed 4)
```

---

## Troubleshooting Guide

### Hardware Issues

| Symptom | Possible Cause | Solution |
|---------|---------------|----------|
| Relay doesn't click | Insufficient power | Check 5V supply is 2A minimum |
| Relay clicks but fan doesn't respond | Incorrect button pad solder | Use multimeter to verify button continuity |
| Multiple speeds trigger | GPIO cross-talk | Add 10kΩ pull-down resistors |
| ESP32 resets randomly | Power supply brownout | Use quality 2A power supply |
| Hot relay module | Excessive switching | Normal, ensure ventilation in enclosure |

### Network Issues (HTTP Phase)

| Symptom | Possible Cause | Solution |
|---------|---------------|----------|
| Can't connect to WiFi | Incorrect credentials | Verify SSID/password in code |
| IP address keeps changing | DHCP renewal | Set static IP in router |
| Homey can't reach endpoint | Firewall/network isolation | Check devices on same subnet |
| Slow HTTP response | WiFi interference | Check 2.4GHz channel congestion |

### Matter/Thread Issues

| Symptom | Possible Cause | Solution |
|---------|---------------|----------|
| Won't commission | QR code invalid | Regenerate QR code, verify format |
| Commission fails repeatedly | Border router offline | Verify Homey Thread is enabled |
| Connects via WiFi not Thread | Thread network issue | Check Homey Thread network status |
| Device goes offline randomly | Thread signal weak | Add Thread router device for mesh |
| Commands delayed (>1s) | Network congestion | Reboot border router, check mesh |

---

## Security Considerations

### Matter Security Features

1. **Device Attestation:**
   - ESP32-C6 hardware secure boot validates firmware
   - Device Attestation Certificate (DAC) burned during manufacturing
   - Homey verifies DAC during commissioning

2. **Encrypted Communications:**
   - All Matter commands encrypted end-to-end
   - Thread network uses AES-128 encryption
   - Secure session establishment via PASE/CASE

3. **Access Control:**
   - Only commissioned controllers (Homey) can send commands
   - Fabric-based access control lists (ACLs)
   - Cannot be controlled by unauthorized devices

### Physical Security

1. **Enclosure:**
   - Use IP40-rated enclosure minimum
   - Prevent accidental contact with AC relay contacts
   - Secure mounting away from moisture

2. **AC Isolation:**
   - Relay module provides galvanic isolation
   - No AC voltage present on ESP32 side
   - Use proper wire gauge for AC connections (18AWG minimum)

---

## Power Consumption Analysis

### ESP32-C6 Power States

| Mode | Current Draw | When Used |
|------|-------------|-----------|
| Active WiFi | 80-120mA | During HTTP commands (Phase 1) |
| Active Thread | 15-20mA | Normal operation (Phase 2) |
| Idle (connected) | 5-10mA | Waiting for commands |
| Deep Sleep | 7μA | Not used (always-on device) |

### Relay Module Power

| State | Current Draw | Notes |
|-------|-------------|-------|
| All relays off | 15-25mA | Quiescent current for control circuitry |
| One relay active | +70mA | Per active relay coil |
| All 5 relays active | 350-375mA | Should never occur (only one speed at a time) |

**Total System Power:**
- **Phase 1 (HTTP):** 100-150mA typical, 200mA peak
- **Phase 2 (Thread):** 20-50mA typical, 90mA peak (one relay active)

**USB Power Budget:** 2A supply provides 10x safety margin

---

## Bill of Materials Summary

### Minimum Viable Build (Phase 1)

| Category | Total Cost CAD |
|----------|---------------|
| ESP32-C6 Dev Board | $18-25 |
| Relay Module | $10-16 |
| Power Supply & Cable | $13-22 |
| Wire & Connectors | $12-19 |
| **Minimum Total** | **$53-82** |

### Complete Professional Build

| Category | Total Cost CAD |
|----------|---------------|
| Core Electronics | $53-82 |
| Enclosure & Mounting | $15-30 |
| Tools (if needed) | $45-70 |
| **Complete Total** | **$113-182** |

### Ongoing Costs

- **Electricity:** <0.5W continuous = ~$0.50/year CAD
- **Maintenance:** None expected (solid-state design)
- **Firmware Updates:** Free via OTA

---

## Timeline Estimate

### Phase 1: HTTP Implementation

| Task | Duration | Dependencies |
|------|----------|--------------|
| Order parts | 1-2 weeks | None |
| Assemble hardware | 2-4 hours | Parts arrival |
| Flash Arduino firmware | 30 min | Hardware assembly |
| Test relay functionality | 1 hour | Firmware loaded |
| Solder to Vornado buttons | 2-3 hours | Relay testing complete |
| Create Homey flows | 1 hour | Physical installation complete |
| **Phase 1 Total** | **1.5-2.5 weeks** | |

### Phase 2: Matter Migration

| Task | Duration | Dependencies |
|------|----------|--------------|
| Setup ESP-IDF environment | 2-4 hours | Phase 1 complete |
| Learn ESP-Matter SDK | 4-8 hours | Environment setup |
| Implement Fan Control cluster | 4-6 hours | SDK familiarity |
| Testing & debugging | 2-4 hours | Cluster implementation |
| Commission to Homey | 1 hour | Testing complete |
| **Phase 2 Total** | **2-3 days** | Phase 1 validated |

**Total Project Timeline:** 2-4 weeks (including shipping)

---

## Future Enhancement Possibilities

### Hardware Additions

1. **Temperature Sensor (DHT22/BME280)**
   - Auto-adjust fan speed based on ambient temperature
   - Cost: $5-15 CAD
   - GPIO: Any available pin (I2C or single-wire)

2. **OLED Display (0.96" I2C)**
   - Show current speed, temperature, network status
   - Cost: $8-12 CAD
   - GPIO: I2C (SDA/SCL)

3. **IR Receiver**
   - Intercept original remote control commands
   - Keep physical remote functional
   - Cost: $2-5 CAD
   - GPIO: Any input pin

4. **Current Sensor (ACS712)**
   - Monitor actual fan power consumption
   - Detect fan motor issues
   - Cost: $5-10 CAD
   - GPIO: ADC-capable pin

### Software Enhancements

1. **Adaptive Speed Algorithm**
   - Learn usage patterns
   - Predict optimal speed based on time/temperature
   - Implement in Matter firmware

2. **Usage Statistics**
   - Track runtime per speed level
   - Energy consumption estimation
   - Export to Homey for reporting

3. **Voice Control**
   - Via Homey's voice assistant integration
   - Alexa/Google Home through Matter bridge

4. **Scheduling**
   - Implement local schedules (survive network outage)
   - Store in ESP32 flash
   - Weekly patterns (work schedule, sleep times)

---

## Reference Documentation

### Espressif Resources

- **ESP32-C6 Datasheet:** https://www.espressif.com/sites/default/files/documentation/esp32-c6_datasheet_en.pdf
- **ESP32-C6 Technical Reference:** https://www.espressif.com/sites/default/files/documentation/esp32-c6_technical_reference_manual_en.pdf
- **ESP-IDF Documentation:** https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/
- **ESP-Matter GitHub:** https://github.com/espressif/esp-matter

### Matter Protocol

- **Matter Specification:** https://csa-iot.org/developer-resource/specifications-download-request/
- **Matter Device Types:** https://github.com/project-chip/connectedhomeip/tree/master/examples
- **Fan Control Cluster:** Matter Spec Section 4.4 (Cluster 0x0202)

### Thread Protocol

- **Thread Specification:** https://www.threadgroup.org/support#specifications
- **Thread Commissioning:** https://openthread.io/guides/border-router

### Homey Integration

- **Homey Matter Support:** https://support.homey.app/hc/en-us/articles/9075551662108-Add-a-Matter-device-to-Homey
- **Homey Matter Device Types:** https://support.homey.app/hc/en-us/articles/29238483093916-Matter-device-types-supported-by-Homey
- **Homey Thread Support:** https://support.homey.app/hc/en-us/articles/12010766903580-Thread-for-Homey-Pro-and-Homey-Pro-mini

---

## Project Status Checklist

### Phase 1: HTTP Implementation

- [ ] Parts ordered (ESP32-C6, relay module, wires, power supply)
- [ ] Arduino IDE setup with ESP32-C6 board support
- [ ] Hardware assembled on breadboard
- [ ] HTTP firmware flashed and tested
- [ ] All 5 relays tested individually
- [ ] Vornado button pads identified and documented
- [ ] Wires soldered to button pads
- [ ] Speed control validated (all 5 speeds work)
- [ ] HTTP endpoints tested from browser/curl
- [ ] Homey flows created and tested
- [ ] Enclosure designed/purchased
- [ ] Final assembly in enclosure
- [ ] Mounted in permanent location

### Phase 2: Matter Migration

- [ ] ESP-IDF v5.1+ installed
- [ ] ESP-Matter SDK cloned and configured
- [ ] Matter example project compiled successfully
- [ ] Fan Control cluster code written
- [ ] Speed percentage mapping implemented
- [ ] Device tested with Matter test controller
- [ ] QR code generated for commissioning
- [ ] Homey Thread network verified active
- [ ] Device commissioned to Homey via Matter
- [ ] Thread connectivity confirmed (not WiFi fallback)
- [ ] Native Homey fan controls tested
- [ ] OTA update capability verified
- [ ] Matter firmware flashed to production device
- [ ] Documentation updated with final configuration

---

## Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | Nov 2025 | Initial specification with ESP32-WROOM-32 and HTTP | Ringo |
| 2.0 | Nov 30, 2025 | Updated to ESP32-C6 with Thread/Matter support requirement | Ringo |

---

## Contact & Support

**Project Owner:** Ringo  
**Location:** Near Alberta Beach, AB, Canada  
**Target Installation:** Home automation via Homey Pro  

**Technical Support Resources:**
- Espressif Forums: https://www.esp32.com/
- Matter GitHub Issues: https://github.com/project-chip/connectedhomeip/issues
- Homey Community: https://community.homey.app/

---

## Conclusion

This specification defines a complete smart fan controller project using ESP32-C6 with native Thread support. The two-phase approach allows for:

1. **Phase 1:** Rapid prototyping and hardware validation using familiar HTTP/Arduino tools
2. **Phase 2:** Production deployment with Matter over Thread for native Homey integration

The ESP32-C6 hardware choice prioritizes Thread mesh networking capability while maintaining sufficient processing power for reliable relay control and Matter protocol implementation.

**Key Success Factors:**
- Thread border router confirmed operational (Homey Pro 2023+)
- Careful soldering to Vornado button pads (most critical step)
- Systematic testing between phases
- Proper power supply (5V 2A minimum)
- Secure enclosure for long-term reliability

**Expected Outcome:**
A fully integrated Matter fan controller that appears as a native device in Homey, controllable via Thread mesh network with sub-second response times, requiring no custom flows or HTTP endpoints in production configuration.

---

**End of Specification v2**
