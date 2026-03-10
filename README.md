# 🎯 Advanced Motion Detection Alert & Surveillance System

Welcome to the **Motion Detection Alert and Surveillance System** repository! 🚨📡  
This is an embedded systems project built using an **ESP32**, simulated in **Wokwi**, that detects motion and triggers alerts in real time.

👉 Project Demo Link: https://wokwi.com/projects/457987700624403457  
📁 GitHub Repo: https://github.com/suryanebjk-dot/motion_detection.git

---

## 🧠 **Aim**

To design and simulate a motion-sensitive alert system using an ESP32 microcontroller and a PIR sensor, which provides instant audio and visual alerts upon detecting movement — ideal for basic surveillance and security purposes.

---

## 🧩 **Project Overview**

This system continuously monitors an area using a **PIR motion sensor** 👁️. When motion is detected:

✔ A **buzzing alert** sounds  
✔ A **visual LED indicator** turns ON  
✔ A message appears in the **Serial Monitor** 💻

All logic is implemented on the **ESP32** microcontroller and simulated in the **Wokwi** platform.

---

## 📦 **Components Used**

| Component | Quantity | Purpose |
|-----------|----------|---------|
| ESP32 Dev Board 🤖 | 1 | Main controller |
| PIR Motion Sensor 👁️ | 1 | Detects motion |
| LED 🔴 | 1 | Visual alert |
| 220Ω Resistor | 1 | Protects LED |
| Active Buzzer 🔔 | 1 | Audible alert |
| Breadboard + Jumper Wires | — | Connections |

---

## 🔌 **Connections**

- **PIR Sensor**
  - VCC → 5V  
  - GND → GND  
  - OUT → GPIO 13

- **Buzzer**
  - + → GPIO 12  
  - − → GND

- **LED**
  - Anode (+) → GPIO 14 (via 220Ω resistor)  
  - Cathode (−) → GND

---

## 💻 **Code**

Below is the working Arduino code used for the ESP32 simulation:

```cpp
#define PIR_PIN   13
#define BUZZER    12
#define LED_PIN   14

void setup() {
  pinMode(PIR_PIN, INPUT);
  pinMode(BUZZER, OUTPUT);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  int motionState = digitalRead(PIR_PIN);

  if (motionState == HIGH) {
    Serial.println("⚠️ Motion Detected!");
    digitalWrite(BUZZER, HIGH);
    digitalWrite(LED_PIN, HIGH);
    delay(3000);
  } 
  else {
    digitalWrite(BUZZER, LOW);
    digitalWrite(LED_PIN, LOW);
  }
}
