1. Add the threaded insert on the XXX part. Picture and size. 18x M4 10x M5
2. Fill part XXX with something heavy. Then add part XXX with part XXX.
6 M4x10 Bolts
3A. Attach the keystone frame. 6 M3x6 
3B. Attach cable ties and part XX and XX 3 st M3x6
4. Mount 12V Dynamixel Board on part XX and part x.. 4 st M3x8. Add cables between U2D2 and Dynamixel power board and and cable to the first servo.
5. Mount 7.6V Dynamixel board. 4 st M3x8. Add cable between U2D2 and Dynamixel power board. Attach the mounted boards to part XXX. 2st M3x8
6. Add Power regulator 4st M3x8. Tune the regulator to 7.6V. Add the second power regulator and set it to 5V 4st M3x8. Attach the power boards to part XXX. 2 st M3x8.
7. Solder cables to power connector. Mount it and connect the cables to the 7.6V Power DC/DC board. Connect cables between powerboards. Connect the 7.6V to Dynamixel 7.6V board. Connect 12V to Dynamixel 12V board.  
8. Mount HKXXX to Servo 1. 8st M2.5x4. Mount the HKXX to the second MX-106. 10 M2.5x4. And add the servos to Part XXX 8 st M2.5X8.
9. Mount Servo 1 to Part XX. 8st m2.5x12
10. Shorten USB Hub cable and attach it to Keystone Usb connector.
11. Shorten and attach angle USB cable to USB Hub 1.
12. Add insert and mount vertical head. 2st M4x8.
13. Build fade candy board. Add an inser and mount Fadecandy board with part XXX. 1st MXXXXX?
14. Build Eyes.
14A. Solder cables on fade candy led ring. Hot glue the cables for stability. Mount fade candy led ring to part XXX.
14B. Hot glow the spy camera on part XXX. Make sure the camera is rotated as in the picture. Connect the spy camera to the raspberry pi zero. Mount the raspberry pi zero using a M3x6.
14C. Build the iris mechanics. Connect all the blade to part XXX. Put the part XX and the blade into part XXX. Then attach part XXX and use a M3x4 to keep the parts together.
14D. Mount part XXX to Servo MX28
14E. Add the iris mechanics to part XXXX.
14F. Insert the part XX into part XXX. 
14G. Add part xxx and the servo motor. And servo cable.
14H. Add backplate 2 M2x8 4 M2x10
15. Mount the eye on partX. 4st M2.5x8
16. Build right eye and mount partX. 4st M2.5x8. Connect servo with cable X
17. Create month using part X and LED strip. Hot glue. 
18. mount on part X
19. Shorten speaker cable and add angle usb connector. Inserts! Mount speaker mount and attach the speaker. Connect the USB to the USB Front hub.
20. Add cable between pupil motor 1 and 2
21. Cable Dynamixel board to XL320.
22. Cable 5v to fade candy
23. USB cable to fade candy 
23. USB to camera left
24. Camera right
25. Connect Dynamixel board to MX 106 1. TO mx196 2 to MX28 mx 28
26. Connect fade candy board to all LED. 1. 
27. Put möbeltass under the robot.
28. Mount part XXX and part XX using m4?
29. Mount head 
30. Mount the ears




 
# Software etc.
Upgrade MX-106 servos to 2.0
Upgrade MX-28 servos to 2.0




# Epi Torso Build Instructions (Work in progress)
 
# Hardware:

* 2x Robotis Dynamixel MX-106 
* 2x Robotis Dynamixel MX-28
* 2x Robotis Dynamixel XL320
* 2x Robotis U2D2
* 2x Robotis U2D2 Power Hub Board
* 2x DFRobot Step-down DC-DC Power Converter 25W
* 2x ZAP Micro Hub 4x USB2.0
* Fadecandy board
* 2x Raspberry zero
* 2x Adafruit Zero Spy Camera for Raspberry Pi Zero
* 2x SD card

## USB Cables

### 1. USB port to Left eye (raspberry zero)
* Connector 1: None 
* Connector 2: Micro USB Right Angle Startech USBAUB1MRA (37cm)
### 2. USB Hub to Right eye (raspberry zero) 
* Connector 1: USB A Right Angle (10cm) Deltaco USB2-102A
* Connector 2: Micro USB Right Angle (33cm) Startech USBAUB1MRA
### 3. USB Hub to Dynamixel Power board hub 12V
* Connector 1: USB A Right Angle (10cm) Deltaco USB2-102A
* Connector 2: Micro USB Left Angle (9.5cm) Startech USBAUB3MLA
### 4. USB Hub to Dynamixel Power board hub 7.6V
* Connector 1: USB A Right Angle (10cm) Deltaco USB2-102A
* Connector 2: Micro USB Right Angle (7.5cm) Startech UUSBAUB3MLA
### 5. USB Hub to Fadecandy board
* Connector 1: USB A Right Angle (15cm) Deltaco USB2-102A
* Connector 2: Mini USB Left Angle (32cm) Startech UUSB2HABM3LA
### 6. USB Hub to Speaker
* Connector 1: (25cm) 
* Connector 2: USB A Right Angle (15cm) Deltaco USB2-102A
### 7. Dynamixel Power borad hub to XL320 7.6V (left eye)
A (from power board)
* Connector 1: JST EHR-03 (9.5cm)
* Connector 2: JST 3 pin SM Plug (17cm)
B (to xl-32)
* Connector 1: JST 3 pin SM Plug (18cm)
* Connector 2: JST MOLEX 51065-0300 (8cm)
### 8. Dynamixel Power borad hub to MX106 12V (Neck)
* Dynamixel cable
### 9. 12V DC power port to 7.6V DC/DC converter
* Red/blue (1mm 7cm) 
### 10. 7,6V DC/DC converter to 5V DC/DC converter
* Red/blue (1mm 6cm)
### 11. 7,6V DC/DC converter to Dynamixel power board hub
* Red/blue (1mm 21cm) 
### 12. 12V DC/DC converter to Dynamixel power board hub
* Red/blue (1mm 28cm)
### 13. 5V DC/DC converter to JST 2 pin plug (Fadecandy board)
* JST 2 pin red/blue (1mm 18cm)
### 14. USB HUB to USB HUB
* Connector 1: USB Hub cable (7cm)
* Connector 2: USB A Right Angle (3.5cm) Deltaco USB2-102A

<img src="https://github.com/birgerjohansson/Epi/raw/master/Images/EpiTorsoCablesFront.jpg" alt="Front" width="600"/>

<br/>
<img src="https://github.com/birgerjohansson/Epi/raw/master/Images/EpiTorsoCablesBack.jpg" alt="Back" width="600"/>

