# Arduino LDR Serial Monitor

## Overview
This project demonstrates how to use an **LDR (Light Dependent Resistor)** with an **Arduino Uno** to measure light intensity.

![ghg](photoreses.png)

The Arduino reads the analog value from the LDR circuit and sends the readings to the **Serial Monitor**.  
This is a great beginner project for learning:
- Analog input
- Voltage divider circuits
- Sensor reading
- Serial communication

---

## Components
- Arduino Uno
- LDR (Photoresistor)
- Resistor
- Breadboard
- Jumper Wires

---

## Wiring

### LDR Circuit
The LDR is used with a resistor to create a **voltage divider**.

#### Connections:
- One side of the **LDR** → **5V**
- Other side of the **LDR** → **A0**
- One side of the **resistor** → **A0**
- Other side of the **resistor** → **GND**

This allows the Arduino to read changing voltage values based on light intensity.

---

## How It Works
- When the amount of light changes, the resistance of the LDR changes.
- This affects the voltage at the connection point.
- Arduino reads that voltage through **A0**.
- The value is printed to the **Serial Monitor**.

Typical analog readings range from:
- **Lower values** in brighter conditions
- **Higher values** in darker conditions  
  *(may vary depending on wiring and component values)*

---

## Code
```cpp
int ldrPin = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int value = analogRead(ldrPin);

  Serial.print("Light Value: ");
  Serial.println(value);

  delay(300);
}
