# Responsibilities:
### 1. Circuit design of Subsystem 1(Motion Unit)
### 2. Code for Subsystem 1(Motion Unit)
### 3. Code for entire system
### 4. Simulation for Subsystem 1(Motion Unit)


# 1. Circuit design of Subsystem 1(Motion Unit)
![](https://github.com/K-Division-2019-2020-Even/Repo-06/blob/master/Screenshot%20(24).png)
# 2. Code for Subsystem 1(Motion Unit)

#include<SoftwareSerial.h><br>
int relay1 = 8; //relay-1 is connected to pin 8 so declaring a variable relay1 and assigning the pin number 8 to it<br>
int relay2 = 6;//relay-2 is connected to pin 6 so declaring a variable relay2 and assigning the pin number 6 to it<br>
int relay3 = 4;//relay-3 is connected to pin 4 so declaring a variable relay3 and assigning the pin number 4 to it<br>
char a;<br>

void setup() <br>{<br>
  Serial.begin(9600);<br>
  pinMode(relay1,OUTPUT);//giving output to relay 1-connected to motors 1 and 2<br>
  pinMode(relay2,OUTPUT);//giving output to relay 2-connected to motors 3 and 4<br>
  pinMode(relay3,OUTPUT);//giving output to relay 3-connected to motors 5 and 6<br>
   
}<br>

void loop() {<br>
  if(Serial.available()>0)<br>
 {<br>
  a = Serial.read();//reading input from serial monitor for starting/stopping system<br>
  Serial.println(a);<br>
  if(a=='F')//if the serial monitor reads input as 'F'(start)  then relays are given power i.e., dc motors turn<br>
  {<br>
     digitalWrite(relay1, HIGH);<br>
     digitalWrite(relay2, HIGH);<br>
     digitalWrite(relay3, HIGH);<br>
    
  }<br>
  else//if the above condition is false then relays will not be powered i.e., the system doesnot start<br>
  {<br>
     digitalWrite(relay1, LOW);<br>
     digitalWrite(relay2, LOW);<br>
     digitalWrite(relay3, LOW);<br>
  
    
  }<br>
 delay(500);<br>
 }<br>
}<br>
 
# 3. Code for entire system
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

### 4. Simulation for Subsystem 1(Motion Unit)
