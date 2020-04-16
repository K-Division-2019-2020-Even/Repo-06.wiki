# Responsibilities:
### 1.Code for Subsystem 3(Indication Unit)
void setup() {
<br>
  // put your setup code here, to run once:
<br>
Serial.begin(9600);
<br>
pinMode(13,OUTPUT);
<br>
}
<br>
void loop() {
<br>
  // put your main code here, to run repeatedly:
<br>
digitalWrite(13,HIGH);
<br>
delay(5000);
<br>
digitalWrite(13,LOW);
<br>
delay(5000);
<br>
}
### 2.Circuit design for entire system
### 3.Simulation of entire system 
