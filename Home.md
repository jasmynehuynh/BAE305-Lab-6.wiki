# Laboratory Report for BAE 305 Lab 6

## Lab 6 Moving with Purpose: Sensing and Mobility

BY: Gretchen Wahoff, Emily Culver, and Jasmyne Huynh


Date: 3/9/26

## Introduction
The goal of this lab was to introduce an ultrasonic sensor and to develop our coding and circuit-building abilities. To conduct this lab, we constructed circuits, we wrote and edited code to make our system function appropriately, and we practiced debugging code. We utilized the ultrasonic sensor, actuators (the motors), and an H-Bridge to operate the motors through Arduino. The outcome of this lab was a system that could receive a serial input and convert it to an output to the system to run the motors until the ultrasonic sensor was within 10 cm of an object. This method to prevent collisions is similar to the system in some cars. 

## Methods/Tests

For this lab to be conducted, the following items were used:

* Arduino IDE
* RedBoard
* Ultrasonic Sensor
* Two Motors
* Motor Driver

### Part 1 - Learn to Listen

Our initial goal for this lab was to understand the ultrasonic sensor. To achieve this, we connected our ultrasonic sensor to the redboard and created code in Arduino IDE (with the help of an example on Arduino) to program it to read the distance of an object sitting in front of it. We used a ruler to test the resolution of the sensing.

The code we were provided is as follows:

```cpp

const int trigPin = 9;  // defines the pin trig is connected to
const int echoPin = 10; // defines the pin echo is connected to

float duration, distance;  // declares the floats as duration and distance this allows the length of the sound wave to be held to determine how far away an object is. 

void setup() {  
	pinMode(trigPin, OUTPUT);  // declares trig pin as an output
	pinMode(echoPin, INPUT);  // declares echo pin as an input
	Serial.begin(9600);  // begins serial communications.
}  

void loop() {  
	digitalWrite(trigPin, LOW);  // sets the trig pin low
	delayMicroseconds(2);  
	digitalWrite(trigPin, HIGH);  // sets the trig pin high and sends out a sonic burst from the transmitter to bounce off an object and go back to the reciever.
	delayMicroseconds(10);  
	digitalWrite(trigPin, LOW);  

duration = pulseIn(echoPin, HIGH);  // times between each state that is put in, echoPin and HIGH and stops when it hits one or the other.

distance = (duration*.0343)/2; // uses the speed of sound to help calculate the distance.

 	Serial.print("Distance: ");  // prints the results of the reading to the monitor.
	Serial.println(distance);  
	delay(100);  
}  

```



### Part 2 - Move it

Now that we could successfully use the ultrasonic sensor, we moved on to incorporating it into a more complex circuit. We moved the ultrasonic sensor to the front of the breadboard and then attached a motor controller and two motors to the circuit. We did not include the sliding switch shown in Figure 3 of our lab document. Once our wiring was complete, we used the test code from the lab document to make sure our wiring was correct and that our motors functioned properly. The test code we used is shown below.


```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
```

Once we verified our motors worked properly and our wiring was correct, we then modified the code to allow us to send commands to move both motors at different speeds. Once this code was modified, we determined the minimum speed that would move the motor. 

Finally, we added code to the program to make the motors move forward, backward, left, and right at any speed and incorporated the distance sensor, making the robot stop when it got a distance of less than 10 centimeters away from an object. 

The code achieved this by receiving a string command, converting the first section to a speed, and running through a decision tree to decide which direction to move in, or if it should stop the motors due to a distance < 10cm.

## Results

```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/

//Code for part 1 of lab.



//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String speed ; // the speed input 
//Code for part 1 of lab.

const int trigPin = 7; // initilizes the trig pin
const int echoPin = 6;// initilized the echo pin
 

 
void setup() { // set up portion of the code. 
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
//set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  Serial.begin(9600);

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed (23-200 from slow to fast) followed by a space ");
  Serial.println(" L = turn left, R = turn right, B = backward, F = forward, X= stop ");
  Serial.println("Example command: B 50 ");

}
 
void loop() {

  digitalWrite(trigPin, LOW); // trig pin/ set it to a low voltage to turn off the ultrasonic signal allowing for it to reset.
  delayMicroseconds(2); // delays the function of the circuit to let the sensor read/ function. 
  digitalWrite(trigPin, HIGH); // turn on 
  delayMicroseconds(10); // delays the function of the circuit to let the sensor read/ function.
  digitalWrite(trigPin, LOW); // turn off trig pin/ set it to a low voltage to turn off the ultrasonic signal allowing for it to reset.

  float duration, distance;

  duration = pulseIn(echoPin, HIGH); // starts the ultra sonic sound wave
  distance = (duration*.0343)/2; // speed of sound conversion
  Serial.print("Distance: "); // distance measured in cm this line displays the distance in the serial monitor window
  Serial.println(distance); // this prints the distance it is moving after Distance: in our serial monitor.
 delay(100);

  if ( true )
  {                                                     // the code always runs
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      speed = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space



      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);
      int Speed = speed.toInt();
    
      if (botDirection == "F")                         //if the entered speed is high
      {
        rightMotor(Speed);                                //drive the right wheel forward
        leftMotor(Speed);                                 //drive the left wheel forward
                                     
      }
       if (botDirection == "B")                         //if the entered speed is medium
      {
        rightMotor(-Speed);                                //drive the right wheel forwar                                //drive the right wheel forward
        leftMotor(-Speed);                                 //drive the left wheel forward
                                     
      }
       if (botDirection == "L")                         //if the entered direction is low
      {
        rightMotor(Speed);                                //drive the right wheel forward
        leftMotor(-Speed);                                 //drive the left wheel forward
                                     
      }
      if (botDirection == "R")
      {
        rightMotor(-Speed);                                //drive the right wheel forward
        leftMotor(Speed);                                 //drive the left wheel forward
                                     
      }
      if (botDirection == "X")
      {
        rightMotor(0);                                //drive the right wheel forward
        leftMotor(0);                                 //drive the left wheel forward
                                     
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
  if (distance < 10.00)
  {
    rightMotor(0);
    leftMotor(0);
  }
  else
  {
    
  }

  }

/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
```

