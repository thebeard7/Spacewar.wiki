Welcome to the Spacewar wiki! 

The problem I will be dealing with is the implementation of the game Spacewar into Verilog that takes in a combintaion of FSMs and VGAs. The goal of the project is to make an almost exact replica of the game with North, South, East, and West movement along with the ability to move on a diagnol. ALong with that to able for the ship to shoot from the front position no matter where it is on the screen. When it goes off the screen it is positioned on the opposite side of the screen like how Pac Man works when you enter a tunnel. 

In order to understand the problem at hand you need to have some understanding of how Verilog works, FSMs, and VGAs in order to project the problem and be able to play the game. You want to make a file that contains the game code itself and one that contains the VGA, then you can run it through a top level file that instantiates the files with the proper input and output values in order for the file to run properly. 

The only results I have are from my C code that shows what the game should look like before any other additional changes were to be made. 
https://github.com/user-attachments/assets/ca933547-9d44-4942-9b3d-d7aa8ce84064
This short video shows how the functionality of the game should work as both ships start by moving back and forth gravitating towards the center star which means that there is a law of gravity incorporated into the game as well. 

As of now I have not been able to get any projection onto the screen but have been able to have the code compile 100% whith no errors, so I believe there is something wrong with the VGA.

Here is the link to my GitHub containing the code I used.
https://github.com/thebeard7/Spacewar


