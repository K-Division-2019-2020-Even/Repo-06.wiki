# Responsibilities
### 1.Interface performance specification
### 2.Circuit design of subsystem 3(Indication Unit)
### 3.Simulation for subsystem 3(Indication Unit)

# 1.Interface performance specification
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


# 2.Circuit design of subsystem 3(Indication Unit)
![](https://github.com/K-Division-2019-2020-Even/Repo-06/blob/master/WhatsApp%20Image%202020-04-16%20at%2010.28.48%20AM.jpeg)

# 3.Simulation of Subsystem 3(Indication Unit)