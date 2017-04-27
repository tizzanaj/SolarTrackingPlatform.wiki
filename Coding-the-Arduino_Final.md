**Midterm Initial setup**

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

**Final Initial Setup**

The same as in the midterm all of the inputs and variables needed to be initialized and setup so that they properly function throughout the code of the arduino. The big difference in the final code is that instead of using a ton of if statements and for loops, the code has been converted to a state machine that allows the system to function faster because there are no for loops to slow the system down. Overall it is much simpler to understand what is happening in the code because it has been optimized. The library for the lcd also needed to be included in order for the functions to work. In order for the state machine to work properly the cases also need to be initialized so they can be called at any given time when that case becomes true.

    //initializes the five different states and assigns a value to each
    const int STILL = 0;
    const int NORTH = 1;
    const int EAST = 2;
    const int SOUTH = 3;
    const int WEST = 4;

**Controlling the servos with photo-resistors**

This is the main difference in the entire code because essentially the code is now more efficient and has a lot less repetitive statements due to it being a state machine now.

    switch (state)
      {
        //this state causes everything to remain constant until the condition is no longer true
        case STILL:
          if(top>north && top>east && top>south && top>west){
            posX=posX;
            posL=posL;
            posR=posR;
            myservoX.write(posX);
            myservoL.write(posL);
            myservoR.write(posR);
            delay(40);
          }  
          else{
            //allows the machine to move to the next state if this states condition doesn't hold
            state = NORTH;
          }
          break;
 
        case NORTH:
          if(top<north && posL>=40 && posR<=140){
            //increments the positions of the motors that case the platform to tilt north
            posL = posL-1;
            posR = posR+1;
            myservoL.write(posL);
            myservoR.write(posR);
            //allows servos 60 miliseconds to rotate to the new position
            delay(60);
          }
          else{
            //allows the machine to move to the next state if this states condition doesn't hold
            state = EAST;
          }
          break;
 
        case EAST:
            if(top<east){
              //checks to see if the platform is tilted towards the south
              //and if so the platform will begin to rotate counter-clockwise
              if(posR <=90 && posL >=90){
                posX = posX+1; 
                myservoX.write(posX);
                delay(40);
            }
            //has the platform rotate the other direction if the above condition isn't true
            else{
              posX = posX-1;
              myservoX.write(posX);
              delay(40);
            }
          }
          else{
            //allows the machine to move to the next state if this states condition doesn't hold
            state = SOUTH;
          }
          break;
 
        case SOUTH:
          if(top<south && posL<=140 && posR>=40){
            //increments the positions of the motors that case the platform to tilt south
            posL = posL + 1;
            posR = posR - 1;
            myservoL.write(posL);
            myservoR.write(posR);
            delay(60);
          }
          else{
            //allows the machine to move to the next state if this states condition doesn't hold
            state = WEST;
          }
          break;
 
        case WEST:
          if(top<west){
            //if the platform is pointing towards the south the platform will rotate clockwise
            if(posR <=90 && posL >=90){
              posX = posX - 1;
              myservoX.write(posX);
              delay(40);
            }
            //has the platform rotate the other direction if the above condition isn't true
            else{
              posX = posX + 1;
              myservoX.write(posX);
              delay(40);
            }
          }
          else{
            //allows the machine to move to the initial state if this states condition doesn't hold
            state = STILL;
          }
          break;
      }

As seen throughout the entire code of the five different states there is no longer a reason to read the analog signals in each state to have it run properly now the analog values are just read at the beginning of the void loop allowing the process to be sped up significantly. By creating this stat machine the structure moves much more fluidly now and is not as jumpy as it used to be since it no longer has as many delays waiting for the code to execute everything. The last thing to do with the coding was to make it possible to read the voltage from the last analog pin and display it on an lcd. in order to calculate the voltage the following coded was fabricated:

    volt = (volt/1023)*5;
    //moves the cursor to the bottom row on the lcd
    lcd.setCursor(4,1);
    //sends the value of voltage to the lcd to be displayed
    lcd.print(volt);

This code not only calculates the voltage of the batteries but it also tells the arduino to send the value to the lcd display. The way the voltage is calculated is because the analog inputs return a value that ranges from 0 to 1023 so in order to find the actual voltage the value from the input is divided by 1023 and then multiplied by 5 in order to get it into the proper units.
