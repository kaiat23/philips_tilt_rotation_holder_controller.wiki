## Creating the box

### 1. 3D print the box components

Download the two STL files linked below and print one copy of each.

- [box_sides.stl](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/box_sides.stl)
- [box_top_and_bottom.stl](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/box_top_and_bottom.stl)

STEP files are also provided for those who wish to modify the box design:
- [box_sides.step](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/box_sides.step)
- [box_top_and_bottom.step](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/box_top_and_bottom.step)

> [!NOTE]
> If you do not have access to a 3D printer, the box components can alternatively be fabricated by machining using the provided STEP files as a reference. Commercial project box enclosures are also readily available on Amazon and can be adapted by drilling holes to accommodate the panel-mounted components.

### 2. Tap screw holes
Using an M2.5 hand tap, cut threads into the four pilot holes indicated in the figure above. Keep the tap perpendicular to the surface and turn it slowly, periodically backing it out to clear accumulated plastic debris. Avoid applying excessive force, as this may damage the printed part. Tapping fluid is not needed.

## Assembling the top
### 1. Mount components to the top
Insert the potentiometer from what will become the inside of the box into the smallest hole . Put the washer on, then the nut. Tighten with the 10mm wrench. The nut and washer should be on the outside of the box
Put both buttons in from the outside in. And then there should be a nut on what will be the inside for each. Hand tighten the nut
<img alt="top_assembled" src="https://github.com/user-attachments/assets/347b2083-83fb-4dba-a42e-97ee136fa695" />

### 2. Attach the potentiometer knob
Place the potentiometer knob on top of the potentiometer and tighten the slug with the M2 hex wrench until firmly affixed
<img alt="potentiometer_knob" src="https://github.com/user-attachments/assets/e29a854b-b1af-4d81-bd68-940c908fbce0" />

### 3. Connect wires (3-9) to the corresponding components
secure with electrical tape
This picture shows what it looks like when its fully connected
<img alt="top_connected" src="https://github.com/user-attachments/assets/aa4258b7-e792-4560-bf40-efc788ff298a" />

This picture is the circuit diagram:
<img alt="Circuit diagram showing the breadboard wiring and numbered connections to the binding posts, potentiometer, and pushbuttons" src="https://github.com/user-attachments/assets/43176b6f-fa30-4e97-8a9e-234aebca25f5" />

| Jumper | Wire color | Breadboard endpoint | External endpoint |
|---|---|---|---|
| 3 | Black | Upper − bus (GND), column 14 | Potentiometer |
| 4 | Purple | ESP8266 A0 (J15) | Potentiometer (wiper) |
| 5 | Red | Upper + bus (3.3 V), column 16 | Potentiometer |
| 6 | Black | Lower − bus (GND), column 5 | Pushbutton 1 |
| 7 | Blue | ESP8266 D7 (A6) | Pushbutton 1 |
| 8 | Yellow | ESP8266 D6 (A7) | Pushbutton 2 |
| 9 | Black | Lower − bus (GND), column 8 | Pushbutton 2 |

## Assembling the sides
<img alt="side panel" src="https://github.com/user-attachments/assets/b114194f-ef15-426f-b5c9-29ea686ee110" />
<img alt="side connected" src="https://github.com/user-attachments/assets/3b4fd45d-1612-4c41-821d-acef2d93746d" />


## Final construction
<img alt="before bottom" src="https://github.com/user-attachments/assets/079d805b-2534-4ed3-9dad-13ac0b30b674" />


