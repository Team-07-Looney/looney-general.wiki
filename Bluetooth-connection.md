# Guide on how to establish the bluetooth (BLE) connection between the app and the Arduino
# Setting up the Arduino
While developing the project we established a connection with two Arduino boards - the Arduino R4 WiFi and the Arduino Uno. The latter is the harder one to establish connection with, but it is doable nonetheless.

## Arduino R4 WiFi
### The board configuration
Luckily the Arduino R4 board has a bluetooth so no external module is needed. So the only thing needed is the Arduino R4 Wifi board.
<img width="278" alt="image" src="https://github.com/Team-07-Looney/looney-general/assets/77020646/8dd09129-d131-44c9-b32a-b5e2cd9807b7">
### The sketch
Even thought the Arduino board has Bluetooth incorporated, it is not "turned on". So a sketch that configures the BLE of the Arduino is needed. The device needs to be configured as a BLE peripheral device. 
```ino
// Configuration for the Arduino R4 WiFi

#include <ArduinoBLE.h>

BLEService customService("ee4e5719-e214-4217-ba3e-c5de249a3b3c");                                           // Custom service UUID
BLEStringCharacteristic dataCharacteristic("66559f85-2ef4-4d2a-b34d-94f875dab6b4", BLERead | BLEWrite, 20);  // Custom characteristic UUID

void setup() {
  Serial.begin(9600);
  // Initialize BLE
  if (!BLE.begin()) {
    Serial.println("starting BLE failed!");
  }

  BLE.setLocalName("ArduinoBLE"); //Name of the BT device
  BLE.setAdvertisedService(customService); 
  customService.addCharacteristic(dataCharacteristic); 
  BLE.addService(customService);
  BLE.advertise();
  Serial.println("Bluetooth device active, waiting for connections...");
}

void loop() {
  BLEDevice central = BLE.central();

  if (central) {
    Serial.print("Connected to central: ");
    Serial.println(central.address());
    while (central.connected()) {
      if (dataCharacteristic.written()) {
        String value = dataCharacteristic.value();

        Serial.print("Received string: ");
        Serial.println(value);
        }
      }
    }
    Serial.print("Disconnected from central: ");
    Serial.println(central.address());
  }
}
```
### Arduino Uno
The Arduino Uno board has no incorporated bluetooth modules 