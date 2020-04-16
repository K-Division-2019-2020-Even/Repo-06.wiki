# Responsibilities:
### 1.Code for Subsystem 3(Indication Unit)
### 2.Circuit design for entire system
### 3.Simulation of entire system 
1.
void setup() {
  // put your setup code here, to run once:
Serial.begin(9600);
pinMode(13,OUTPUT);

}

void loop() {
  // put your main code here, to run repeatedly:
digitalWrite(13,HIGH);
delay(5000);
digitalWrite(13,LOW);
delay(5000);
}
