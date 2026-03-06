# Laboratory Report for BAE 305 Lab 6

## Lab 6 Moving with Purpose: Sensing and Mobility

BY: Gretchen Wahoff, Emily Culver, and Jasmyne Huynh
Date: 3/9/26

## Introduction
The goal of this lab is to learn how an ultrasonic sensor works and to develop code that will start motors and stop them depending on what the ultrasonic sensor detects. Through out this lab, we constructed a circuit incoperating an ultrasonic sensor and two motors, we wrote and edited code to make our system function appropriately, and we learned how to debug code. The final outcome of this lab was a fully coded system that started and stopped motors depending on what the ultrasonic sensor detected.

## Methods/Tests

For this lab to be conducted, the following items were used:

Arduino IDE
RedBoard
Ultrasonic Sensor
Two Motors
Motor Driver

### Part 1 - Learn to Listen

In this part, we connected our ultrasonic sensor to the redboard and created code in Arduino IDE with the help from an example on Arduino to program it to read the distance of an object sitting in front of 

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


## Discussion


## Conclusion