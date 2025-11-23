Driver Safety System: Alcohol Detection with Engine Lock & SMS Alerts

A complete IoT safety project that detects alcohol using an MQ-3 sensor and prevents engine start by locking the ignition when alcohol levels exceed a safe threshold. The system uses an Arduino, MQ-3 sensor, LED, buzzer and a SIM800L GSM module to send SMS alerts to a designated phone number.

🔧 Features

MQ-3 alcohol detection

Automatic engine lock when alcohol detected

Buzzer & LED warning indicators

SMS alert notification via SIM800L GSM module

Serial monitoring for real-time sensor readings

📦 Hardware Required

Arduino Uno (or compatible)

MQ-3 Alcohol Sensor

SIM800L GSM module (with active SIM and SMS credit)

Push-button (engine start switch)

LED (with resistor)

Piezo buzzer

Breadboard and jumper wires

Stable power supply for SIM800L (4V regulated capable of 2A bursts)

Optional: logic level shifter or resistive voltage divider for TX/RX

🔌 Pin Connections (w/ SIM800L)

Arduino ↔ Component

D2 — Push button (INPUT_PULLUP)

D9 — LED (with 220Ω resistor to ground)

D6 — Buzzer

A1 — MQ-3 analog output

D7 — Arduino TX (to SIM800L RX) via level shifter or voltage divider

D8 — Arduino RX (to SIM800L TX)

SIM800L

VCC — External 4V power supply (do NOT power from Arduino 5V)

GND — Common ground with Arduino

TX — Connect to Arduino D8 (Arduino RX)

RX — Connect to Arduino D7 (Arduino TX) through a level shifter or voltage divider

Antenna — Attach SMA or wire antenna for better signal