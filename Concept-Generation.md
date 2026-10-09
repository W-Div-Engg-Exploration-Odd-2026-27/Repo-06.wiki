
<br>  


# ESTABLISHING FUNCTIONS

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



# Function Tree
<img width="1280" height="853" alt="function tree" src="https://github.com/user-attachments/assets/67b4a710-11e3-47da-813c-c5a6bcf6281f" />

# Concept Designs

<img width="1218" height="237" alt="image" src="https://github.com/user-attachments/assets/ca375968-81f8-4196-a2f3-2bd6df4f24df" />





# Morphological Chart 1


| Serial No. | Subfunction | Means 1 | Means 2 | Means 3 | Means 4 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | Receive grain / separate into single line | **Slanted wooden channel (C1)** | **Plastic funnel (C2)** | **V-groove cardboard slide (C3)** | Vibrating tray |
| **2** | Control flow rate / check grain size/colour | **LDR light sensor (C1)** | **TCS3200 colour sensor (C2)** | **IR proximity sensor (C3)** | **Webcam / phone camera (C4)** |
| **3** | Spread grain into single layer / Process & control logic | **Arduino Uno (C1)** | **Arduino Nano (C2)** | **Raspberry Pi Pico (C3)** | **ESP32 (C4)** |
| **4** | Capture images / Power the system | **9V Battery (C1)** | **5V Power bank (C2)** | **12V DC Adapter (C3)** | **USB cable from PC (C4)** |
| **5** | Detect colour differences / Push/Redirect bad grains | **SG90 Micro servo motor (C1)** | **Small DC motor fan (C2)** | **Stepper motor arm (C3)** | **Small 5V solenoid (C4)** |
| **6** | Sieve | Circular mesh sieve | Vibrating screen mesh | Perforated plate | Linear slot screen |
| **7** | Detect foreign materials/defects | Optical sensor array | Laser scanner | High-res camera | Infrared imaging |
| **8** | Compare with quality standards | RGB thresholding | Pixels/area comparison | Microcontroller logic | Machine learning model |
| **9** | Separate acceptable grain | Gravity drop chute | Air jet blast | Diverter flap | Mechanical gates |
| **10** | Identify defective grain | Signal spike trigger | Color code grouping | Coordinate logging | Flagging system |
| **11** | Activate gates | Solenoid pulse | Servo rotation | Relay switch | Pneumatic valve |
| **12** | Remove defective grain | Sweeper arm | Vacuum suction | Trapdoor drop | Deflector plate |
| **13** | Direct good grain | Centralized chute | Flat conveyor | Flap guide | Funnel collector |
| **14** | Collect sorted grain | Removable bin | Collection drawer | Conveyor discharge | Storage hopper |
| **15** | Collect rejected material | Waste bin | Separate tray | Rejection bag | Scrap chute |
| **16** | Prevent cross-contamination | Physical dividers | Enclosed chambers | Smooth non-stick surfaces | Dust extraction |
| **17** | Adjust sorting settings | Potentiometer dial | Digital UI/App | Calibration buttons | Code adjustment |
| **18** | Monitor machine | Status LEDs | LCD Character display | Serial monitor output | Mobile dashboard |
| **19** | Display quality results | Seven-segment display | OLED screen module | PC monitor display | RGB Indicator lights |
| **20** | Trigger alerts | Piezo buzzer | Flashing red LED | System shutdown | Push notification |


# Morphological Chart 2

<img width="1222" height="645" alt="image" src="https://github.com/user-attachments/assets/04bfd7a8-605b-4e9b-9dec-6f5e8f949f15" />
<img width="1226" height="605" alt="image" src="https://github.com/user-attachments/assets/a94ad526-2676-4ad4-819b-5c0f8c4809ca" />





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
