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
The diagram below shows the breadboard layout on the left and the external components on the right. The unnumbered colored lines that run between holes on the breadboard represent solid-core wires. The green numbers identify jumper wire ends that plug together.
<img alt="circuit diagram" src="https://github.com/user-attachments/assets/43176b6f-fa30-4e97-8a9e-234aebca25f5" />

1. Solder the ESP8266, L9110H, and all solid-core wire connections to the breadboard before attaching the numbered jumper wires.
2. Solder male-to-female jumper wires 1 and 2 to the breadboard, such that the male end soldered to the breadboard. These should connect to OA and OB pins of the L9110H H-bridge.
> [!NOTE]
> To test the circuit at this stage, connect a toy motor to the jumper wires extending from the OA and OB pins of the L9110H H-bridge, with one wire connected to each motor terminal.
> <img alt="motorconnected" src="https://github.com/user-attachments/assets/e22346b9-339f-4fbe-adb8-58065558564e" />
Then, upload the following code to the ESP8266. The motor should alternate between directions every 5 seconds, with a 2-second pause between rotations. 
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
3. Solder the remaining jumper wires (3–9) to the breadboard. All jumpers soldered to the breadboard should be male-to-female jumper wires, with the male end soldered to the breadboard.
4. Solder a male-to-male jumper wire to each binding post. <img alt="binding posts" src="https://github.com/user-attachments/assets/a7583ec3-6910-4ee4-ad97-bec6382b7dc7" />

5. Solder a male-to-male jumper wire to each of the three potentiometer terminals. With the potentiometer shaft facing you (as pictured below), connect the left terminal to GND, the center terminal (wiper) to the analog input, and the right terminal to 3.3 V. <img alt="potentiometer" src="https://github.com/user-attachments/assets/a3a92940-721d-40bf-a030-1a024a674e49" />

6. Attach a male-to-male jumper wire to each pushbutton screw terminal by loosening the screw, inserting one end of the jumper wire, and retightening the screw to secure it. <img alt="buttons" src="https://github.com/user-attachments/assets/d1dc0505-55bf-42ca-a006-cc8710f372ec" />




