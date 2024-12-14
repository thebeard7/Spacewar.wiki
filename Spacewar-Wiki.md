Welcome to the Spacewar wiki! 

The problem I will be dealing with is the implementation of the game Spacewar into Verilog that takes in a combintaion of FSMs and VGAs. The goal of the project is to make an almost exact replica of the game with North, South, East, and West movement along with the ability to move on a diagnol. ALong with that to able for the ship to shoot from the front position no matter where it is on the screen. When it goes off the screen it is positioned on the opposite side of the screen like how Pac Man works when you enter a tunnel. 

In order to understand the problem at hand you need to have some understanding of how Verilog works, FSMs, and VGAs in order to project the problem and be able to play the game. You want to make a file that contains the game code itself and one that contains the VGA, then you can run it through a top level file that instantiates the files with the proper input and output values in order for the file to run properly. 

The only results I have are from my C code that shows what the game should look like before any other additional changes were to be made. 
https://github.com/user-attachments/assets/ca933547-9d44-4942-9b3d-d7aa8ce84064
This short video shows how the functionality of the game should work as both ships start by moving back and forth gravitating towards the center star which means that there is a law of gravity incorporated into the game as well. 

As of now I have not been able to get any projection onto the screen but have been able to have the code compile 100% whith no errors, so I believe there is something wrong with the VGA.

I was able to get an output on my screen and all it was the two squares that represent the two individual players. The two squares did not do anything when the program. They did not move or shoot. I believe that the reason for this was a memory issue in my code that caused it to not process an input and move the squares. I think that if I had taken a little more time on the code itself I could have found the exact problem but you gotta live with the consequences.

All in all I loved working on the project itself. It gave me a great deal of a challenge trying to mess around with the code to get the output I was wishing for. I would like to say thank you for the semester, I have learned a lot about the subject and hope that I expand on it in the future with my Robotics Engineering major.

Here is the link to my GitHub containing the code I used.
https://github.com/thebeard7/Spacewar


