### Pseudocode
Pseudocode is the notation which is a simplified version of code. In my case my Pseudocode will write the simplified, (English) version of what my code is actually doing. This is the basic outline: 

Load the Beginning form,
When the name has been typed in and it is appropriate, 
And the play button is clicked, then load the select character form,

If Megara is selected then make the character to play as Megara
Or if Hercules is selected then the user will play as Hercules
Then load the Level One Form

Load the primary screen.
Declare the variables that will be used.
Display the objective
When loaded enable all the timers to start the game.

Repeat
Move villain across the screen.
Move the player’s character up and down in response to the mouse movement.
If a villain reaches the right of the screen then
Place villain at the left of the screen
	Increase score by 1.
	Display the score.

If a villain hits the player’s fairy then
	Decrease lives by 1
	Display the lives

If players score is equal to a certain amount then
Stop the timers, and pause the game,
Hide the form 
Open a map which corresponds the level that the player is up to
Close the level one form
 
When the player clicks begin on the level that they are up to
The map will hide,
Level one will reopen and the speed of the villain, the villain image and background will change o correspond with the level
The map will close

Repeat Until the User reaches level twelve and completes the quest
Or the user clicks quit  
Or the user runs out of lives and they lose the game
Then the game will close or the user can play again
