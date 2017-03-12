**Initial setup**

First all the inputs and variables that are used need to be initialized and setup in order for them to work properly and so that all the values that are needed can be used anywhere in the code. The five analog pins are initialized and named to be able to easily tell which sensor the value is coming from. Then the servos need to be initialized so first the servo library is included in order for the servos to work properly. Then variables that will hold the values of the photo-resistors are initialized and also variables for the positions of the servos are also created. In order to read the values from the photo-resistors fast enough the baud rate was set at 115200 bits per second. Finally all the pins that are used are specified to be an input or output and the pins connected to the servo are attached in the code with the servo name.

    #include <Servo.h>//allows the arduino IDE to access the servo lirary
    //initializes the analog pins for the photoresistors and names the pin
    const int pResistortop = A0;
    const int pResistornorth = A1;
    const int pResistoreast = A2;
    const int pResistorsouth = A3;
    const int pResistorwest = A4;
    //intializes these three variables as the names of the different servos used
    Servo myservoX;
    Servo myservoR;
    Servo myservoL;
    //initializes the variables for the values of the photoresistors read in
    int top;
    int north;
    int east;
    int south;
    int west;
    //initializes where the servos position should start at in this case 90 degrees
    int posX = 90;
    int posR = 90;
    int posL = 90;
    //this is where the pin modes are assigned
    void setup() {
      //sets the data rate in bits per second for serial data transmission
      Serial.begin(115200);
      //assigns which pins belong to which servo 
      myservoX.attach(2);
      myservoR.attach(3);
      myservoL.attach(4);
      //writes to the servos what degree they should be starting the code at and causes them to move to that position 
      myservoX.write(posX);
      myservoR.write(posR);
      myservoL.write(posL);
      //sets all the analog pins to inputs
      pinMode(pResistortop, INPUT);
      pinMode(pResistornorth, INPUT);
      pinMode(pResistoreast, INPUT);
      pinMode(pResistorsouth, INPUT);
      pinMode(pResistorwest, INPUT);
    }

Now that the pins and variables were properly setup I now am able to use all the values and components at will and control how the structure moves.

**Controlling the Servos Based on the Photo-resistor Values**

In order to be able to control the servos using the values from the photo-resistors several conditional statements must be used in order to determine which direction the platform should move. To start it was necessary to understand the orientation of the photo-resistors. Thinking as directions I decided to label the four sensors on the side of the sphere as north, east, south, and west respectively. Now for the most important sensor, this is the one i wanted to have the maximum value so it was placed on top of the sphere. So what I did from there was use if-statements to compare the top value to all the other sensor values one at a time. If the top was less than either the north or south sensor then the platform will tilt towards whichever sensor top was less than. For example,

    if(top < north){
        //this will change the tilt of the platform and tilt it towards the north side of the platform base
        for (posR, posL; posR <= 140, posL >= 40; posR += 1, posL -=1) {
          //tells the servos their new position
          myservoR.write(posR);
          myservoL.write(posL);
          //allows a 60 milisecond delay so that the servos can rotate to their new position
          delay(60);
          //checks the analog values again 
          top = analogRead(pResistortop);
          north = analogRead(pResistornorth);
          east = analogRead(pResistoreast);
          south = analogRead(pResistorsouth);
          west = analogRead(pResistorwest);
          //causes the for loop to stop if the top sensor has a higher value than the north sensor
          if(top > north){
            break;
          }
        }
      }

This block of code checks everytime the for loop runs if the top value is now greater than the sensor and as soon as that is true the loop stops and then moves on to the next sensor. The above code is very similar to the code for the coding for the south sensor just some of the values are changed. Now for the east and west sensors it was a little trickier because since the servo only rotates 180 degrees it had to involve the tilt of the platform as well in order to get all the angles possible. In order to do this an additional conditional statement was required to check if the platform was tilted north or south. Once that is established the servo will rotate the platform accordingly until it maximizes the top sensor again. For example the coding for east,

     if(top < east){
         //checks to see if the platform is tilted towards the south
         //and if so the platform will begin to rotate counter-clockwise
         if(posR <= 90 && posL >= 90){
           for (posX; posX <= 180; posX += 1) {
             //tells the rotating servo its new position
             myservoX.write(posX);
             //allows the servo to get to its new position before the code moves on
             delay(60);
             //checks the values again
             top = analogRead(pResistortop);
             north = analogRead(pResistornorth);
             east = analogRead(pResistoreast);
             south = analogRead(pResistorsouth);
             west = analogRead(pResistorwest);
             //stops the for loop if top has a higher value than east
             if(top > east){
               break;
             }
           }
         }
         //if the platform is tilted towards the north this will cause the platform to rotate clockwise
         else{      
           for (posX; posX >= 0; posX -= 1) {
             //tells the servo its new position
             myservoX.write(posX);
             //allows the servo to reach new position before code continues
             delay(60);
             //checks the sensor values again
             top = analogRead(pResistortop);
             north = analogRead(pResistornorth);
             east = analogRead(pResistoreast);
             south = analogRead(pResistorsouth);
             west = analogRead(pResistorwest);
             //stops the for loop if the top has a higher value than the east
             if(top > east){
               break;
             }
           }  
         }
       }

 Again as before with the north and south sensors this code is very similar to that of the west sensor except for some of the values are changed in order to rotate the other direction. Now all the coding is complete and it is time to see if it works.