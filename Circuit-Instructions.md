### Getting Started with the ESP8266
#### Software Setup
1. Download and install the Arduino IDE ([click here to access the download link](https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE))
2. Open the Arduino IDE and navigate to Settings/Preferences
3. Paste ```https://arduino.esp8266.com/stable/package_esp8266com_index.json``` into the Additional Boards Manager URLs box
#### Hardware Setup
1. Go to Tools > Board > Boards Manager
2. Search for espP8266 and install the package by ESP8266 Community
3. Connect your ESP8266 board to your computer using a micro-usb cable
4. Select the port connected to your board from the "Select Board" drop-down list (it should be a usbserial port)
5. In the pop-up window, select "NodeMCU 1.0 (ESP-12E Module)" under "BOARDS" and select the port connected to your board under "PORTS"
6. Press the left arrow "Upload" button
#### Test the ESP8266 
1. Go to File > Examples > ESP8266 > Blink
2. Click uplaod
3. Confirm on the ESP8266 is blinking
### Building the Circuit

The diagram below shows the breadboard layout on the left and the external components on the right. Each unnumbered line between two breadboard holes represents a solid-core wire. The green numbers show which jumper wire ends plug together.

<img alt="Circuit diagram showing the breadboard wiring and numbered connections to the binding posts, potentiometer, and pushbuttons" src="https://github.com/user-attachments/assets/43176b6f-fa30-4e97-8a9e-234aebca25f5" />

#### 1. Solder the solid-core wires

Disconnect the ESP8266 from USB before soldering. Position the ESP8266 and L9110H as shown in the diagram and solder them to the breadboard. Then install one solid-core wire for each row in the table below.

Coordinates such as `A14` identify the hole where the **wire end** is soldered. For a bus connection, use the bus hole aligned with the indicated column.

| Wire color | Start point | End point |
|---|---|---|
| Pink | ESP8266 3V3 (A1) | Lower + bus, column 1 |
| Black | ESP8266 GND (A2) | Lower − bus, column 2 |
| Black | ESP8266 GND (A9) | Lower − bus, column 9 |
| Black | ESP8266 GND (J2) | Upper − bus, column 2 |
| Black | ESP8266 GND (J6) | Upper − bus, column 6 |
| Pink | Lower + bus, column 29 | Upper + bus, column 29 |
| Black | Lower − bus, column 30 | Upper − bus, column 30 |
| Pink | Upper + bus, column 19 | L9110H VCC (J19) |
| Pink | Upper + bus, column 20 | L9110H VCC (J20) |
| Black | L9110H GND (A18) | Lower − bus, column 18 |
| Black | L9110H GND (A21) | Lower − bus, column 21 |
| Yellow | ESP8266 D1 (A14) | L9110H IA (A19) |
| Blue | ESP8266 D2 (A13) | L9110H IB (A20) |

#### 2. Attach the motor output wires

Use male-to-female jumper wires on the breadboard. Solder the male end to the listed hole and leave the female end free to connect to the corresponding component wire. Start with **wires 1 and 2** so you can test the motor before attaching the remaining wires.

| Jumper | Wire color | Breadboard endpoint | External endpoint (as drawn) |
|---|---|---|---|
| 1 | Pink | L9110H OB (J18) | Left binding post |
| 2 | Black | L9110H OA (J21) | Right binding post |
| 3 | Black | Upper − bus, column 14 | Potentiometer, left terminal (GND) |
| 4 | Purple | ESP8266 A0 (J15) | Potentiometer, center terminal (wiper) |
| 5 | Pink | Upper + bus, column 16 | Potentiometer, right terminal (3.3 V) |
| 6 | Black | Lower − bus, column 5 | Upper pushbutton, left terminal |
| 7 | Blue | ESP8266 D7 (A6) | Upper pushbutton, right terminal |
| 8 | Yellow | ESP8266 D6 (A7) | Lower pushbutton, left terminal |
| 9 | Black | Lower − bus, column 8 | Lower pushbutton, right terminal |

> [!NOTE]
> **Optional motor test.** Connect wire 1 to one terminal of a toy motor and wire 2 to the other, as shown below.
>
> <img alt="Toy motor with one jumper wire connected to each motor terminal" src="https://github.com/user-attachments/assets/e22346b9-339f-4fbe-adb8-58065558564e" />
>
> Reconnect the ESP8266 to USB and upload the following sketch. The motor should run for 5 seconds in one direction, pause for 2 seconds, then run for 5 seconds in the opposite direction. The cycle repeats with a 2-second pause after each run.
>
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
> ```
>
> After the test, disconnect USB and remove the toy motor before continuing.

#### 3. Attach the remaining breadboard jumper wires

Solder the male ends of wires **3–9** to the breadboard endpoints listed in the jumper table.

#### 4. Wire the external components

Use male-to-male jumper wires for the external components. Attach one end to the component as described below. The free end will plug into the matching female jumper on the breadboard.

1. **Binding posts (wires 1 and 2).** Solder one jumper wire to each binding post. As shown in the circuit diagram, the left post connects to wire 1 (OB) and the right post connects to wire 2 (OA).

   <img alt="Jumper wires soldered to the binding posts" src="https://github.com/user-attachments/assets/a7583ec3-6910-4ee4-ad97-bec6382b7dc7" />

2. **Potentiometer (wires 3–5).** Hold the potentiometer with the shaft facing you and the three terminals pointing down. From left to right, solder one jumper wire to each terminal for **3 (GND)**, **4 (A0, wiper)**, and **5 (3.3 V)**.

   <img alt="Potentiometer with a jumper wire soldered to each terminal" src="https://github.com/user-attachments/assets/a3a92940-721d-40bf-a030-1a024a674e49" />

3. **Pushbuttons (wires 6–9).** Loosen each terminal screw, insert one end of a jumper wire, and retighten the screw. Use wires **6 and 7** for the upper pushbutton in the diagram and wires **8 and 9** for the lower pushbutton.

   <img alt="Pushbuttons with jumper wires attached to the screw terminals" src="https://github.com/user-attachments/assets/d1dc0505-55bf-42ca-a006-cc8710f372ec" />

Plug each component wire into the breadboard jumper with the same number.


