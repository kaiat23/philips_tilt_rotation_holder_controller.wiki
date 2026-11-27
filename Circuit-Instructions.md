## Getting Started with the ESP8266
### Software Setup
1. Download and install the Arduino IDE ([click here to access the download link](https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE))
2. Open the Arduino IDE and navigate to Settings/Preferences
3. Paste ```https://arduino.esp8266.com/stable/package_esp8266com_index.json``` into the Additional Boards Manager URLs box
### Hardware Setup
1. Go to Tools > Board > Boards Manager
2. Search for espP8266 and install the package by ESP8266 Community
3. Connect your ESP8266 board to your computer using a micro-usb cable
4. Select the port connected to your board from the "Select Board" drop-down list (it should be a usbserial port)
5. In the pop-up window, select "NodeMCU 1.0 (ESP-12E Module)" under "BOARDS" and select the port connected to your board under "PORTS"
6. Press the left arrow "Upload" button
### Test the ESP8266 
1. Go to File > Examples > ESP8266 > Blink
2. Click uplaod
3. Confirm on the ESP8266 is blinking
## Building the Circuit

The diagram below shows the breadboard layout on the left and the external components on the right. Each unnumbered line between two breadboard holes represents a solid-core wire. Each green number corresponds to a jumper wire and indicates which jumper wire ends plug together.

<img alt="Circuit diagram showing the breadboard wiring and numbered connections to the binding posts, potentiometer, and pushbuttons" src="https://github.com/user-attachments/assets/43176b6f-fa30-4e97-8a9e-234aebca25f5" />

### 1. Solder the integrated circuits
Disconnect the ESP8266 from USB before soldering. Position the ESP8266 and L9110H as shown in the diagram and solder them to the breadboard. 
### 2. Solder the solid-core wires
For each row in the table below, cut a piece of solid-core wire to fit between the two listed endpoints. Strip both ends, insert them into the indicated holes, and solder them in place.
| Wire color | Start point | End point |
|---|---|---|
| Red | ESP8266 3V3 (A1) | Lower + bus, column 1 |
| Black | ESP8266 GND (A2) | Lower − bus, column 2 |
| Black | ESP8266 GND (A9) | Lower − bus, column 9 |
| Black | ESP8266 GND (J2) | Upper − bus, column 2 |
| Black | ESP8266 GND (J6) | Upper − bus, column 6 |
| Red | Lower + bus, column 29 | Upper + bus, column 29 |
| Black | Lower − bus, column 30 | Upper − bus, column 30 |
| Red | Upper + bus, column 19 | L9110H VCC (J19) |
| Red | Upper + bus, column 20 | L9110H VCC (J20) |
| Black | L9110H GND (A18) | Lower − bus, column 18 |
| Black | L9110H GND (A21) | Lower − bus, column 21 |
| Yellow | ESP8266 D1 (A14) | L9110H IA (A19) |
| Blue | ESP8266 D2 (A13) | L9110H IB (A20) |

The photo below shows the board with all solid-core wires installed.
<img alt="withsolidcorev2" src="https://github.com/user-attachments/assets/03b54a21-bc48-446e-9b25-319dc73883b1" />

### 3. Attach the motor output wires

Solder the male ends of jumper wires **1** and **2** to the breadboard as shown below. Leave the female ends free.

| Jumper | Wire color | Breadboard endpoint | External endpoint |
|---|---|---|---|
| 1 | Red | L9110H OB (J18) | Positive binding post |
| 2 | Black | L9110H OA (J21) | Negative binding post |

