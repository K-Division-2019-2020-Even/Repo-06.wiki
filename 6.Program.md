# Subsystem 1(Motion Unit)
##  Circuit - Kavya Shashikant Naik
![](https://github.com/K-Division-2019-2020-Even/Repo-06/blob/master/Screenshot%20(24).png)
##  Arduino Program - Kavya Shashikant Naik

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



# Subsystem 2(Sensing Unit)
##  Circuit - Nagaraj Sadashiv Hegade
![](https://github.com/K-Division-2019-2020-Even/Repo-06/raw/master/Screenshot%20from%202020-04-15%2013-10-54.png)

##  Arduino Program - Nagaraj Sadashiv Hegade

void setup() {
  <br>
  Serial.begin(9600);<br>
  pinMode(22,INPUT); //pinMode for whichever pin is being used for IR sensor<br>
 
}

void loop() { <br>
  int var=digitalRead(22); //Read the input from IR sensor and store it in the variable var;<br>
  Serial.println(var); //Print the variable var on the serial monitor;<br>
}




# Subsystem 3(Indication Unit)
##  Circuit - Saara Rohidas Thakarkar
![](https://github.com/K-Division-2019-2020-Even/Repo-06/blob/master/WhatsApp%20Image%202020-04-16%20at%2010.28.48%20AM.jpeg)



##  Arduino Program - Abdul Ahad


