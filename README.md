[README.md](https://github.com/user-attachments/files/35941924/README.md)
# ESP32-Three-Phase-Fault-Monitor
ESP32 · Voltage/Current Monitoring · Fault Detection · IoT

An Arduino UNO-based prototype for monitoring three-phase electrical parameters and indicating detected fault conditions.

> **Implementation note:** This repository documentation is based on the supplied project report. The report contains differences between the proposed voltage-monitoring architecture and the Arduino source code, which measures current using four ACS712 inputs. These differences are called out below. Do not treat the prototype as a certified transmission-line protection device.

## Overview

The project explores automated monitoring of a three-phase supply (R, Y and B) to identify abnormal conditions and provide local indications. The report describes an Arduino UNO as the main controller, a 16×2 LCD, relay control, a buzzer and an ESP8266/NodeMCU communication interface.

The supplied Arduino code specifically defines four ACS712 current-sensor inputs (neutral and three phases), calculates RMS current, classifies current-triggered conditions, estimates a distance category from current thresholds, updates an I2C LCD, drives a common relay-control output and sends JSON over a software serial link.

## Problem statement

Voltage fluctuations and phase faults in three-phase systems can damage equipment and interrupt supply. The project aims to reduce dependence on manual observation by monitoring electrical parameters and indicating abnormal conditions.

## Objectives

- Monitor three-phase electrical conditions.
- Identify abnormal phase conditions using programmed thresholds.
- Display system/fault status locally.
- Provide audible and relay outputs during a detected fault.
- Explore serial communication with an ESP8266-based monitoring node.

## Implemented in the supplied Arduino code

- RMS calculation from four analog ACS712 inputs.
- Current threshold-based fault classification.
- Fault-state latching until a `RESET` command is received over the software serial interface.
- 16×2 I2C LCD status output.
- Buzzer indication.
- A shared relay output.
- Periodic JSON transmission over SoftwareSerial.

## Described in the report but not demonstrated as completed

- Three-phase voltage sensing and calibrated over/under-voltage detection.
- ESP8266 Wi-Fi/cloud dashboard or mobile notifications.
- GPS-based geographical location.
- Verified fault-distance measurement.
- Independently controlled isolation of each phase.
- Validated fault detection under varying test conditions.

## Hardware

| Component | Role in report | Evidence / qualification |
|---|---|---|
| Arduino UNO (ATmega328P) | Main controller | Specified in report |
| ACS712 current sensors | Current measurement | Four inputs explicitly defined in supplied code; exact board variant should be confirmed |
| Step-down transformers, 12 V, 0.8 A | Isolation and voltage reduction | Three units described in hardware chapter |
| Voltage sensor modules | Phase-voltage measurement | Described in report; not represented by the supplied A0–A3 code |
| Relay modules | Load switching/isolation | Code uses one shared control output |
| 16×2 LCD, I2C address 0x27 | Local status display | Defined in code |
| Buzzer | Audible indication | Pin 13 in code |
| ESP8266 / NodeMCU | Serial/Wi-Fi interface | SoftwareSerial pins defined; Wi-Fi firmware not included in report excerpt |
| LEDs | Visual phase status | Described in hardware/methodology |
| Push button | Reset/test | Described in component list; no button pin appears in supplied code |

See [HARDWARE.md](HARDWARE.md) for qualifications and [SOFTWARE.md](SOFTWARE.md) for code behaviour.

## System architecture

### Code-level architecture

```text
ACS712 current sensors (Neutral, R, Y, B)
                 |
              A0–A3
                 |
             Arduino UNO
       +---------+----------+
       |         |          |
   I2C LCD   Buzzer D13  Relay D7
       |
 SoftwareSerial (RX 9, TX 10)
       |
 ESP8266 / NodeMCU (receiver firmware not supplied)
```

### Report-level proposed architecture

The report also describes a voltage-monitoring path using three step-down transformers, voltage sensor modules, an Arduino UNO, display/indicators and optional ESP8266/GPS communication. This is a proposed/documented architecture and should not be conflated with the supplied current-sensing code.

## Diagrams

- [Report block diagram](hardware/diagrams/BLOCK_DIAGRAM.md)
- [Circuit and wiring status](hardware/diagrams/CIRCUIT_DIAGRAM.md)

The report includes a conceptual block diagram (printed page 20) and a flowchart (printed page 24). A verified, readable circuit schematic with exact wiring is not provided in the extracted implementation details.

## Working principle (as represented in the supplied code)

1. The Arduino samples the four current-sensor analog inputs.
2. It estimates the midpoint from 20 readings, then computes RMS over 150 samples.
3. RMS current is calculated using the code's configured ACS712 sensitivity.
4. Phase-current thresholds are checked against `PICKUP_CURRENT`.
5. A fault category and affected phase combination are assigned.
6. A distance category is selected from the maximum phase current using fixed thresholds.
7. The LCD, buzzer and shared relay output are updated.
8. A JSON record is sent periodically over SoftwareSerial.
9. A `RESET` command clears the latched fault state.

This describes code logic, not experimentally verified fault-location accuracy.

## Software and tools

- Arduino IDE
- Arduino C/C++
- `Wire.h`
- `LiquidCrystal_I2C.h`
- `SoftwareSerial.h`
- Arduino UNO board support package

Exact library versions and ESP8266 receiver firmware are not specified.

## Setup

Start with a low-voltage, isolated bench prototype only. Do not connect this student prototype directly to live transmission or mains conductors.

1. Install Arduino IDE.
2. Select the correct Arduino UNO board and serial port.
3. Install the `LiquidCrystal_I2C` library compatible with the included API.
4. Obtain the original, complete Arduino sketch from the project team. The report's printed code should be checked for transcription/formatting errors before compilation.
5. Verify all sensor and output wiring against the actual built circuit; the report does not provide a complete pin-by-pin wiring table.
6. Confirm the LCD I2C address (the code uses `0x27`).
7. Upload the sketch and open Serial Monitor at 9600 baud.
8. Test only with an isolated, current-limited low-voltage setup and known safe test conditions.

See [SETUP.md](SETUP.md).

## Results and demonstration

The report's results section (printed page 58) records successful initial circuit connection, power-supply verification, LCD output and stable initial power-up. It explicitly states that the sensors had not been tested with varying input and that fault detection had not yet been observed at that stage.

No validated fault-classification accuracy, response-time measurement or physical fault-distance result is reported. Do not advertise these as measured results.

Add genuine photographs/videos under `images/` when available.

## Applications discussed in the report

- Educational three-phase system demonstrations.
- Laboratory power monitoring.
- Prototype exploration for industrial and distribution monitoring.

These are potential application areas, not evidence of field deployment or certification.

## Limitations

- The report's voltage-sensing description conflicts with the current-sensing implementation in the supplied code.
- The code's distance output is a threshold-derived estimate and is not validated as a physical fault-location method.
- The relay bank is controlled together from one pin; independent phase isolation is not implemented in the supplied code.
- ESP8266 receiver/Wi-Fi firmware and cloud integration are not supplied.
- Sensor calibration and varying-input fault tests are not documented.
- The prototype is not specified or certified for high-voltage operation.

## Future scope

The report proposes IoT integration, AI-assisted prediction/classification, 5G or LoRa communication and smart-grid integration. These are future enhancements, not current repository features.

## Repository documentation

- [Project report summary](PROJECT_REPORT_SUMMARY.md)
- [Hardware](HARDWARE.md)
- [Software](SOFTWARE.md)
- [Setup](SETUP.md)
- [Testing](TESTING.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)
- [License recommendation](LICENSE)

## References

The report lists 15 literature references in its Chapter 7. Full bibliographic metadata, DOI/URLs and publication details are not consistently supplied. See the report's printed pages 14–17 and 65 before citing these works externally.

## Author information

**Project team:** [Information not provided in the extracted report content]  
**Institution / department:** [Information not provided]  
**Guide:** [Information not provided]  
**Contact / GitHub profile:** [Add verified public profile]
