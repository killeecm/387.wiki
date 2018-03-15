# Explosive Ordnance Disposal - ECE 387 Midterm Project

My midterm project is the beginning of a bomb disposal robot. When it is complete it will be able to remotely drive round and pick things up. This will be especially useful for picking up things that people should not get close to (like explosives or chemical weapons). 

My portion of explosive ordnance disposal device was to build an arm that could be attached to the top of a remote control car. To build the arm, I had to learn a lot about 3D printing. My friend, Evan Turner, has a TRONXY 3D printer that he allowed me to use to print the arm. After showing him what I was looking for, he taught me the basics on how to use his printer. I also used the website that is called "3D Printing" that is linked in the Code section.This gave me the basics about 3D printing incorporated with servo motors. 

A lot went into deciding how to print the arm. I needed the parts to be light enough to be moved by the servos but sturdy enough not to collapse just by touching them. I decided to make the arm mostly hollow with a web of support on the inside. I also needed to make sure that the weight of the large middle arm was still able to be moved by the servo. This meant designing a counterweight on the bottom of the arm to create less stress for the servos and help with the overall balance of the arm. 

After 3D printing the physical arm, I had to assemble the arm. This meant slowly chipping away at the material to ensure that the servos would fit in their designated spot perfectly. It also meant a lot of hot glue.

After the assembly came the coding to move the arm. The code I made was based off of Arduino example of a potentiometer and an LED. This means that most of the code had to be edited. I figured out that I was able to move the servos by mapping the location of the potentiometer to the servo. Average potentiometers return a value between 0 and 1023 based on their position. This made it easy to map the position of the potentiometer to the position of the servo motor.

Now that the arm is functioning it is time to create wireless capabilities and mount the arm on to of a car. This will allow the arm to accomplish its full function as an explosive removal robot. A demonstration video of the arm can be found in the code section of the Github. It is called "Demo Video". The actual code to make the arm function can also be found in this section and it is titled "control code". this is the code that was actually uploaded to the Arduino microcontroller. 

# Materials

-3D printer

-3 servo motors

-Arduino Uno

-3 potentiometers

-Breadboard

-Many Wires

-Computer With Arduino Software