# A S 9 1 8 9 6  &  A S 9 1 8 9 7
_Use advanced programming techniques to develop a computer program & Use advanced processes to develop a digital technologies outcome_

I am required to create a simple dodge type game, in a game-type format for a specific task. You are required to create a simple game for a class of seven-year-olds to play. The game should be animated where the player can move an object up or down to avoid (or hit depending on what your game objectives are) other objects moving left to right (or right to left) across the game area. You need to decide on how a player is to gain or lose “points” or gain and lose “lives”. Also, as their score increases the game becomes harder to play.  

In this case, I have chosen to create a dodge type game with the target audience of seven-year-olds. Although I am aware of the stereotypes around that age group, and the problems that come with reinforcing such, from experience, i.e. with younger cousins, and having been in that category myself, I am creating a game which I believe would be suitable for that age group. This means that I will create a game which:

### Specifications
* On starting the player should be given the game’s instructions and objective.
* The player’s name can only consist of letters. 
* The number of lives a player can have is 5.
* The level of difficulty will increase as the player’s score gets higher. (This means the speed of the various villans will increase). This intern will increase the players in-game ‘level’.

### Inputs and outputs, and variables
 **about inputs, outputs, variables, and processing** Inputs are the information that is operated on by the player. The outputs are the parts that are processed by the system. Variables are elements that can take on more than one value during the game. And the processing is the parts of the game that need to be plugged through the system to produce an outcome. These four features determine how the game looks to the individual player. For my game these are: 
* **Inputs:** Player’s name, mouse click to pause and stop the play, moving the mouse to move the character up and down to avoid the villain of each level, the option to select which character to play as, the option to level up if a certain amount of blasts.The user can also select which character they would like to play as.
* Outputs: Display player’s name, score, number of lives, and level. The villains will also move horizontally towards the character and the hero will move up and down to avoid such villain's.
* **Variables:** The score as an integer, lives as an integer, level as an integer, the hero as an Image, areaVillain, (the antagonist of the level)  as a rectangle, the villain image inside the rectangle, the level that can be selected, the powerup inside the game.
* **Processing:**  The program needs to use a timer to move the villains across the game area (PnlGame). The program also needs to check for collisions between the hero and the villains, whether the villains have reached the right of the game area. Then update the score, levels and lives as appropriate. If a certain level is reached the villain’s speed will be increased, and if a certain score is reached then the appropriate map will appear. Another timer will be used to animate the hero moving. The program needs to scan for a mousemove event to see whether the mouse has moved up and down and if so move the hero. 
