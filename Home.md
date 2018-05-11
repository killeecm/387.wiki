# Explosive Ordnance Disposal - ECE 387 Final Project

My Final project is the beginning of a bomb disposal robot. When it is complete it will be able to remotely drive round and pick things up. This will be especially useful for picking up things that people should not get close to (like explosives or chemical weapons). 

My midterm project was to just get the arm moving with the servo motors. The final was to get the servos to work wirelessly by using two nFR24 transmitters and receivers. This wireless communication makes the servo arm one step closer to the end goal of being an explosive ordnance disposal device. 

First was to create a transmitter code. This code would be uploaded to an Arduino Uno and connected to the three potentiometers that control the servos. This code can be found in the code section labeled "Transmitter Code". This was the most difficult part of the project. It is fairly simple to send a single signal to the receiver but it is much more difficult to send multiple signals at once. To do this, I had to introduce a data structure to help organize the sent data.

The next step was to create the code for the receiver. This code was uploaded to an Arduino Nano. The Nano was connected to the three servos that control the arms. This code can be found in the code section labeled "Receiver Code". The most difficult part of this code was to determine which signal had to be assigned to a specific servo. This was solved by many tests in the receiver code (I left a few of them in the code to show how it was tested). 


# Materials

-3D printer

-3 servo motors

-Arduino Uno

-Arduino Nano

-3 potentiometers

-2 nRF24 transmitter/receivers

-Breadboard

-Many Wires

-Computer With Arduino Software