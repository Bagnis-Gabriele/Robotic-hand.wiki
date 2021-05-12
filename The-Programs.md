# The Programs
The programs that connect to the devices and manage the data have been created by dividing the computing into different Steps.

## ARDUINO
***
1. ### Test of Robotic Hand and Servo Motors

    `Arduino Programming Language`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/test_code/Open_close_hand/Open_close_hand.ino)

    In this program we tested the use of Arduino Servo motors to open and close the hand gradually.
***
***
2. ### Control of each finger with buttons

    `Arduino Programming Language`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/test_code/hand_controlled_with_buttons/hand_controlled_with_buttons.ino)

    We have improved the program, in this phase it is possible to control each finger through two buttons. With first one you can open a finger and with the second one you can close it.
***
***
3. ### Test of reception and sending of data with Python

    `Arduino Programming Language`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/test_code/Arduino_python_link/Communication_test_between_Arduino_and_python/Communication_test_between_Arduino_and_python.ino)

    We have sent and received data from Arduino. During the test of this program we noticed that the TX and RX LEDs indicate if the Arduino is sending or receiving data.
***
***
4. ### Use of the hand by setting the Servo motors based on the data received

    `Arduino Programming Language`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/definitive_code/Leap/Sending_Servo_data_to_Arduino_from_python/Sending_Servo_data_to_Arduino_from_python.ino)

    This is the final Arduino program, after this the code has no longer been changed except for the data sent as confirmation. In this script Arduino receives the data from Python as a string of 15 characters and processes it to form 5 digits indicating the position in which the Servo motor must go.
***

## PYTHON - ARDUINO
***
1. ### Data transfer test from Python to arduino

    `Python`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/test_code/Sending_Random_Servo_data_to_Arduino_from_python/Sending_Random_Servo_data_to_Arduino_from_python.py)

    This program is a test for sending and receiving data from arduino to a PC by Python. The other files in the folder are also required to run this program.
***

## LEAP
***
1. ### Reading Leap data

    `Python`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/test_code/Test_data_collection_from_Leap/Sample.py)

    Testing Leap sensor with python. In this first phase we read the data of the hands with the Leap, slightly modifying a program provided by the application of the sensor. The other files in the folder are also required to run this program.
***
***
2. ### Calculating finger distance

    `Python`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/test_code/Leap_data_collection_and_finger_distance_calculation/Sample.py)

    After receiving data we had to find a way to understand where the fingers were. So we decided to calculate the distance of the fingertips from the center of the hand, so we could know if the finger was open, closed or in an intermediate state. The other files in the folder are also required to run this program.
***
***
3. ### Send the data of the Servo motors to Arduino based on the inputs of Leap sensor

    `Python`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/definitive_code/Leap/Python_program/Sample.py)

    This is the final program. In this script we calculated the data to send to the servomotors based on data received from the Leap. Finally we added the previously tested code to send the data to Arduino. The other files in the folder are also required to run this program.
***

## EMOTIV
***
1. ### Reading keys and sending data of Servo motors to Arduino

    `Python`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/definitive_code/Emotiv/Sending_Emotiv_Servo_data_to_Arduino_from_python.py)

    This program constantly reads keyboard inputs and transforms them into data for Servo motors based on the key pressed; "o" to open the hand and "c" to close the hand. The other files in the folder are also required to run this program.
***
***
1. ### Automatic click of keys based on thought

    `Emokey`

    [View code](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/definitive_code/Emotiv/Emokey.ekm)

    This script is for Emotiv software and allows you to click a button based on what the user thought. In this case click the "c" key when the user thinks of pulling something towards himself and the "o" key when the user thinks of pushing something away from himself.
***
***

## MUSE
***
1. ### Connect to muse and read data

    `Python`

    [View repo](https://github.com/Bagnis-Gabriele/Muse2-data_reading)

    These programs read the data from the muse and display them or save them to a CSV file. the programs are based on BlueMuse. For more information go to the Bagnis Gabriele Repository of the link.
***
***
2. ### Training for users

    `Python`

    [View repo](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/definitive_code/muse/training.py)

    The training reads the data transmitted by the user on a CSV file for each user
***
***
3. ### Thought recognition

    `Python`

    [View repo](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/definitive_code/muse/program.py)

    The program uses a perceptron multilayer algorithm to recognize the user's thought starting from the sensor data
***
***
4. ### Thought recognition and send data to hamd

    `Python`

    [View repo](https://github.com/Bagnis-Gabriele/Robotic-hand/blob/master/definitive_code/muse/on_hand.py)

    The program uses a perceptron multilayer algorithm to recognize the user's thought starting from the sensor data. The result obtained uses it to open and close the hands.
***


##### [Return to Home](https://github.com/Bagnis-Gabriele/Robotic-hand/wiki#robotic-hand)