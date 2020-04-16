# Responsibilities:
### 1.Circuit design of subsystem 2(sensing Unit)
![](https://github.com/K-Division-2019-2020-Even/Repo-06/raw/master/Screenshot%20from%202020-04-15%2013-10-54.png)
### 2.Code for subsystem 2
void setup() {
  <br>
  Serial.begin(9600);<br>
  pinMode(22,INPUT); //pinMode for whichever pin is being used for IR sensor<br>
 
}

void loop() { <br>
  int var=digitalRead(22); //Read the input from IR sensor and store it in the variable var;<br>
  Serial.println(var); //Print the variable var on the serial monitor;<br>
}

### 3.Simulation of Subsystem 2(sensing Unit)