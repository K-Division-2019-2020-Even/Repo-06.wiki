### Interface performance specification- Saara Rohidas Thakarkar

The Land dwelling bot essentially has 3 main units.

1.The Sensing Unit.

2.The Indication Unit.

3.The Motion Unit.

These 3 units carry out the basic functions i.e receiving the signal from the Bluetooth Module,rotating the limbs
,sensing the obstacle,stopping the motion and indicating when the machine is switched on.

When the Bluetooth Module receives the signal from the (i.e the sensing unit),if the input obtained turns out to be true
the flow proceeds whereas if it is turns out to be false the machine stops.
In case it turns out to be true the indication unit basically sends the signal leading to switching on of the LED
which in turn starts the motion of the machine (the motion unit).this is further carried out wherein the the bot 
starts dwelling into the sand (i.e dwelling of the c shaped wheels into the sand).
If the sensing unit(IR sensor) senses or detects the obstacle in its path and it turns out to be true,the motion of the machine is stopped.The IR sensor senses the obstacle within a radius of 20 cm.If it detects an obstacle it sends a '0'.In case if it is false it proceeds as in no obstacle is encountered by it.The motion unit stops the motion of the motors when the IR sensors send an input of '0' or when the Bluetooth signal for stop is being sent.

Sensing Unit(Receiving Signal)

The HC-05 Bluetooth module will receive the signal to start/stop from desired source and send it to the Arduino Mega 2560 sends the output for the two-way-relay channel to start rotating the DC motors,the C blades attached to the wheels,start
rotating.

Indication Unit

The input 'X'obtained from the Bluetooth receiver module is further categorised in such a manner that when it is feeded with an input '1' (i.e when 'X'==1) the LED switches ON further leading to the motion of the dc motors.With the beginning of the motion of the machine the dwelling starts.

Motion Unit

With the beginning of the motion dwelling into sand begins.The dwelling is followed by the rotating of the C shaped wheels into the sand.As soon as the IR sensor detects an obstacle in its path a message of obstacle being detected in its path is received(i.e it senses out to be true).In case it is true the motion of the machine has to be stopped. In case it turns out to be false the motion of the machine is continued as no obstacle is encountered by it (i.e if 'X'==0)
the motion is stopped.

### circuit-Abdul Ahad

### Program-Kavya Shashikant Naik
#include<SoftwareSerial.h><br>
int IR = 12; //ir sensor is connected to pin 12 so declaring a variable IR and assigning the pin number 12 to it<br>
int led = 7; //led is connected to pin 7 so declaring a variable led and assigning the pin number 7 to it<br>
int relay1 = 8; //relay-1 is connected to pin 8 so declaring a variable relay1 and assigning the pin number 8 to it<br>
int relay2 = 6;//relay-2 is connected to pin 6 so declaring a variable relay2 and assigning the pin number 6 to it<br>
int relay3 = 4;//relay-3 is connected to pin 4 so declaring a variable relay3 and assigning the pin number 4 to it<br>
char a;<br>
int x;<br>

void setup() {<br>
  Serial.begin(9600);<br>
  pinMode(IR, INPUT);//reading input from ir sensor<br>
  pinMode(led,OUTPUT);//giving output to led<br>
  pinMode(relay1,OUTPUT);//giving output to relay 1-connected to motors 1 and 2<br>
  pinMode(relay2,OUTPUT);//giving output to relay 2-connected to motors 3 and 4<br>
  pinMode(relay3,OUTPUT);//giving output to relay 3-connected to motors 5 and 6<br>
   
}<br>
void loop() {<br>
  if(Serial.available()>0)<br>
 {<br>
  a = Serial.read();//reading input from serial monitor for starting/stopping system<br>
  Serial.println(a);<br>
  x=digitalRead(IR);//reading input from ir sensor for either keeping the system running or stopping<br>
  if(a=='F' && x== 0 )//if the serial monitor reads input as 'F'(start) and ir sensor doesnot detect any obstacle then relays are given power i.e., dc motors turn on and led turns on<br>
  {<br>
     digitalWrite(relay1, HIGH);<br>
     digitalWrite(relay2, HIGH);<br>
     digitalWrite(relay3, HIGH);<br>
     digitalWrite(led, HIGH);<br>
  }
  else//if the above condition is false then relays and led will not be powered i.e., the system doesnot start<br>
  {<br>
     digitalWrite(relay1, LOW);<br>
     digitalWrite(relay2, LOW);<br>
     digitalWrite(relay3, LOW);<br>
     digitalWrite(led, LOW);<br>
    
  }<br>
 delay(500);<br>
 }<br>
}<br>

