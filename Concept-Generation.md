![alt](url)
4.1 ESTABLISHING FUNCTIONS

Feed grain:

Receive grain
Control flow rate
Spread grain

Detect grain:

Detect colour
Detect size
Detect defects

Classify grain:

Compare with standards
Identify acceptable grain
Identify defective grain

Separate grain:

Activate sorting mechanism
Remove defective grain
Direct good grain

Collect:

Collect good grain
Collect rejected grain
Prevent mixing

Monitor:

Adjust settings
Monitor operation
Display results
Give alerts

Function Tree
<img width="1280" height="853" alt="function tree" src="https://github.com/user-attachments/assets/67b4a710-11e3-47da-813c-c5a6bcf6281f" />

Concept Designs

<img width="1119" height="351" alt="WhatsApp Image 2026-10-08 at 3 24 37 PM" src="https://github.com/user-attachments/assets/b07254aa-d058-4044-bac0-401bfaf9c674" />








| Serial No. | Subfunction | Means 1 | Means 2 | Means 3 | Means 4 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | Receive grain / separate into single line | **Slanted wooden channel (C1)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **Plastic funnel (C2)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **V-groove cardboard slide (C3)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Vibrating tray<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **2** | Control flow rate / check grain size/colour | **LDR light sensor (C1)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **TCS3200 colour sensor (C2)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **IR proximity sensor (C3)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **Webcam / phone camera (C4)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **3** | Spread grain into single layer / Process & control logic | **Arduino Uno (C1)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **Arduino Nano (C2)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **Raspberry Pi Pico (C3)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **ESP32 (C4)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **4** | Capture images / Power the system | **9V Battery (C1)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **5V Power bank (C2)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **12V DC Adapter (C3)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **USB cable from PC (C4)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **5** | Detect colour differences / Push/Redirect bad grains | **SG90 Micro servo motor (C1)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **Small DC motor fan (C2)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **Stepper motor arm (C3)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | **Small 5V solenoid (C4)**<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **6** | Sieve | Circular mesh sieve<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Vibrating screen mesh<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Perforated plate<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Linear slot screen<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **7** | Detect foreign materials/defects | Optical sensor array<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Laser scanner<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | High-res camera<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Infrared imaging<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **8** | Compare with quality standards | RGB thresholding<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Pixels/area comparison<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Microcontroller logic<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Machine learning model<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **9** | Separate acceptable grain | Gravity drop chute<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Air jet blast<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Diverter flap<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Mechanical gates<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **10** | Identify defective grain | Signal spike trigger<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Color code grouping<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Coordinate logging<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Flagging system<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **11** | Activate gates | Solenoid pulse<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Servo rotation<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Relay switch<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Pneumatic valve<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **12** | Remove defective grain | Sweeper arm<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Vacuum suction<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Trapdoor drop<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Deflector plate<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **13** | Direct good grain | Centralized chute<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Flat conveyor<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Flap guide<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Funnel collector<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **14** | Collect sorted grain | Removable bin<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Collection drawer<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Conveyor discharge<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Storage hopper<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **15** | Collect rejected material | Waste bin<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Separate tray<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Rejection bag<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Scrap chute<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **16** | Prevent cross-contamination | Physical dividers<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Enclosed chambers<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Smooth non-stick surfaces<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Dust extraction<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **17** | Adjust sorting settings | Potentiometer dial<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Digital UI/App<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Calibration buttons<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Code adjustment<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **18** | Monitor machine | Status LEDs<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | LCD Character display<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Serial monitor output<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Mobile dashboard<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **19** | Display quality results | Seven-segment display<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | OLED screen module<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | PC monitor display<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | RGB Indicator lights<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |
| **20** | Trigger alerts | Piezo buzzer<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Flashing red LED<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | System shutdown<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> | Push notification<br><br><br><br> _[Drop Image Here]_ <br><br><br><br> |







|
