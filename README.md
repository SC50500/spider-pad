# spider-pad
A fun macropad inspired by Spiderman: Brand New Day. (For my best friend, who won't stop pestering me to watch this with her)

# Why Did I Design this?

First and foremost, this was inspired by the new Spiderman movie. I thought it would be fun to design a macropad that could be attached to an object like a spider (lol) using little spider legs. This way, you could have a wearable macro :3. In terms of practicality, this could be modified and implemented in hospitals, designed to help patients who are partially immobile get through their day. 

# Design
Schematic

<img width="849" height="531" alt="image" src="https://github.com/user-attachments/assets/bd3fbddd-bc2b-44d9-a90f-9eaadcbd0ae6" />

PCB

<img width="782" height="798" alt="image" src="https://github.com/user-attachments/assets/28b5c86f-6cde-4422-a727-c219fbca69fe" />

<img width="676" height="745" alt="image" src="https://github.com/user-attachments/assets/ea8cb791-be1e-48b6-ab81-274b96a2168d" />

<img width="670" height="741" alt="image" src="https://github.com/user-attachments/assets/329d2296-027c-4e06-a055-0192f2fb3372" />

Case (CAD)

<img width="909" height="671" alt="image" src="https://github.com/user-attachments/assets/6cac01b0-99c0-4f6f-8876-200141188081" />

<img width="1194" height="694" alt="image" src="https://github.com/user-attachments/assets/412658d3-4728-4ba5-ae7a-cb873287a71f" />

<img width="1249" height="708" alt="image" src="https://github.com/user-attachments/assets/266afd82-cfc3-4735-9cb2-8a2ca0a114fa" />

<img width="800" height="614" alt="image" src="https://github.com/user-attachments/assets/51139022-9223-4e59-aa8f-bbce71680ebd" />

<img width="799" height="664" alt="image" src="https://github.com/user-attachments/assets/ce282938-e31c-464c-8f10-96692f9446b0" />


# Build & Assembly
 edit later

## Required Tools

- Soldering iron
- Solder
- Tweezers
- Small screwdriver for M3 screws
- Computer with USB port
- 3D printer

## Assembly Steps

1. Solder all the THT diodes onto the PCB
2. Solder the LEDs to the PCB. I rotated the direction of the bottom row by accident so refer to the PCB layout if the orientation is confusing at all
3. Solder the microcontroller, OLED display, and switches to the PCB
4. To assemble the case, place the PCB into the bottom shell
5. Attach it to the top shell
6. Secure with M3 screws.
7. Since this build uses the ESP32-C3, I will use the ESPRESSIF Arduino IDE Extension to install firmware
8. Plug in the ESP32-C3 to your computer with a USB cable
9. Select the correct board and port in the Arduino IDE, then upload the firmware
10. Modify the code if you'd like to change Van's animations or tune selection
11. Test your OLED (check I2C, SDA/SCL pins, etc) and your speaker
12. Once everything works, you will have a fully functional Van!
