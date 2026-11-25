### Building the Circuit
<img alt="circuit_diagram" src="https://github.com/user-attachments/assets/3ee1a514-5dc7-4940-b060-74fb5d07fb57" />


1. Solder the ESP8266 to the breadboard
2. Solder the L9110H to the breadboard
> [!NOTE]
> To test the circuit at this stage, connect a toy motor to the jumper wires extending from the OA and OB pins of the L9110H H-bridge, with one wire connected to each motor terminal; then, upload the following code to the ESP8266. The motor should alternate between directions every 5 seconds, with a 2-second pause between rotations. 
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
3. Solder jumper wires to the breadboard. All jumpers soldered to the breadboard should be male-to-female jumper wires, with the male end soldered to the breadboard.
4. Attach male-to-male jumper wires to each pushbutton screw terminal: unscrew the terminals, insert one end into the terminal, re-screw. 
5. Solder male-to-male jumper wires to the potentiometer. Looking at the potentiometer from the top down, from left to right,