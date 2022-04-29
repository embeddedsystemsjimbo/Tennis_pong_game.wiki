This is a small "Pong" inspired tennis game I created based on a university project from my Digital System Engineering course. The joypad buttons controls both left and right tennis paddles. The seven segment display shows the score of each player from 0-9. 

Designed and implemented using Xilinx Vivado w/ ModelSim using VHDL on a Diligent Basys3 development board (Artix7 FPGA). 

See code comments for details on game operation. 


See a short video below: 

https://youtu.be/wwBXQ-vbp3Y


![IMG_0402 2](https://user-images.githubusercontent.com/76194492/156704739-a12dec2b-15c3-4d72-96e1-3c0bbe50a797.jpg)


***

Introduction:

We take for granted that video games are pieces of software written to run on a variety of microprocessors found in home computers, game consoles or handheld devices. However, in the not-so-distant past, before the creation of the microprocessor, video games existed as purely discrete combinational circuits. This project hopes to recreate the experience these early video game designer may have experienced creating video game not with software, but with circuits. With the use of modern FPGA tools such as Xilinx Vivado and the Digilent Basys-3 FPGA development board featuring the Artix-7 FPGA chipset, this project will recreate the famous “Pong Game” first released in 1972 by the famous Atari Corporation. The original “Pong” game consisted of two paddles that players use to volley a ball back and forth across the screen. This Tennis themed take on “Pong”, will add a colorful tennis court background in addition to swapping out the rectangular paddles from some “bitmap” based tennis racket sprites. Furthermore, the score of the game will be displayed on a seven-segment-display as opposed to a counter at the top of the screen for simplicity sakes (See Figure 1). Through the creation of this game the topics of VGA implementation, FPGA I/O interfacing and practical experience implementing high performance signal generators on-chip with custom logics circuits will be explored. 

Specifications:

1) 640x480 resolution output through VGA.
2) 60hz screen fresh rate.
3) Two horizontal movement user-controlled paddles.
4) One ball with horizontal and vertical movement.
5) Score keeping mechanism. 

Block Diagram: 

![image](https://user-images.githubusercontent.com/76194492/165983144-73debe03-c448-4f79-bd3b-4b249c0c3f74.png)
Figure 1: Tennis themed “Pong” game block design. 

Theory, Design and Implementation:

![image](https://user-images.githubusercontent.com/76194492/165983196-c016c16c-e6c8-4a2f-bdc2-f09593becdbb.png)
Figure 2: Paddle Controller / *Paddle Algorithm (See paddle_controller.vhd and paddle algorithm.vhd for details)

The Paddle Controller module (See Figure 2) receives button press inputs from the user and updates the horizontal paddle position based on a counter mechanism. This serves several purposes in the game, the most import being the paddle to ball interaction. Consequently, paddle position is relayed to the Ball Controller module which controls the point scoring mechanism in the game and will be elaborated in the Ball Controller description. The Paddle Controller also references Bitmap data stored in the ROM module pertaining to the tennis racket sprite to display on screen. Hence, based on the horizontal and vertical counter computed in the VGA sync module, this module indicates to the VGA controller module via a draw command when to display the tennis racket pixels on screen. Another function of this module is providing a mechanism to control paddle movement speed. This is accomplished by only periodically updating the position of the paddle through use a counter mechanism when the user presses a button. This limits the amount of movement from a maximum of every clock cycle to a multiple of clock cycles slowing the paddle movement speed.  This is done to increase or decrease the difficulty of the game. 

