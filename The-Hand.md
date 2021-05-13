# Robotic Hand
### What is it?
Our project is a robotic hand controlled by the Leap sensor and the Emotive Epoc+ sensor.<br>
It is made of ABS plastic and Flexy:
* The first one is harder and stronger than the second one, and it smells bad.
* The second one is very flexible and resistant.

### How does it works?
The mechanism is very simple: we have printed each finger bone separately (distal, intermedial, proximal and metacarpal) and then we have joined them with seams/joints.<br>
For the movement (more [info in this link](https://www.thingiverse.com/thing:380665)) we use 5 Servo engines tied to the tips of each fingers with wires and connected to an Arduino programmable board, that wil pull and release the fingers based on data received.
<br><br><br>

***
## The Lego Hand
We needed a reliable model to start testing the first versions of code while we were waiting for 3d printed one, so we thought we'd build it in LEGO technic bricks.

![](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/photos/First_LEGO_prototype/IMG_20200111_111551.jpg)

As you can see we built a left hand.<br>
We connected the "fingers" to the servomotors through cotton threads.
Each finger is also connected to an elastic to make it return to an open position every time. <br>
Servomotors are on the second floor, in a small housing to hold them still.<br>
In the back we have installed a breadboard for the electric management of servomotors.<br>
The breadboard is powered and connected to a Arduino board.<br>

<br>

***
<br>

## The first hand
After some research we found an optimal prototype for our project, we printed it but the quality was not high and the material was not flexible enough.<br>
![Primo_prototipo](https://cdn.thingiverse.com/renders/cb/8c/67/60/2a/975f54497596195e1309e03ee799fe6c_preview_featured.jpg)

 So we aborted that project and we destry that, to test the resistance of the PLA.😁<br>
![broken_hand](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/photos/schemes/broken_hand.jpg?raw=true)

<br>

***

<br>

## The last prototype
Then we found another hand. Being the hand assemblable, we decide to try to print it in 3D only the thumb, with the appropriate joints and avoid wasting other material. 
### It worked!
So we kept printing all the other fingers (ABS) and the joints (PLA).
We had to finish and polish the various parts of the hand and this is the result:<br>![hand]( https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/photos/schemes/hand(no_thumb).jpg?raw=true)

Then we tried to connect the first finger to the engine of Arduino and it worked properly.<br>
![engine+finger](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/photos/schemes/primoditoMotore.jpg?raw=true)

Finding the PLA very unconfortable to use for joints, we decided to use Filaflex: a very flexible filament that is perfect for our needs.<br>
But... when we inserted the filament into the extruder it rolled around it and it couldn't be removed; so we contacted PRUSA support and they advised us to disassemble the extruder; we looked for a guide and finally we were able to extract the filament and load it properly without problems. <br>

### Connections and last adjustments<br>
Finally we joined all the pieces of the hand and created, momentarily, a support in Lego and this is the result!:<br>
![Hand_with_lego](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/photos/hands/mano_complited.jpg?raw=true)

### The forearm
The last part of our project involved the construction of a wooden forearm that contained the servomotors, the remaining electrical component and allowed the movement of the wrist.
![](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/photos/avambraccio.jpeg)
##### [Return to Home](https://github.com/Bagnis-Gabriele/Robotic-hand/wiki#robotic-hand)