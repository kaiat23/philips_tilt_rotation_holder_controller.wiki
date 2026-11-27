## Creating the Box

### 1. 3D print the box components

Download the two STL files linked below and print one copy of each.

- [box_sides.stl](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/box_sides.stl)
- [box_top_and_bottom.stl](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/box_top_and_bottom.stl)

STEP files are also provided for those who wish to modify the box design:
- [box_sides.step](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/box_sides.step)
- [box_top_and_bottom.step](https://github.com/kaiat23/philips_tilt_rotation_holder_controller/blob/main/box_top_and_bottom.step)

<img alt="cad breakdown" src="https://github.com/user-attachments/assets/43cf9d3d-2de9-4dff-8140-e9f61bb9d173" />

> [!NOTE]
> If you do not have access to a 3D printer, the box components can alternatively be fabricated by machining using the provided STEP files as a reference. Commercial project box enclosures are also readily available and can be adapted by drilling holes to accommodate the panel-mounted components.

### 2. Tap screw holes
Using an M2.5 hand tap, cut threads into the four pilot holes. Keep the tap perpendicular to the surface and turn it slowly, periodically backing it out to clear accumulated plastic debris. Avoid applying excessive force, as this may damage the printed part. Tapping fluid is not needed.

## Assembling the Top Panel

### 1. Mount the components to the top panel

- **Potentiometer:** Insert the potentiometer through the smallest hole from the inside of the box. Place the washer and then the nut onto the threaded shaft from the outside of the box. Tighten the nut using a 10 mm wrench.
- **Pushbuttons:** Insert both pushbuttons through their respective holes from the outside of the box. Thread the retaining nut onto each pushbutton from the inside of the box and hand-tighten it.
> [!NOTE]
> In the instructions above, the interior-facing side of the top panel refers to the side on which the four screw holes are visible. The opposite side faces the exterior of the box.

The photo below shows the top panel with all three components mounted.

<img alt="Top panel with the potentiometer and pushbuttons mounted" src="https://github.com/user-attachments/assets/347b2083-83fb-4dba-a42e-97ee136fa695" />

### 2. Attach the potentiometer knob

Place the knob onto the potentiometer shaft and tighten the set screw using a 2 mm hex key until the knob is securely attached.

<img alt="Potentiometer with the knob attached" src="https://github.com/user-attachments/assets/e29a854b-b1af-4d81-bd68-940c908fbce0" />

### 3. Connect the jumper wires

With USB disconnected, connect jumper wires **3–9** extending from the breadboard to the corresponding jumper wires extending from the potentiometer and pushbuttons, following the circuit diagram and wiring table below. Wrap each connection individually with electrical tape to insulate it and help prevent accidental disconnection during assembly.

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

The photo below shows the assembled top panel with all jumper wires connected to the breadboard.

<img alt="Assembled top panel with jumper wire connections to the breadboard" src="https://github.com/user-attachments/assets/aa4258b7-e792-4560-bf40-efc788ff298a" />

## Assembling the Side Panels
### 1. Mount the components to the side panel
> [!NOTE]
> The side panels, including the panel with through-holes for mounting components, are symmetrical. Either face can serve as the interior-facing side, but ensure that all components are mounted with the same orientation relative to the interior and exterior of the box.

- **USB extension cable:** Insert the panel-mount USB extension cable through its corresponding hole from the outside of the box. Thread the retaining nut onto the connector from the inside of the box and hand-tighten it.
- **Binding posts:** Insert both binding posts through their respective holes from the outside of the box. From the inside, place the solder lug (with the jumper wire attached), followed by the washer and then the retaining nut, onto each binding post. Hand-tighten each nut.

The photo below shows the interior-facing side of the panel with all components mounted.
<img alt="Interior-facing side of the side panel with the USB extension cable and binding posts mounted" src="https://github.com/user-attachments/assets/b114194f-ef15-426f-b5c9-29ea686ee110" />

Once connected, slide the side panel with the mounted components into the grooves between two adjacent corner posts of the top section of the box.

### 2. Connect the jumper wires and extension cable
With USB disconnected, connect jumper wires **1–2** extending from the breadboard to the corresponding jumper wires extending from the binding posts, following the circuit diagram and wiring table below. Wrap each connection individually with electrical tape to insulate it and help prevent accidental disconnection during assembly.

| Jumper | Wire color | Breadboard endpoint | External endpoint |
|---|---|---|---|
| 1 | Red | L9110H OB (J18) | Positive binding post |
| 2 | Black | L9110H OA (J21) | Negative binding post |

Insert the male Micro-USB connector of the extension cable into the Micro-USB port on the ESP8266. The photo below shows the assembled top panel with all jumper wires and the extension cable connected.
<img alt="side connected" src="https://github.com/user-attachments/assets/3b4fd45d-1612-4c41-821d-acef2d93746d" />

> [!TIP]
> **Recommended final controller test.** Before continuing with the box assembly, test the controller with the specimen holder outside the microscope. Connect the banana plugs extending from the holder to the corresponding binding posts on the controller. Plug a Micro-USB cable into the panel-mounted USB extension cable and connect the other end to a power source. Verify that the pushbuttons and potentiometer control the direction and speed of rotation as intended. If you uploaded the Wi-Fi-enabled sketch, also test the web interface. Refer to the [Using the Controller](https://github.com/kaiat23/philips_tilt_rotation_holder_controller#using-the-controller) section of the project README for an overview of the manual and Wi-Fi controls. Once testing is complete, disconnect the controller from power and unplug the banana plugs.

### 3. Install the remaining side panels

Slide the remaining three side panels into their corresponding grooves in the top section of the box. Carefully position the breadboard and wires within the enclosure.

The box is sized to accommodate the breadboard and wiring snugly, limiting movement of the internal components. If any components are loose, use additional electrical tape to secure them in place. Ensure that exposed electrical connections cannot come into contact with one another and that no wires are pinched.

The figure below shows the assembled top section with all four side panels installed.
<img alt="before bottom" src="https://github.com/user-attachments/assets/079d805b-2534-4ed3-9dad-13ac0b30b674" />

## Final Assembly

Place the bottom section of the box onto the assembled top section, aligning the four mounting holes in the bottom section with the corresponding threaded holes in the top section.

Insert one M2.5 × 30 mm screw into each of the four mounting holes and tighten using a 2.5 mm hex key.

The photo below shows the bottom of the box with all four screws installed.

<img alt="bottom" src="https://github.com/user-attachments/assets/80e6cb67-5a70-4fad-b0a5-a13bf8a5e441" />

Turn the project box upright. The controller assembly is now complete.
<img alt="Fully assembled in-plane rotation holder controller" src="https://github.com/user-attachments/assets/4d91251d-f75d-49ec-ba67-d2b9da8ebdf9" />