We had to alter the received code because we did not build our circuit with a switch. We also altered it from running at a constant 200 speed to the user being able to choose a speed between the max and min speeds (23-255). We also had to merge the code from our ultrasonic sensor alone circuit, to be able to function inside the same loop as the serial input. The final code allowed for Forward, Backwards, Left, Right, and to stop completely (F, B, L, R, X).

For part 1, there was initially some trouble getting the sensor to read accurately. It was found the difficulties lied within the positive terminal of the breadboard, switching the wire connecting the positive terminal solved the issue. We also found difficulties initially when reading the the distance from the sensor, but it was due to the "wall" not being a flat surface. Since we were not using a flat object for the waves to bounce off of, the sensor was reading inaccurate distances. Changing the "wall" to a box with flat edges solved any issues.

Due to our team's joint deficiency in coding abilities, we required a lot of trial and error during part 2 to get the code to function properly. We reviewed the concept of decision trees and referenced other codes with goals similar to ours in order to manipulate our own code for our goals. 

* **What is the resolution of this sensing system?**

“Sensor resolution refers to the smallest incremental change in the input stimulus that a sensor can detect and express in its output signal," (SparkFun Electronics).

Our code is written to read cm/microseconds, and it displays to two decimal places, so hypothetically, the smallest change it can detect is in 100 micrometers. In reality, we found that the sensor can only detect changes greater than 3 mm.  

* **Try to move your obstacle by a millimeter and determine qualitatively how precise it is**

To determine how qualitatively precise our sensor was, we moved an object away from the device by one centimeter five times and recorded the sensor's measured change. The results are displayed below. 

Test | Change detected
-- | --
1 | 0.96 cm change
2 | 0.32 cm change
3 | 0.97 cm change
4 | 0.65 cm change
5 | 0.64 cm change

For a real change of 1 cm, the sensor detected an average of 0.708 cm. This is more than a 20% error, which means that our sensor is not very precise. 

* **What is the minimum speed number for the motors to move forward?**

We found the minimum speed to move our motors was an input of 23. Arduino runs on an 8-bit resolution for PWM. Since the motors are connected to a PWM pin, the max output is 255.

## Discussion

This lab built upon the knowledge we gained in previous labs, such as analog-to-digital conversions, PWM, and coding. It also provided useful insight into sensors and actuators in a system. 

When testing our sensors accuracy, we can also see how large the differences between theoretical resolution and real-world precision can be. Although the sensor we had could have theoretically displayed 0.01 cm changes, we saw that the smallest accurately detected change was closer to 0.03 cm. We also saw that even for a larger movement of 1 cm, the sensor had a very large error in detecting the distance accurately. This is why it is important to include ranges and factors of safety when engineering. 

It was also observed that there is importance in materials being used. For instance, when testing the distance in the sensor, using a tilted wall versus using a straight wall. Realizing the difference in results being produced leads to less difficulties and more accurate results.

We also learned important skills for system integrations. By initially creating a code for just the sensor and then having to integrate it into the code for the motors, we learned that while something may be simple on its own, it can be much more difficult to get it to work correctly with other components. Also, how to take code written for one task and manipulating it to give a different desired outcome. Along with this, the importance of annotations in code. The team spent a decent amount of added time trying to understand what a portion of code actually did. With added annotations we are able to give ourselves and other users the ability to quickly read and understand the goal.


## Conclusion

This lab introduced us to fundamental concepts of sensing and mobility in circuits. We saw how sensors may face limitations, and so that should be considered when utilizing them in future engineering projects. We program an ultrasonic sensor for distance measurement and an H-Bridge component for motor control. By integrating these pieces, we developed new and important skills for coding, system intergration and problem solving. Theses hands on building and integrating skills, as well as problem-solving capabilities, will be useful for any engineering project we decide to pursue in the future. On top of this, the world is becoming increasingly electronic, so the capabilities to build circuits, integrate components, and decipher code are more valuable than ever before. 
