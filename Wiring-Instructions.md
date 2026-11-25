### Building the 
<img width="1412" height="798" alt="circuit_diagram" src="https://github.com/user-attachments/assets/ddba3224-0f48-4ec7-af20-07257dd6b700" />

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