> [!TIP]
> **Optional motor test.** At this stage, you can check that the motor runs in both directions before wiring the remaining components. With USB disconnected, connect wire **1** to one terminal of a toy motor and wire **2** to the other.
>
> <img alt="Toy motor with one jumper wire connected to each terminal" src="https://github.com/user-attachments/assets/e22346b9-339f-4fbe-adb8-58065558564e" />
>
> Reconnect the ESP8266 to USB and upload the sketch below. The motor should run in one direction for 5 seconds, pause for 2 seconds, then run in the opposite direction for 5 seconds. After another 2-second pause, the cycle should repeat.
> ```cpp
> void setup() {
>   pinMode(D1, OUTPUT);
>   pinMode(D2, OUTPUT);
>   digitalWrite(D1, LOW);
>   digitalWrite(D2, LOW);
> }
>
> void loop() {
>   digitalWrite(D1, HIGH);
>   delay(5000);
>   digitalWrite(D1, LOW);
>   delay(2000);
>
>   digitalWrite(D2, HIGH);
>   delay(5000);
>   digitalWrite(D2, LOW);
>   delay(2000);
> }
>```

### 4. Attach the remaining jumper wires

With USB disconnected, solder the male end of each male-to-female jumper wire **3–9** to the breadboard location listed below. Leave the female ends free for now. 

| Jumper | Wire color | Breadboard endpoint | External endpoint |
|---|---|---|---|
| 3 | Black | Upper − bus (GND), column 14 | Potentiometer |
| 4 | Purple | ESP8266 A0 (J15) | Potentiometer (wiper) |
| 5 | Red | Upper + bus (3.3 V), column 16 | Potentiometer |
| 6 | Black | Lower − bus (GND), column 5 | Pushbutton 1 |
| 7 | Blue | ESP8266 D7 (A6) | Pushbutton 1 |
| 8 | Yellow | ESP8266 D6 (A7) | Pushbutton 2 |
| 9 | Black | Lower − bus (GND), column 8 | Pushbutton 2 |

### 5. Wire the external components

Use male-to-male jumper wires for the external components. Attach one end to the component as described below. The free end will plug into the matching female jumper on the breadboard.

#### a. Binding posts (wires 1 and 2)

Solder one jumper wire to each binding post. As shown in the circuit diagram, the left post connects to wire 1 (OB) and the right post connects to wire 2 (OA).

<img alt="Jumper wires soldered to the binding posts" src="https://github.com/user-attachments/assets/a7583ec3-6910-4ee4-ad97-bec6382b7dc7" />

#### b. Potentiometer (wires 3–5)

Hold the potentiometer with the shaft facing you and the terminals pointing down. Solder one jumper wire to each terminal. From left to right, connect them to **3 (GND)**, **4 (A0, wiper)**, and **5 (3.3 V)**.

<img alt="Potentiometer with a jumper wire soldered to each terminal" src="https://github.com/user-attachments/assets/a3a92940-721d-40bf-a030-1a024a674e49" />

#### c. Pushbuttons (wires 6–9)

Loosen each terminal screw, insert one end of a jumper wire, and retighten the screw.

<img alt="Pushbuttons with jumper wires attached to the screw terminals" src="https://github.com/user-attachments/assets/d1dc0505-55bf-42ca-a006-cc8710f372ec" />

### 6. Upload the code

Download one of the following sketches, depending on whether you want to enable Wi-Fi control:
   - [InPlaneRotationControl.ino](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/InPlaneRotationControl.ino) — Manual and Wi-Fi control.
   - [InPlaneRotationManual.ino](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/InPlaneRotationManual.ino) — Manual control only.

Then, open the sketch in the Arduino IDE, reconnect the ESP8266 to your computer via USB, and upload the sketch to the ESP8266.

> [!TIP]
> **Recommended controller test.** With USB disconnected, connect the jumper wires wires 3–9 to their corresponding external components, as shown in the circuit diagram. Connect wires **1** and **2** directly to the toy motor used in the earlier motor test rather than to the binding posts.
>
> Reconnect the ESP8266 to USB and verify that you can control the direction and speed of the motor using the pushbuttons and potentiometer. If you uploaded the Wi-Fi-enabled sketch, also test the web interface. Refer to the [Using the Controller](https://github.com/kaiat23/philips_tilt_rotation_holder_controller#using-the-controller) section of the project README for an overview of the manual and Wi-Fi controls.

Before proceeding to [Project Box Assembly](Project-Box-Assembly), disconnect the ESP8266 from USB and unplug all jumper wire connections between the breadboard and the external components.