## Pertinent Information 1

Introduction

The initial motivation of this project comes from the daily issue that encountered by many international students during their grocery shopping. There are many different kinds of coin used in the US.: quarter dollar, dime, 5 cents, 1 cent, and international students often have a hard time when they are trying to use some of the change they got after grocery shopping. They can barely distinguish between 5 cent, 1 cent and 1 dim without taking a really close look at them. Thus, for this project, we propose a device that can do the job for us.

For this project, we were interested in using computer vision based technology along with image processing to design a sorting machine that can sort some common US coins automatically for us. The design was built on the Raspberry Pi platform with OpenCV. Thie device utilizes several image processing techniques to perform the coin classification. This device support speed control at users’ will, and provides general information, such as coin type, counts, and total value of a single round of operation instead of simply doing the sorting. By using this device, user can not only have a bunch of coins sorted in order, but also obtain a total value of the change been sorted.
![](https://camo.githubusercontent.com/0267b7a774806e4ffb584e723d19384af93c7326599ac65ec82343e819d0db7b/68747470733a2f2f636f75727365732e6563652e636f726e656c6c2e6564752f656365353939302f454345353732355f537072696e67323031385f50726f6a656374732f736c323935345f67633533352f776562736974652f73616d706c655f636f6f6c5f776562736974652f706963732f70726f6a6563742e6a7067)


Project Objective:

The machine will be able to distinguish between one cents, 5 cents, dime, and quarter coins.
The machine will be able to collect the sorted coins with a relatively high accuracy.
The machine will keep track of the total value and the count of each kind after every operation.
The device should support running speed control at any time at user’s will.
The result of the detection (coin image) will be updated on the touch screen for users’ information.
Design

Feeding: There are two coin slots on two sides of the plate, and the rotating plate is mounted on a inclined surface. All the coins will be held in a "pocket" on the mounting surface, so when the slots on the rotating plate moves into the "pocket", it will carry up a coin fell in that slot and put it onto the conveyor belt. The speed of the rotating plate can be adjusted by the software to speed up or slow down the sorting process.

Sorting: The sorting operation of this design was entirely developed in software, where the captured image was processed and analyzed. For our design, the sorting algorithm was developed with using OpenCV and integrated some basic computer vision techniques: We integrated canny edge detection, houghcicrle transform, HSV color space transform, area calculation, color code extraction, etc. The sorting software output the prediction result back to the hardware control, which handles the coin collection.

link that i reffered:----->

https://courses.ece.cornell.edu/ece5990/ECE5725_Spring2018_Projects/sl2954_gc535/website/sample_cool_website/index.html#:~:text=Project%20Objective%3A,each%20kind%20after%20every%20operation.


***
## Pertinent Information 2

 https://youtu.be/4ZLjvlN6iL0

![](https://i.ibb.co/60R9pVN/akshay-diadram.jpg)




This video is about Coin sorting and counting Machine from Cardboard and Arduino with out Any Sensor

Hardware
1. Arduino mega
2. LCD 16x2  i2c
3. Resistor 1M ohm x4
4. Male Pin Strip
5. Wires


***

## Pertinent Information 3


![](https://i.ibb.co/BfzWL02/abishek-diagram.jpg)

It is Arduino based paper currency counting machine a sensor. Using IR sensor this machine counts and sorts the coins in different section with the help of an Infrared Sensor.



***

Pertinent information 4

component
arduino uno

IR sensor

breadboard

connecting wire

dc motor

LCD

Function:
Insert a coin at machine coin will be counted with respect in their size each sorting slot containes IR sensor each ir sensor wil detect the coin size 
IR sensor should sense the coins and gives high output value.



![](https://i.ibb.co/w75t885/kavashi-2.jpg) 




