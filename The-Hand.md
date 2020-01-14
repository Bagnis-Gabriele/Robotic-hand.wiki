# Robotic Hand
### What is it?
Our project is a robotic hand controlled by the leap sensor and the emotive sensor.<br>
It is made in plastic PLC:

   <font color = red> Pros: 
* Easy to print; 
* suitable for small and large parts; 
* hard and stiff; 
* low distorsion; 
* ambiental respect.

Cons:
* brittle
* low resistance to heat
* Difficult post-production<br>

### How does it works?
The mechanism is very simple: we have printed each finger bone separately (Distal, intermedial, proximal and metacarpal) and then we have joined them with seams/joints.<br>
For the movement (more [info in this link](https://www.thingiverse.com/thing:380665)) we use 5 Servo engines tied to the tips of each fingers with wires and connected with an Arduino programmable board, that will read the data from the two sensors (Leap and Emotiv), these engines will pull the wires and then the fingers will  close.
<br><br><br>

***
## The first Prototype
We needed a reliable model to start testing the first code versions while we were waiting for 3d printing, so we thought we'd build it in LEGO technic bricks.

![](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/photos/First_LEGO_prototype/IMG_20200111_111551.jpg)

As you can see we built a left hand.<br>
We connected the "fingers" to the servomotors through cotton threads.
Each finger is also connected to an elastic to make it return to an open position in any position of the hand. <br>
Servomotors are on the second floor, in a small housing to hold them still.<br>
In the back we have installed a breadboard for the electric management of servomotors.<br>
The breadboard is powered and connected to a Arduino board.<br>


##### [Return to Home](https://github.com/Bagnis-Gabriele/Robotic-hand/wiki#robotic-hand)