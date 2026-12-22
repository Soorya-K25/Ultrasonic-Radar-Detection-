# Ultrasonic-Radar-Detection-
Obstacle detection or detecting an obstacle which is in front of the sensor
README
Arduino Ultrasonic Radar Detection System
Project description
A simple radar-style object detection project. An HC-SR04 ultrasonic sensor is rotated by a servo motor. The Arduino measures distance at each angle and sends the readings to a Processing application for live visualization.
Project files
•	Radar_Arduino.ino — controls the servo, reads the ultrasonic sensor, and sends serial data.
•	Radar_Processing.pde — receives serial data and draws the radar interface.
•	Ultrasonic_Radar_Complete_Source_Code.docx — contains the complete Arduino and Processing source code.
Hardware requirements
•	Arduino Uno or compatible board
•	HC-SR04 ultrasonic sensor
•	SG90 or compatible servo motor
•	Jumper wires and optional breadboard
•	USB cable
•	Computer
Software requirements
Arduino IDE: https://www.arduino.cc/en/software
Processing 4: https://processing.org/download
Arduino Servo library (available with many Arduino IDE installations).
Circuit connections
Component pin	Arduino connection
HC-SR04 VCC	5V
HC-SR04 GND	GND
HC-SR04 TRIG	D10
HC-SR04 ECHO	D11
Servo signal (orange/yellow)	D12
Servo VCC (red)	5V supply
Servo GND (brown/black)	GND
Important: Connect all grounds together. If the servo causes resets or unstable readings, use a suitable separate regulated 5V supply for the servo and connect that supply's GND to Arduino GND. Do not overload the Arduino 5V pin.
How to run
1.	Assemble the circuit using the connection table above.
2.	Install and open Arduino IDE.
3.	Open Radar_Arduino.ino, select the correct board and serial port, then upload the sketch.
4.	Install and open Processing 4.
5.	Open Radar_Processing.pde and run the sketch.
6.	Check the Processing console for available serial ports. If the Arduino is not listed at index 0, change Serial.list()[0] to the correct index.
7.	Close Arduino Serial Monitor before starting Processing because the serial port is normally used by one application at a time.
Features
•	Servo-driven scan from 15° to 165° and back
•	Ultrasonic distance measurement
•	Serial communication between Arduino and computer
•	Radar-style visualization with scan angle, distance, range arcs, and detection points
•	Press R in the Processing window to clear detection points
Serial communication format
The Arduino sends one line for each scan position in the format angle,distance. For example, 45,38 means the sensor is pointing at 45 degrees and the measured distance is 38 cm. Both programs use a baud rate of 9600. A value greater than 200 cm indicates no valid echo or an object outside the configured range.
Troubleshooting
•	No serial data: Check the USB cable and selected serial port. Close Arduino Serial Monitor.
•	Wrong serial port: Review Serial.list() in the Processing console and select the Arduino port index.
•	Servo jitters or Arduino restarts: Use a suitable separate regulated 5V supply for the servo and connect grounds together.
•	Incorrect distance readings: Check sensor wiring, keep the sensor stable, and test with a broad, flat object.
•	Incorrect radar range: Keep MAX_DISTANCE_CM the same in both Arduino and Processing programs.
•	Processing cannot open the port: Close other applications using the Arduino serial port, then restart Processing.
Limitations and safety
This is an educational demonstration, not a safety, security, or navigation device. Ultrasonic readings may vary depending on object shape, surface, angle, and surrounding conditions. Keep moving parts clear of fingers and loose wires. Use an appropriate regulated power supply and verify wiring before powering the circuit.
Possible improvements
•	Add a stronger mounting frame for the sensor and servo.
•	Improve the display with adjustable range and scan speed.
•	Store distance readings for later analysis.
•	Add visual or audible alerts when an object is detected within a chosen distance.
Conclusion
The project demonstrates the use of an ultrasonic sensor, servo motor, Arduino, serial communication, and Processing visualization to create a simple radar-style object detection system.
