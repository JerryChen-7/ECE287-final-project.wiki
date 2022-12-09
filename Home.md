### Welcome to the ECE287 Final Project wiki!
Created by Jerry Chen and Brad Gartner.

Made for the Altera DE2-115 FPGA and compiled using Intel Quartus Prime 19.1

------

## Video Demonstration

https://youtu.be/7CF0-W-G9Xw

## Game Description

Pong is a multiplayer arcade game where two players attempt to score on each other by getting the ball past the opponent’s paddle into their goal. To play the game on the DE2-115 FPGA board, player one, which is the red paddle, uses the button labeled KEY[3] to move the paddle up and the button KEY[2] to move the paddle down. Player two, which is the blue paddle, uses the button labeled KEY[1] to move the paddle up and KEY[0] to move the paddle down. After the ball makes contact with the paddle, the ball is sent back to the opposing player. The goal of the game is to score five points. If the ball goes behind the paddle and hits the wall, the scoring player is given a point that is displayed on the seven-segment display. A winner is notified when the player scores five points and their color fills the screen (red or blue). The user can easily pause the game by flipping the switch SW7 on the FPGA board.

## Background Information

To design this game on an FPGA board, the first step is to design a VGA (Video Graphics Array) controller. A VGA Controller creates the background and objects on a computer monitor by controlling each pixel. The only pins used on a VGA port to control the screen are pin 1 for the color red, pin 2 for the color green, pin 3 for the color blue, pin 13 for horizontal synchronization, and pin 14 for vertical synchronization. The pixel’s color can be controlled by implementing a 3-bit variable in your module representing each color. Each bit can be assigned a 0 for off and 1 for on. Combinations of the 3 bits can make up to 8 different colors. Monitors display pictures line by line and go from the top to the bottom. Each line is drawn going from the left to the right and has a 640 x 480 VGA video signal with a 59.95 Hz vertical frequency and 31.5 kHz horizontal frequency. Every pixel has a specific coordinate which allows the user to precisely create and place each one wherever on the screen. To move the “objects” (a block of pixels) such as the paddles and ball, multiple finite state machines (FSMs) need to be developed that allow the “objects” to move in multiple directions and update the screen as they move. This is done by changing the pixels around the “object” as it moves. An FSM is also required to create an imaginary barrier on the front of each paddle and the top and bottom of the screen so the ball can move and be redirected properly. This is achieved by creating statements that if the ball reaches a specific pixel on the paddles or the walls, the ball’s direction becomes inverted. This technique is replicated for scoring by creating an FSM that adds a point on the seven-segment display and resets the ball position if the ball passes a vertical line of pixels behind the paddle. Finally, an FSM is required for displaying the winner of the game by making the screen winner’s color once the seven-segment decoder reaches the desired digit. 

## Description of FSM
![Screenshot_20221207_055930](https://user-images.githubusercontent.com/117999351/206315465-d7bd060c-79b8-4020-a6d3-f2ba9fdefd6a.png)
![Screenshot_20221209_033713](https://user-images.githubusercontent.com/117999351/206791959-28b5bc07-e12c-495a-bd32-df52bc90043e.png)


## Conclusion

The project describes an example of one of the many uses an FPGA has and how algorithms learned from ECE 287 can be applied to Verilog. Designing a video game on an FPGA requires various components such as a VGA for display, seven-segment displays for keeping track of scores, and developing finite state machines in Verilog to control the game. When creating an FSM for a game, a state needs to be made for every possible change and outcome. Once those steps are completed, Quartus is used to assign pins on the FPGA board so chosen buttons, switches, and seven-segment displays can be used to utilize the game.

## Citations

VGA Module used in the project is from: https://github.com/Navash914/Verilog-HDL/blob/master/Lab7/vga_adapter.v

Parts of code for display: https://github.com/ChrisLalloMiami
