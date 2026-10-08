
<img width="827" height="497" alt="Screenshot 2026-10-09 010728" src="https://github.com/user-attachments/assets/21c38f4d-68b2-4cbb-a148-a84234454c7f" />
<img width="821" height="653" alt="Screenshot 2026-10-09 010821" src="https://github.com/user-attachments/assets/5497f59d-5671-4f72-84c0-6a9878b053ed" />
<img width="822" height="455" alt="Screenshot 2026-10-09 010922" src="https://github.com/user-attachments/assets/1a6fbd66-3784-43f9-a784-5c4b19cf3d54" />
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
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/hp/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/hp/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;
	text-align:center;
	vertical-align:top;
	border:.5pt solid windowtext;}
.xl64
	{font-weight:700;
	vertical-align:top;
	border:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Serial   No. | Subfunction | Means 1 | Means 2 | Means 3 | Means 4
-- | -- | -- | -- | -- | --
1 | Receive grain / separate into single line | Slanted wooden channel (C1) | Plastic funnel (C2) | V-groove cardboard slide (C3) | Vibrating tray
2 | Control flow rate / check grain size/colour | LDR light sensor (C1) | TCS3200 colour sensor (C2) | IR proximity sensor (C3) | Webcam / phone camera (C4)
3 | Spread grain into single layer / Process & control logic | Arduino Uno (C1) | Arduino Nano (C2) | Raspberry Pi Pico (C3) | ESP32 (C4)
4 | Capture images / Power the system | 9V Battery (C1) | 5V Power bank (C2) | 12V DC Adapter (C3) | USB cable from PC (C4)
5 | Detect colour differences / Push/Redirect bad grains | SG90 Micro servo motor (C1) | Small DC motor fan (C2) | Stepper motor arm (C3) | Small 5V solenoid (C4)
6 | Sieve | Circular mesh sieve | Vibrating screen mesh | Perforated plate | Linear slot screen
7 | Detect foreign materials/defects | Optical sensor array | Laser scanner | High-res camera | Infrared imaging
8 | Compare with quality standards | RGB thresholding | Pixels/area comparison | Microcontroller logic | Machine learning model
9 | Identify&Separate Grain | Single spike trigger & Gravity drop chute | Colour code grouping & Air jet blast | Coordinate logging & Diverter flap | Flagging system & Mechanical gates
10 | Activate gates | Solenoid pulse | Servo rotation | Relay switch | Pneumatic valve
11 | Remove defective grain | Sweeper arm | Vacuum suction | Trapdoor drop | Deflector plate
12 | Direct good grain | Centralized chute | Flat conveyor | Flap guide | Funnel collector
13 | Collected Sorted & Rejected Material | Removal bin or Waste bin | Collection drawer &   separate tray | Conveyor discharge &   Rejection bag | Storage hopper & Scarp chute
14 | Prevent cross-contamination | Physical dividers | Enclosed chambers | Smooth non-stick surfaces | Dust extraction
15 | Adjust sorting settings | Potentiometer dial | Digital UI/App | Calibration buttons | Code adjustment
16 | Monitor machine | Status LEDs | LCD Character display | Serial monitor output | Mobile dashboard
17 | Display Quality Results & Trigger Alerts | Seven-segment display & Piezo buzzer | OLED screen module & Flashing red LED | PC monitor display & System shutdown | RGB Indicator lights & Push notification



</body>

</html>
