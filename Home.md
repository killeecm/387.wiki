# Explosive Ordnance Disposal - ECE 387 Final Project

My Final project is the beginning of a bomb disposal robot. When it is complete it will be able to remotely drive round and pick things up. This will be especially useful for picking up things that people should not get close to (like explosives or chemical weapons). 

My midterm was to just get the arm moving with the servo motors. The final was to get the servos to work wirelessly by using two nFR24 transmitters and receivers. This wireless communication makes the servo arm one step closer to the end goal of being an explosive ordnance disposal device. 

First was to create a transmitter code. This code would be uploaded to an Arduino Uno and connected to the three potentiometers that control the servos. This code can be found in the code section labeled "Transmitter Code". This was the most difficult part of the project. It is fairly simple to send a single signal to the receiver but it is much more difficult to send multiple segnals at once. To do this, I had to introduce a 

Now that the arm is functioning it is time to create wireless capabilities and mount the arm on to of a car. This will allow the arm to accomplish its full function as an explosive removal robot. A demonstration video of the arm can be found in the code section of the Github. It is called "Demo Video". The actual code to make the arm function can also be found in this section and it is titled "control code". this is the code that was actually uploaded to the Arduino microcontroller. 

# Materials

-3D printer

-3 servo motors

-Arduino Uno

-3 potentiometers

-Breadboard

-Many Wires

-Computer With Arduino Software