Welcome to the ICEN-Simon-Says wiki!

Justin Jones
5/6/18
Introduction to Engineering Analysis
Dr.Guy Cortesi
ICEN GitHub Repository

    In this project we were to create a version of the simon says game with the arduino kit. To start off we would use a simulation website called tinkercad to test our project. In tinkercad we were able to import our code and mimic our arduino kit to test the outcome of our project. To start the project we familiarize ourselves with a piezo buzzer and sample code for a simple led and button. Based of this code we had steps to imitate with tinkercad. After learning how to hardwire and turn on one light with a button we needed to have at least three for the simon says game. The last few steps involved us making different sounds for each led, randomly turning one of the leds on at a time, adding a user input for gameplay, and finally finishing off by adding progression and our own litter design to it if we wanted.
    This project was separated into to different parts and that was hardware and software. The hardware being the arduino and the code in C being the software. With our arduino kits we built 3 leds that was connected to 3 buttons, and a piezo buzzer for sound. We also needed 6 resistors one set of 3 was a 330 ohm resistor and the other 3 were a 10k ohm resistor. The 10k ohm resistors were for the buttons while the 330 ohm resistor was for the leds. The leds was connected to the 3 different pins and to each 330 ohm resistor. The other side of the resistor was then connected to ground. For the piezo buzzer one side was connected to the another pin on the arduino and the other to ground. To wire the buttons we connected one side of the buttons to ground and the other side to pin number as well. The resistors were all connected to 5 volts and the other side connected to each individual button. This was how the hardware was created for the arduino kit.
    The software for this project was where it got a little complicated. To start off I used part of the sample code to assign each of the respective buttons and leds to its pin number. After getting used to the sample code the next step was to have the piezo buzzer make different tones for each of the leds and buttons. This was easily done by just changing the tone number for each led. Changing the toe number would output a different sound for piezo buzzer. To get the leds to turn on randomly was when it started to get tough. This was done by using the random function, and the random seed function. The random function generated a random number. What it didn't do was it wasn't completely random everytime the game as reset. So to make up for that everytime you lose the game it would play a different sequence from the first by using the random seed function and the millis function. We then needed to add user input which was done by using the getInput function and creating a loop. The loop made it so that if a button was pressed it would check if that button was pressed and return the value. The last part of the project was to add progression and to reset the game if the user lost. This was done by if the user was to press an incorrect button the game would play a fail tone that was created, and then reset the game by making the buzzer stay quiet for a certain amount of time and using the millis function to create a different random sequence. In order to make the game continue after getting the the correct answer there was a loop to increase the seed by one and to then play the next sequence.
    The farther I proceeded into this project the harder it got. Having each step of the project laid out help put my focus on one thing at a time. In conclusion after creating the whole project I came to see it was a great learning experience of what it feels like to combine a hardware and software to make a design of my own.

**Parts List:**
* Three 330 Ohm resistors
* Three 10k Ohm resistors
* Three Push Buttons
* Three LED lights(Red, Green, Blue)
* A Piezo Buzzer
* Multiple Wires
* Arduino Uno
* BreadBoard
* USB

