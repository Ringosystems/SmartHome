# ESP32-C6 Fan Controller - Complete Build Guide
## Parts List, Wiring Diagrams & Installation Instructions

**Project:** Smart Fan Controller for Vornado 5-Speed Fan
**Hardware:** ESP32-C6-DevKitC-1-N8 (✓ You have this!)
**Date:** December 10, 2025

---

## Table of Contents
1. [Complete Parts List](#complete-parts-list)
2. [Tools Required](#tools-required)
3. [Wiring Diagrams](#wiring-diagrams)
4. [Component Installation Steps](#component-installation-steps)
5. [Assembly Checklist](#assembly-checklist)
6. [Testing Procedures](#testing-procedures)

---

## Complete Parts List

### ✓ Already Have
- [x] **ESP32-C6-DevKitC-1-N8** development board

### Core Electronics (Required)

| Item | Specification | Quantity | Est. Price CAD | Where to Buy | Notes |
|------|--------------|----------|---------------|--------------|-------|
| **5-Channel Relay Module** | 5V DC coil, 10A contacts, JQC-3FF-S-Z or compatible | 1 | $10-16 | Amazon, AliExpress | Must be 5V coil version |
| **USB-C Power Supply** | 5V 2A minimum, USB-C PD | 1 | $8-12 | Amazon, electronics store | Wall adapter |
| **USB-C Cable** | USB-C data cable, 1-2m | 1 | $5-10 | Amazon, electronics store | For programming & power |
| **Male-to-Male Jumper Wires** | 22AWG breadboard wires, 40pc kit | 1 set | $4-6 | Amazon, AliExpress | Assorted colors |
| **Solid Core Wire** | 22AWG, red/black, 25ft each | 1 spool | $5-8 | Amazon, Home Depot | For relay-to-fan connections |
| **Heat Shrink Tubing** | Assorted pack, 2:1 ratio, 2-10mm | 1 pack | $3-5 | Amazon, Home Depot | For insulating solder joints |

**Core Electronics Subtotal: $35-57 CAD** (plus ESP32 you already have)

### Recommended for Prototyping

| Item | Specification | Quantity | Est. Price CAD | Where to Buy |
|------|--------------|----------|---------------|--------------|
| **Full-Size Breadboard** | 830 tie-points, solderless | 1 | $5-10 | Amazon, AliExpress |
| **Multimeter** | Basic digital multimeter | 1 | $15-25 | Amazon, Home Depot |

### Optional but Professional

| Item | Specification | Quantity | Est. Price CAD | Where to Buy |
|------|--------------|----------|---------------|--------------|
| **Project Enclosure** | IP40-rated plastic, ~150x100x60mm | 1 | $15-30 | Amazon, DigiKey |
| **Soldering Iron Kit** | 60W iron + solder + flux + stand | 1 | $20-40 | Amazon, electronics store |
| **Wire Stripper** | Precision wire stripper, 22-30 AWG | 1 | $10-15 | Amazon, Home Depot |
| **Small Phillips Screwdriver** | For terminal blocks | 1 | $3-5 | Home Depot, Amazon |

**Complete Project Total: $85-150 CAD** (including tools if you don't have them)

### Specific Product Recommendations

#### 5-Channel Relay Module
**Search terms for Amazon.ca:**
- "5 channel relay module 5V Arduino"
- "5V relay board 5 channel JQC-3FF"

**Key Features to Verify:**
- ✓ 5V DC coil voltage (NOT 12V)
- ✓ Optocoupler isolation
- ✓ Screw terminals or header pins for wiring
- ✓ LED indicators per channel
- ✓ Labeled IN1-IN5 inputs

**Example part numbers:**
- SainSmart 5-channel relay module
- Elegoo 5-channel relay board
- HiLetgo 5V relay module

#### USB-C Power Supply
**Requirements:**
- Minimum 5V 2A (10W)
- USB-C connector
- Wall plug format

**Recommended brands:**
- Anker PowerPort
- Belkin BoostCharge
- Apple 20W USB-C adapter (overkill but reliable)

---

## Tools Required

### Essential Tools

1. **Wire Cutters/Strippers**
   - For cutting jumper wires and solid core wire
   - Stripping insulation from wire ends
   - Precision type preferred (22-30 AWG range)

2. **Soldering Iron (for Vornado button connections)**
   - 60W minimum
   - Chisel or conical tip
   - Temperature control preferred (350°C / 662°F)
   - Solder: 60/40 or 63/37 tin/lead or lead-free
   - Flux: rosin-based for easier soldering

3. **Multimeter**
   - Continuity testing (button pad identification)
   - Voltage testing (5V power verification)
   - Resistance mode (relay coil testing)

4. **Small Screwdriver Set**
   - Phillips head for relay terminal blocks
   - Flathead for prying (if needed)

### Helpful but Optional

5. **Heat Gun or Lighter**
   - For shrinking heat shrink tubing
   - Lighter works in a pinch

6. **Helping Hands / PCB Holder**
   - Holds wires while soldering
   - Makes Vornado soldering much easier

7. **Label Maker or Masking Tape + Marker**
   - Label wires before soldering
   - Helps prevent connection mistakes

8. **Flashlight / Headlamp**
   - For inspecting Vornado circuit board
   - Finding button contact pads

---

## Wiring Diagrams

### Overview: Complete System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     POWER DISTRIBUTION                       │
└─────────────────────────────────────────────────────────────┘

[Wall Outlet] ──→ [USB-C Power Adapter 5V 2A]
                           │
                           │ USB-C Cable
                           ↓
                  ┌──────────────────┐
                  │  ESP32-C6 Board  │
                  │  (USB-C Port)    │
                  └──────────────────┘
                           │
                           │ 5V Pin (VCC)
                           ↓
                  ┌──────────────────┐
                  │  Relay Module    │
                  │  VCC Input       │
                  └──────────────────┘
```

### Diagram 1: ESP32-C6 to Relay Module Connections

```
ESP32-C6-DevKitC-1-N8                    5-Channel Relay Module
┌─────────────────┐                      ┌──────────────────────┐
│                 │                      │                      │
│      GPIO 2  ●──┼──────────────────────┼──→ IN1 (Relay 1)    │
│                 │    Jumper Wire       │    [Speed 1 - Low]  │
│                 │                      │                      │
│      GPIO 4  ●──┼──────────────────────┼──→ IN2 (Relay 2)    │
│                 │    Jumper Wire       │    [Speed 2 - Med-L]│
│                 │                      │                      │
│      GPIO 5  ●──┼──────────────────────┼──→ IN3 (Relay 3)    │
│                 │    Jumper Wire       │    [Speed 3 - Med]  │
│                 │                      │                      │
│     GPIO 18  ●──┼──────────────────────┼──→ IN4 (Relay 4)    │
│                 │    Jumper Wire       │    [Speed 4 - Med-H]│
│                 │                      │                      │
│     GPIO 19  ●──┼──────────────────────┼──→ IN5 (Relay 5)    │
│                 │    Jumper Wire       │    [Speed 5 - High] │
│                 │                      │                      │
│         GND  ●──┼──────────────────────┼──→ GND              │
│                 │    Jumper Wire       │                      │
│                 │                      │                      │
│          5V  ●──┼──────────────────────┼──→ VCC (5V)         │
│                 │    Jumper Wire       │                      │
│                 │                      │                      │
└─────────────────┘                      └──────────────────────┘

TOTAL CONNECTIONS: 7 wires
- 5 signal wires (GPIO → IN1-IN5)
- 1 ground wire (GND → GND)
- 1 power wire (5V → VCC)
```

### Diagram 2: Physical Pin Locations on ESP32-C6

```
ESP32-C6-DevKitC-1-N8 Board (Top View)
USB-C port at top

        ┌─────────────┐
        │   USB-C     │
        └─────────────┘
           [BOOT] [RST]
    ┌─────────────────────┐
    │ ●                 ● │
    │ 3V3             GND │ ← Connect to Relay GND
    │ ●                 ● │
    │ RST             GPIO4│ ← Connect to Relay IN2
    │ ●                 ● │
    │ 4                GPIO5│ ← Connect to Relay IN3
    │ ●                 ● │
    │ 5               GPIO18│ ← Connect to Relay IN4
    │ ●                 ● │
    │ 6               GPIO19│ ← Connect to Relay IN5
    │ ●                 ● │
    │ 7               GPIO20│
    │ ●                 ● │
    │ ...               ... │
    │ ●                 ● │
    │ GPIO2              5V│ ← Connect to Relay VCC
    └─────────────────────┘
    ←────────────────────────
    GPIO 2 (left side) → Connect to Relay IN1

Note: Pin layout may vary slightly. Verify with your specific board's pinout diagram.
Always confirm pin numbers with board silkscreen or datasheet.
```

### Diagram 3: Relay to Vornado Fan Button Connections

**Each relay connects to one fan speed button in this pattern:**

```
Single Relay Connection to One Button:

    Relay Channel (example: Relay 1)
    ┌─────────────────────┐
    │                     │
    │    COM   NO    NC   │  ← Screw terminals on relay
    │     ●    ●     ●    │
    └─────┼────┼─────┼────┘
          │    │     │
          │    │     └─── NC = Not Connected (leave empty)
          │    │
          │    └───────── Red Wire (22AWG solid)
          │               ↓
          │               To Button Pad 1 on Vornado PCB
          │
          └───────────── Black Wire (22AWG solid)
                          ↓
                          To Button Pad 2 on Vornado PCB

When relay activates:
- COM and NO terminals connect together
- This bridges the two button pads
- Fan interprets this as button press
- Relay stays closed for 300ms, then opens
```

**Complete 5-Relay to 5-Button Mapping:**

```
Relay 1 (IN1) ──→ Button 1 Pads ──→ Speed 1 (Low)
Relay 2 (IN2) ──→ Button 2 Pads ──→ Speed 2 (Medium-Low)
Relay 3 (IN3) ──→ Button 3 Pads ──→ Speed 3 (Medium)
Relay 4 (IN4) ──→ Button 4 Pads ──→ Speed 4 (Medium-High)
Relay 5 (IN5) ──→ Button 5 Pads ──→ Speed 5 (High)

Each relay has 2 wires going to the Vornado fan circuit board.
Total wires to fan: 10 (5 relays × 2 wires each)
```

### Diagram 4: Breadboard Prototyping Layout (Phase 1)

```
Breadboard Layout for Testing Before Permanent Installation:

    ┌─────────────────────────────────────────────┐
    │  [ESP32-C6 Board]  Plugged into breadboard  │
    │        or sitting next to it                │
    └─────────────────────────────────────────────┘
                    │
                    │ Jumper wires
                    ↓
    ┌─────────────────────────────────────────────┐
    │                                             │
    │    [5-Channel Relay Module]                 │
    │    Sitting next to breadboard or            │
    │    connected via jumper wires               │
    │                                             │
    └─────────────────────────────────────────────┘
                    │
                    │ Test with multimeter
                    │ (measure relay contacts)
                    ↓
               [Multimeter]
         Test continuity across COM/NO
         when relay is triggered

DO NOT connect to Vornado fan yet during initial testing!
First verify all relays click and conduct properly.
```

---

## Component Installation Steps

### Step 1: Prepare the Workspace

1. **Clear a clean, well-lit workspace**
   - ESD-safe surface if possible (or work on wood/plastic, not carpet)
   - Good lighting for small wire work
   - Organized parts in labeled containers

2. **Unbox and inventory all parts**
   - Check ESP32-C6 board for damage
   - Count relay module channels (should have 5)
   - Verify jumper wire kit has at least 7 wires
   - Confirm USB-C cable is data-capable (not charge-only)

3. **Install Arduino IDE or ESP-IDF**
   - For Phase 1 testing: Arduino IDE 2.x
   - Add ESP32 board support via Board Manager
   - Install USB drivers if needed (should be automatic on most systems)

### Step 2: Wire ESP32-C6 to Relay Module (Breadboard Testing)

**This is the initial test configuration before connecting to the fan.**

1. **Connect Power Lines First (Board OFF)**
   - Use RED jumper wire: ESP32 5V pin → Relay module VCC
   - Use BLACK jumper wire: ESP32 GND pin → Relay module GND

2. **Connect Signal Lines (GPIO to Relay Inputs)**
   - Use different colored wires for each to avoid confusion:
     - GPIO 2 → Relay IN1 (suggest: Blue wire)
     - GPIO 4 → Relay IN2 (suggest: Green wire)
     - GPIO 5 → Relay IN3 (suggest: Yellow wire)
     - GPIO 18 → Relay IN4 (suggest: Orange wire)
     - GPIO 19 → Relay IN5 (suggest: White wire)

3. **Double-Check All Connections**
   - Verify no loose connections
   - Check 5V goes to VCC (not 3.3V!)
   - Ensure GND is connected
   - Confirm GPIO numbers match relay inputs

### Step 3: Initial Power-Up Test

1. **Connect ESP32-C6 to Computer via USB-C**
   - Plug USB-C cable into ESP32
   - Plug other end into computer USB port
   - Board should power up (LED may illuminate)

2. **Check Relay Module Power**
   - Relay board power LED should illuminate
   - If no LED, check VCC/GND connections

3. **Listen for Relay Clicks**
   - When GPIO goes HIGH, relay should audibly click
   - We'll test this in next step with code

### Step 4: Flash Test Firmware (Arduino Code)

1. **Open Arduino IDE**

2. **Select Board**
   - Tools → Board → esp32 → ESP32C6 Dev Module

3. **Select Port**
   - Tools → Port → (select USB port showing ESP32)

4. **Copy and paste this test code:**

```cpp
// ESP32-C6 Relay Test Code
// Tests each relay individually

const int speedPins[5] = {2, 4, 5, 18, 19};

void setup() {
  Serial.begin(115200);

  // Initialize all relay pins as outputs
  for (int i = 0; i < 5; i++) {
    pinMode(speedPins[i], OUTPUT);
    digitalWrite(speedPins[i], LOW);
  }

  Serial.println("ESP32-C6 Relay Test");
  Serial.println("Testing each relay...");
}

void loop() {
  // Test each relay one at a time
  for (int i = 0; i < 5; i++) {
    Serial.print("Activating Relay ");
    Serial.println(i + 1);

    digitalWrite(speedPins[i], HIGH);  // Turn relay ON
    delay(500);                        // Wait 500ms
    digitalWrite(speedPins[i], LOW);   // Turn relay OFF
    delay(1000);                       // Wait 1 second before next relay
  }

  Serial.println("Test cycle complete. Repeating...\n");
  delay(2000);
}
```

5. **Upload Code**
   - Click Upload button (→)
   - Wait for "Done uploading" message

6. **Open Serial Monitor**
   - Tools → Serial Monitor
   - Set baud rate to 115200
   - You should see test messages

### Step 5: Verify Relay Operation

**For each relay activation, you should observe:**

1. **Audible Click**
   - Relay should make distinct clicking sound
   - Click when turning ON, click when turning OFF

2. **Visual LED Indicator**
   - Relay board LED for that channel should light up
   - LED should turn off when relay deactivates

3. **Multimeter Continuity Test (Optional but Recommended)**
   - Set multimeter to continuity mode (beep symbol)
   - Touch probes to COM and NO terminals of Relay 1
   - When Relay 1 activates, meter should beep
   - When Relay 1 deactivates, meter should stop beeping
   - Repeat for all 5 relays

**Troubleshooting if relay doesn't click:**
- Check GPIO wire is connected to correct IN terminal
- Verify 5V power is connected to VCC
- Check GND connection
- Try manually jumpering IN1 to GND (should activate relay)

### Step 6: Identify Vornado Fan Button Pads

**⚠️ IMPORTANT: UNPLUG FAN FROM WALL POWER FIRST! ⚠️**

1. **Remove Vornado Fan Cover/Grille**
   - Consult your specific Vornado model's manual
   - Usually requires removing screws or clips
   - Expose the control circuit board

2. **Locate the Button PCB**
   - Find the circuit board with 5 speed buttons
   - Buttons are usually membrane switches or tactile switches

3. **Identify Button Contact Pads**
   - Each button has two contact pads that connect when pressed
   - Use multimeter in continuity mode
   - Touch probes to suspected pads
   - Press button - meter should beep
   - Release button - beep should stop

4. **Mark/Label Each Button's Pads**
   - Use permanent marker or masking tape
   - Label: "Speed 1 Pad A", "Speed 1 Pad B", etc.
   - Take photos for reference before soldering

5. **Document Pad Locations**
   - Draw a simple diagram
   - Note which pads go to which speed
   - This prevents mistakes during soldering

**Example pad identification:**
```
Vornado Circuit Board (example layout)

    [Speed 1]  [Speed 2]  [Speed 3]  [Speed 4]  [Speed 5]
       ●●         ●●         ●●         ●●         ●●
       ↑          ↑          ↑          ↑          ↑
    Pads A/B   Pads C/D   Pads E/F   Pads G/H   Pads I/J

Use multimeter to verify which pads close when button is pressed.
```

### Step 7: Prepare Relay-to-Fan Wires

1. **Cut 10 Pieces of Solid Core Wire**
   - 5 pieces of RED wire (approximately 12-18 inches each)
   - 5 pieces of BLACK wire (approximately 12-18 inches each)
   - Length depends on distance from relay module to fan circuit board
   - Err on the side of slightly longer (can always trim)

2. **Strip Wire Ends**
   - Strip 1/4 inch (6mm) from each end
   - One end: for relay terminal screw connection
   - Other end: for soldering to button pad

3. **Tin the Solder Ends**
   - Apply small amount of solder to the ends that will connect to button pads
   - Makes soldering to pads easier
   - Don't tin the relay screw terminal ends

4. **Label Each Wire Pair**
   - Use tape or heat shrink as labels
   - Example: "Relay 1 → Speed 1", etc.
   - Prevents confusion during installation

### Step 8: Solder Wires to Vornado Button Pads

**⚠️ FAN MUST STILL BE UNPLUGGED FROM WALL! ⚠️**

1. **Set Up Soldering Station**
   - Heat soldering iron to 350°C (662°F)
   - Prepare damp sponge for cleaning tip
   - Have flux and solder ready
   - Use helping hands if available

2. **For Each Button (Repeat 5 Times):**

   a. **Apply Flux to Button Pad**
      - Small amount on each of the two pads
      - Helps solder flow and adhere

   b. **Solder First Wire (e.g., RED) to Pad A**
      - Hold wire to pad with tweezers or helping hands
      - Touch iron to pad and wire simultaneously
      - Feed solder into joint (not to iron tip)
      - Should flow smoothly and create shiny joint
      - Remove iron after 2-3 seconds
      - Let cool for 10 seconds

   c. **Solder Second Wire (e.g., BLACK) to Pad B**
      - Repeat process for second pad
      - Ensure wires don't touch each other (short circuit!)

   d. **Inspect Joint**
      - Should be shiny, not dull or grainy
      - Wire should be mechanically secure
      - No solder bridges between adjacent pads

   e. **Apply Heat Shrink Tubing**
      - Slide small piece over each solder joint
      - Shrink with heat gun or carefully with lighter
      - Provides strain relief and insulation

3. **Test Each Button After Soldering**
   - Use multimeter in continuity mode
   - Touch probes to the two wires you just soldered
   - Press button manually
   - Meter should beep (proving connection is good)
   - If no beep: check solder joints, may need to re-solder

### Step 9: Connect Wires to Relay Module

**Now connect the other ends of the 10 wires to the relay terminal blocks.**

1. **For Each Relay (1 through 5):**

   a. **Identify Terminals**
      - Each relay has 3 terminals: COM, NO, NC
      - We use only COM and NO (ignore NC)

   b. **Insert RED Wire into COM Terminal**
      - Loosen screw with small screwdriver
      - Insert stripped wire end fully
      - Tighten screw firmly (but don't strip threads)
      - Tug gently to verify wire is secure

   c. **Insert BLACK Wire into NO Terminal**
      - Same process as above
      - NO = Normally Open (closes when relay activates)

   d. **Leave NC Terminal Empty**
      - NC = Normally Closed (we don't need this)

2. **Wire Mapping Reference:**
   ```
   Relay 1 COM/NO → Speed 1 button pads
   Relay 2 COM/NO → Speed 2 button pads
   Relay 3 COM/NO → Speed 3 button pads
   Relay 4 COM/NO → Speed 4 button pads
   Relay 5 COM/NO → Speed 5 button pads
   ```

3. **Double-Check All Connections**
   - Verify each relay is connected to correct speed button
   - Check no loose wire strands causing shorts
   - Ensure screws are tight

### Step 10: Final Assembly and Testing

1. **Route Wires Neatly**
   - Bundle wires together with zip ties or cable sleeves
   - Keep wires away from fan blades and motor
   - Ensure wires won't get pinched when reassembling fan

2. **Test Without AC Power First**
   - Fan still unplugged from wall
   - ESP32 powered via USB from computer
   - Run test code from Step 4
   - Watch/listen for relay clicks
   - Each relay should activate in sequence

3. **Plug Fan into Wall Outlet**
   - **⚠️ NOW you can plug in the fan ⚠️**
   - Fan should not turn on automatically
   - ESP32 still powered from computer USB

4. **Test Speed Control via Code**
   - Modify test code to activate one relay at a time
   - Or use Serial commands to trigger specific relays
   - Each relay activation should change fan speed
   - Verify all 5 speeds work correctly

5. **Flash HTTP Server Code (Phase 1)**
   - Use the code from esp32_fan_controller_spec_v2.md:307-390
   - Update WiFi credentials
   - Upload to ESP32
   - Note IP address from Serial Monitor

6. **Test HTTP Control**
   ```bash
   # From computer on same network
   curl http://[ESP32_IP]/fan/speed?level=1
   curl http://[ESP32_IP]/fan/speed?level=3
   curl http://[ESP32_IP]/fan/speed?level=5
   curl http://[ESP32_IP]/fan/status
   ```

7. **Install in Enclosure (Optional)**
   - Mount ESP32 and relay module in project box
   - Drill holes for USB cable and fan wires
   - Ensure good ventilation (relays generate some heat)
   - Label external connections

8. **Switch to Wall Power**
   - Disconnect USB from computer
   - Plug USB-C cable into wall adapter
   - ESP32 should boot and connect to WiFi automatically
   - Test control via HTTP

---

## Assembly Checklist

### Pre-Assembly Verification
- [ ] ESP32-C6-DevKitC-1-N8 received and inspected
- [ ] 5-channel relay module verified as 5V coil type
- [ ] USB-C power supply is 5V 2A or higher
- [ ] All jumper wires, solid core wire, and tools available
- [ ] Arduino IDE installed with ESP32-C6 board support
- [ ] Workspace is clean, well-lit, and organized

### Phase 1: Breadboard Testing
- [ ] ESP32 5V pin connected to relay VCC
- [ ] ESP32 GND pin connected to relay GND
- [ ] GPIO 2 connected to relay IN1
- [ ] GPIO 4 connected to relay IN2
- [ ] GPIO 5 connected to relay IN3
- [ ] GPIO 18 connected to relay IN4
- [ ] GPIO 19 connected to relay IN5
- [ ] All connections double-checked before power-up
- [ ] Test firmware uploaded successfully
- [ ] All 5 relays click when activated
- [ ] LED indicators light up for each relay
- [ ] Multimeter continuity test passed (COM to NO)

### Phase 2: Fan Integration
- [ ] Fan unplugged from wall power during all work
- [ ] Fan cover/grille removed to access circuit board
- [ ] All 5 speed button pads identified and labeled
- [ ] Continuity test confirms correct pad identification
- [ ] 10 wires cut, stripped, and tinned for soldering
- [ ] All wire pairs labeled with destination (Speed 1-5)
- [ ] Soldering iron heated and ready (350°C)
- [ ] Flux applied to button pads before soldering
- [ ] All 10 wires soldered to button pads (2 per button)
- [ ] Heat shrink applied to all solder joints
- [ ] Continuity test confirms good solder connections
- [ ] No short circuits between adjacent pads
- [ ] Wires connected to relay COM/NO terminals
- [ ] All terminal screws tightened securely
- [ ] Wires routed safely away from fan blades/motor

### Phase 3: System Testing
- [ ] Dry test completed (no AC power, relays clicking)
- [ ] Fan plugged into wall outlet
- [ ] ESP32 powered from USB (computer or wall adapter)
- [ ] Test code confirms all 5 speeds respond to relay triggers
- [ ] Speed 1 (low) confirmed working
- [ ] Speed 2 (medium-low) confirmed working
- [ ] Speed 3 (medium) confirmed working
- [ ] Speed 4 (medium-high) confirmed working
- [ ] Speed 5 (high) confirmed working
- [ ] No unintended speed changes or glitches
- [ ] HTTP server firmware uploaded
- [ ] WiFi connection successful, IP address noted
- [ ] HTTP speed control tested from browser/curl
- [ ] Status endpoint returns correct information

### Phase 4: Finalization
- [ ] Wires secured with zip ties or cable management
- [ ] Fan cover reassembled (if applicable)
- [ ] Enclosure installed (if using one)
- [ ] USB cable strain relief in place
- [ ] ESP32 switched to wall power (USB adapter)
- [ ] System boots and connects automatically
- [ ] Remote control tested from Homey or smartphone
- [ ] Documentation updated with final IP address and settings
- [ ] Photos taken of completed installation
- [ ] Cleanup: workspace cleared, tools stored

---

## Testing Procedures

### Test 1: Power Supply Verification

**Objective:** Confirm ESP32 and relay module receive correct voltage

**Equipment:** Multimeter

**Procedure:**
1. Set multimeter to DC voltage mode (20V range)
2. Power up ESP32 via USB-C
3. Measure voltage between ESP32 5V pin and GND
   - **Expected:** 4.8V - 5.2V
   - **If low:** Check USB power supply is 2A capable
4. Measure voltage at relay module VCC and GND
   - **Expected:** 4.8V - 5.2V
   - **If low:** Check wire connections, may have high resistance
5. Measure voltage at each relay IN terminal to GND (while inactive)
   - **Expected:** 0V (LOW state)
6. Trigger relay via code, measure IN terminal again
   - **Expected:** 3.3V - 5V (HIGH state)

**Pass Criteria:** All voltages within expected ranges

### Test 2: Relay Mechanical Operation

**Objective:** Verify all relays click and switch properly

**Equipment:** None (audio verification) or Multimeter

**Procedure:**
1. Upload relay test code (from Step 4)
2. Open Serial Monitor
3. For each relay (1-5):
   - Listen for audible click when activated
   - Listen for click when deactivated
   - Observe LED indicator lights up
   - (Optional) Use multimeter on COM/NO for continuity

**Pass Criteria:**
- All 5 relays produce audible clicks
- All 5 LED indicators function
- No relays stuck in ON or OFF position

### Test 3: Button Pad Identification

**Objective:** Confirm correct button pads before soldering

**Equipment:** Multimeter (continuity mode)

**Procedure:**
1. Fan unplugged from wall
2. Set multimeter to continuity/beep mode
3. For each of 5 speed buttons:
   - Place probes on suspected contact pads
   - Manually press button
   - Meter should beep when pressed, silent when released
   - Mark pads with tape/marker
4. Verify no continuity between different button pads
5. Document pad locations with photo

**Pass Criteria:**
- All 5 button pad pairs identified correctly
- Each button shows continuity only when pressed
- No cross-continuity between different buttons

### Test 4: Solder Joint Quality

**Objective:** Ensure reliable electrical connection

**Equipment:** Multimeter (continuity mode), visual inspection

**Procedure:**
1. For each soldered wire (10 total):
   - Visual inspection: joint is shiny, not dull/grainy
   - Visual inspection: wire is mechanically secure
   - Multimeter continuity: from wire end to solder pad
   - Gentle tug test: wire doesn't pull free
2. Check for solder bridges between adjacent pads
3. Verify heat shrink covers all exposed solder

**Pass Criteria:**
- All joints pass visual inspection
- Continuity confirmed on all 10 connections
- No solder bridges or shorts
- Wires mechanically secure

### Test 5: Relay-to-Button Continuity

**Objective:** Verify complete electrical path from relay to button

**Equipment:** Multimeter (continuity mode)

**Procedure:**
1. For each relay channel (1-5):
   - Touch multimeter probes to relay COM and NO terminals
   - No continuity expected (relay OFF)
   - Trigger relay via code
   - Continuity should appear (relay ON)
   - Release relay
   - Continuity should disappear (relay OFF)
2. Alternative: Touch probes to relay COM terminal and button pad
   - Trigger relay, should show continuity through wire to pad

**Pass Criteria:**
- All 5 relays show continuity when activated
- No continuity when relays are off
- Wiring connections are solid

### Test 6: Speed Control Functional Test

**Objective:** Confirm fan responds to all 5 speed commands

**Equipment:** Fan (plugged in), ESP32 running test code

**Procedure:**
1. Fan plugged into wall outlet
2. ESP32 powered via USB
3. For each speed (1-5):
   - Trigger corresponding relay via code or HTTP command
   - Observe fan speed changes
   - Note any unusual sounds or behavior
4. Test rapid speed changes (1→5→1)
5. Verify fan doesn't turn off between speed changes

**Pass Criteria:**
- All 5 speeds respond correctly
- Fan speed matches commanded level
- No relay chatter or multiple activations
- Smooth transitions between speeds

### Test 7: HTTP Server Validation

**Objective:** Verify web interface controls fan correctly

**Equipment:** Computer on same WiFi network

**Procedure:**
1. ESP32 running HTTP server firmware
2. Note IP address from Serial Monitor
3. Test from browser or curl:
   ```bash
   # Test each speed
   curl http://[IP]/fan/speed?level=1
   curl http://[IP]/fan/speed?level=2
   curl http://[IP]/fan/speed?level=3
   curl http://[IP]/fan/speed?level=4
   curl http://[IP]/fan/speed?level=5

   # Test status
   curl http://[IP]/fan/status

   # Test error handling
   curl http://[IP]/fan/speed?level=6  # Should return error
   curl http://[IP]/fan/speed          # Should return error (no level)
   ```
4. Verify JSON responses are correct
5. Test response time (should be <500ms)

**Pass Criteria:**
- All valid commands control fan correctly
- Invalid commands return appropriate errors
- Status endpoint returns current speed
- Response times acceptable

### Test 8: Long-Term Stability Test

**Objective:** Ensure system runs reliably over extended period

**Equipment:** Fan running, ESP32 on wall power

**Procedure:**
1. Set fan to medium speed (level 3)
2. Let run for 4-8 hours
3. Monitor for:
   - WiFi connection drops
   - Unexpected relay activations
   - ESP32 resets/crashes
   - Overheating components
4. Send test commands periodically (every 30 minutes)
5. Check Serial output for error messages

**Pass Criteria:**
- No unexpected restarts or disconnections
- Commands continue to work after hours of runtime
- No excessive heat from relays or ESP32
- System remains responsive

---

## Safety Notes

### Electrical Safety

1. **Always Unplug Fan Before Working on Wiring**
   - Remove AC power before any soldering or wire work
   - Only plug in fan after all connections verified

2. **Proper Relay Isolation**
   - Relay module provides galvanic isolation
   - ESP32 side is low voltage DC (safe)
   - Fan side may have AC voltage (dangerous)
   - Never touch relay contacts when fan is plugged in

3. **Wire Gauge for AC Connections**
   - If extending fan's AC cord: use 18AWG minimum
   - Relay contacts rated 10A, but use appropriately sized wire

### Fire Safety

1. **Ventilation**
   - Relays generate heat during operation
   - Ensure enclosure has ventilation holes
   - Don't block airflow around ESP32 or relays

2. **Power Supply Quality**
   - Use reputable brand USB-C power adapter
   - Cheap adapters can overheat or fail
   - Check adapter doesn't get excessively hot

3. **Solder Joint Quality**
   - Poor solder joints can create high resistance
   - High resistance = heat buildup = fire risk
   - Always verify solder joints are shiny and solid

### Mechanical Safety

1. **Wire Routing**
   - Keep wires away from fan blades
   - Secure wires to prevent movement
   - Don't let wires rub against sharp edges

2. **Enclosure Mounting**
   - If using enclosure, mount securely
   - Prevent enclosure from falling or shifting
   - Use appropriate mounting hardware

---

## Troubleshooting Guide

### Issue: Relay Doesn't Click

**Possible Causes:**
- Insufficient power (5V supply too weak)
- Incorrect GPIO pin connection
- Bad jumper wire
- Relay module defective

**Solutions:**
1. Measure voltage at relay VCC (should be 4.8-5.2V)
2. Check GPIO wire is in correct IN terminal
3. Try different jumper wire
4. Manually connect IN terminal to GND (should force relay on)
5. If still no click, relay may be defective

### Issue: Fan Doesn't Respond to Relay

**Possible Causes:**
- Incorrect button pads identified
- Poor solder connection
- Relay contacts not closing
- Fan requires different signal type

**Solutions:**
1. Use multimeter to verify button pad continuity
2. Re-test solder joints for continuity
3. Check relay COM/NO continuity when activated
4. Try manually shorting button pads with wire (if works, relay issue)

### Issue: Multiple Speeds Activate Simultaneously

**Possible Causes:**
- Solder bridges between pads
- Incorrect wiring to relay terminals
- Software bug (multiple GPIOs HIGH)

**Solutions:**
1. Inspect solder joints under magnification
2. Verify each relay connected to correct button
3. Check code only activates one GPIO at a time
4. Use multimeter to check for shorts between relay channels

### Issue: ESP32 Won't Connect to WiFi

**Possible Causes:**
- Incorrect SSID/password in code
- WiFi network is 5GHz (ESP32-C6 WiFi is 2.4GHz only)
- WiFi router too far away
- Special characters in WiFi password

**Solutions:**
1. Double-check SSID and password (case-sensitive)
2. Verify router has 2.4GHz band enabled
3. Move ESP32 closer to router for testing
4. Try network with simple alphanumeric password

### Issue: HTTP Requests Timeout

**Possible Causes:**
- ESP32 and computer on different subnets
- Firewall blocking requests
- ESP32 IP address changed (DHCP)
- ESP32 crashed or frozen

**Solutions:**
1. Ping ESP32 IP address to verify network connectivity
2. Check firewall rules on computer
3. Set static IP in router for ESP32
4. Check Serial Monitor for error messages
5. Reboot ESP32 by power cycling

### Issue: Fan Speed Changes Slowly

**Possible Causes:**
- Button pulse duration too short
- Fan requires longer button press
- Relay contacts bouncing

**Solutions:**
1. Increase `buttonPressDuration` in code (try 500ms or 1000ms)
2. Add small delay between speed changes
3. Add debouncing logic in code

---

## Next Steps

### After Phase 1 Completion

1. **Validate HTTP Control for 1-2 Weeks**
   - Ensure reliability before migrating to Matter
   - Identify any hardware issues early
   - Get familiar with Homey integration

2. **Create Homey Flows**
   - Set up virtual device or direct HTTP flows
   - Test automation scenarios
   - Document any issues or limitations

3. **Plan Phase 2 Migration**
   - Research ESP-Matter SDK
   - Review Matter examples from Espressif
   - Prepare development environment

### Phase 2: Matter/Thread Implementation

**When ready to migrate:**
1. Reference esp32_fan_controller_spec_v2.md:268-423 for Matter setup
2. Install ESP-IDF and ESP-Matter SDK
3. Implement Matter Fan Control cluster
4. Commission device to Homey via Thread
5. Remove HTTP code and flows

---

## Additional Resources

### Official Documentation
- **ESP32-C6 Datasheet:** [Espressif Website](https://www.espressif.com/en/products/socs/esp32-c6)
- **Arduino ESP32 GitHub:** [arduino-esp32](https://github.com/espressif/arduino-esp32)
- **ESP-Matter SDK:** [esp-matter GitHub](https://github.com/espressif/esp-matter)

### Community Support
- **ESP32 Forum:** https://www.esp32.com/
- **Arduino Forum:** https://forum.arduino.cc/
- **Reddit:** r/esp32

### Tools & Calculators
- **Wire Gauge Calculator:** For determining appropriate wire sizes
- **Resistor Calculator:** If adding pull-down resistors for GPIO stability
- **Power Supply Calculator:** Verify current requirements

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 10, 2025 | Initial build guide created based on spec v2 |

---

**End of Build Guide**

*For questions or issues, refer to the troubleshooting section or consult the ESP32 community forums.*
