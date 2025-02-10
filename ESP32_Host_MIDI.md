```markdown
# ESP32_Host_MIDI - GitHub Wiki Documentation 🎹📡

## Overview

**ESP32_Host_MIDI** is an Arduino library designed for handling **USB MIDI** and 
**BLE MIDI** communication using the ESP32 (especially ESP32-S3). This library allows:

- Receiving MIDI messages from USB devices (acting as a USB Host).
- Sending and receiving MIDI messages over Bluetooth Low Energy (BLE).
- Displaying received MIDI messages on a **Lilygo T-Display S3** using **LovyanGFX**.
- Generating audio output via the **PCM5102A DAC**.

The library is modular, making it adaptable to different hardware configurations.

## 📂 File Structure
### **1. Source Files (`src/`)**
These files contain the core implementation of the library.

#### **ESP32_Host_MIDI.h / ESP32_Host_MIDI.cpp**
Handles **USB MIDI communication**.
##### **Key Functions**

```

```cpp
void begin();
```

> Initializes the USB Host and registers the client.


```cpp
void task();
```
> Processes USB events and submits data transfers.


```cpp
virtual void onMidiMessage(const uint8_t *data, size_t length);
```
> Virtual function triggered when a MIDI message is received. It must be **overridden** to handle messages.


#### **ESP32_BLE.h / ESP32_BLE.cpp**
Implements a **BLE MIDI Server**, enabling the ESP32 to communicate over **Bluetooth Low Energy**.
##### **Key Functions**

```cpp
void begin();
```
> Initializes the BLE MIDI Server and advertises its service.

```cpp
void task();
```
> Handles periodic BLE events.

```cpp
void setMidiMessageCallback(MIDIMessageCallback cb);
```
> Registers a callback function to process received MIDI messages.

```cpp
void sendMidiMessage(const uint8_t* data, size_t length);
```
> Sends a MIDI message via BLE to connected devices.

#### **MIDI_handler.h / MIDI_handler.cpp**
Provides static functions for interpreting **raw MIDI data** in multiple formats.
##### **Key Functions**
```cpp
std::string getRawFormat(const uint8_t* data, size_t length);
```
> Returns a **raw MIDI message format** (`[0x09, 0x90, 0x3C, 0x64]`).

```cpp
std::string getShortFormat(const uint8_t* data, size_t length);
```
> Converts the message into a **short readable format** (`"90 3C 64"`).

```cpp
std::string getMessageFormat(const uint8_t* data, size_t length);
```
> Determines the **MIDI message type** (`"NoteOn"`, `"NoteOff"`, `"Control Change"`).

```cpp
std::string getNoteSoundOctave(const uint8_t* data, size_t length);
```
> Converts a MIDI note number into a **note name with octave** (e.g., `"C5"`).

#### **T-DISPLAY-S3 PINS - ESP32_Host_MIDI_Config.h**

Contains **pin definitions** and hardware configurations:
```cpp

#define USB_DP_PIN   19
#define USB_DN_PIN   18

// Configurações para o display T-Display S3
#define TFT_CS_PIN    6
#define TFT_DC_PIN    16
#define TFT_RST_PIN   5
#define TFT_BL_PIN    38

#define I2S_BCK_PIN        11   // Conectado ao BCK do PCM5102A
#define I2S_WS_PIN         13   // Conectado ao LRCK do PCM5102A
#define I2S_DATA_OUT_PIN   12   // Conectado ao DIN do PCM5102A

#define PIN_POWER_ON 15

#define PIN_BUTTON_1 0
#define PIN_BUTTON_2 14
#define PIN_BAT_VOLT 4

#define PIN_IIC_SCL 17
#define PIN_IIC_SDA 18

```

### **2. Example Files (`examples/T-Display-S3/`)**
These files demonstrate how to use the library.

#### **ESP32_Host_MIDI.ino**
A **full implementation** that integrates:
- **USB MIDI Reception**
- **BLE MIDI Reception**
- **Data interpretation via MIDI_Handler**
- **Displaying messages on the T-Display S3**

#### **ESP32_PCM5102A_MIDI.h / ESP32_PCM5102A_MIDI.cpp**
Handles **MIDI audio output** using a **PCM5102A DAC**.
##### **Key Functions**
```cpp
void begin();
```
> Initializes the **I2S** for PCM5102A.

```cpp
void playNote(uint8_t note, uint8_t velocity);
```
> Generates a **sound signal** for the given MIDI note and velocity.

```cpp
void stopNote();
```
> Stops the **active note**.

#### **displayhandler.h / displayhandler.cpp**
Manages the **T-Display S3 output** using **LovyanGFX**.
##### **Key Functions**
```cpp
void init();
```
> Initializes the **display settings**.

```cpp
void printMidiMessage(const char* message, float frequency, int amplitude);
```
> Displays **MIDI message details** on screen.

```cpp
void clear();
```
> Clears the display.

### **3. Images (`examples/T-Display-S3/images/`)**
Contains images showing the project in action:
- `ESP32_Host_MIDI_1.jpeg`
- `ESP32_Host_MIDI_2.jpeg`

## 🚀 Installation & Usage
### **1️⃣ Installation**
1. **Download and install** the **ESP32 Arduino Core**.
2. **Clone this repository** or **download the ZIP**.
3. **Add the library** to your Arduino IDE via:
   - `Sketch > Include Library > Add .ZIP Library`
4. **Select ESP32-S3** as the target board.

### **2️⃣ Basic Example Usage**
1. **Connect your ESP32-S3 via USB**.
2. **Upload the example sketch** from `examples/T-Display-S3/ESP32_Host_MIDI.ino`.
3. **Monitor Serial Output** for MIDI messages.

## 📢 Contribution
Feel free to contribute to this project by:
- Submitting issues.
- Creating pull requests with improvements.
- Sharing feedback.

## 📌 Summary
The **ESP32_Host_MIDI** library provides a powerful way to handle **MIDI communication** via USB and BLE on ESP32 devices. Whether you want to **route MIDI messages**, **display MIDI data**, or **generate sound**, this library is a **complete solution** for ESP32-based MIDI projects.

🚀 **Enjoy MIDI development with ESP32!** 🎶
```

