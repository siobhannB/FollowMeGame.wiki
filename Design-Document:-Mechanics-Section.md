**Mechanics:**

**Goals: **
The character’s movements should be fluid with no issues of stuttering or slowing down.
The player should be able to interact with in-game assets.
The UI should be simplistic and clean.
The camera should be able to follow and track the player’s movement.

**Description of features: **
Player movement and Control: Players can make the character walk by holding down any of the WASD buttons. However, the buttons differentiate from each other as each key determines a different direction for the character to walk towards. Holding the W key makes the character walk forwards, towards the end of the map. The S key makes the character walk towards the player, facing them. The A key makes the character walk to the left of the map. The D key makes the character walk to the right of the map. 
Players can also make the character run, by holding down the shift button whilst holding down any of the WASD buttons. Just like the walk mechanic the character will go in a certain direction depending on which of the WASD buttons are being held down, however the character will now run in that direction because of the shift button that is being held down simultaneously. 
When the player is not pressing any of these buttons, the character remains idle, facing the direction that the player was last heading towards. For example if the player was heading towards the end of the map and they let go of the button that they have been holding down. The character will immediately stop walking but remain idle, with its back towards the player. 
 
**Player Interaction: **Players can interact with in-game assets, these in-game assets include a missing poster, a signpost and various forest debris. In-game assets that can be interacted with by the player are symbolised by a pixel image of letter E floating over the game asset. 
The symbol of the letter E is used to let players know that they can interact with objects by pressing the E button and understand which items can and can not be interacted with, determined by whether an asset has the E icon floating above it.

The missing poster is located on a dead tree and can be interacted with by the player when they stand in front of it and press the E button. When they interact with the item, the image of the poster is enlarged so the player can get a closer look and see all of the details. On the poster is the word ‘missing’ at the top with an image of the character in the centre. The image of the character is smudged and has a massive tear across the face. The reason for this is that we do not want to give away that the missing child is the player, as that would ruin the mystery of the plot.
The function of the poster is to provide mystery on who the missing child is and reinforce the idea that the player is looking for this missing child. The signpost is two rocks located at the start of the tutorial. One rock has an image of an arrow pointing left carved into it, whilst the second rock has an image of the WASD keys carved into it.  When the player interacts with the second rock, a text box appears telling the player what the character thinks about this signpost.

The function of the first rock is to provide direction towards an area the player can go to in order to get used to the game’s movement controls. The function of the second rock is to show the player the main controls for the character, by displaying the WASD buttons as an image.
The forest debris is made up of ruined posters that the player can find lying on the ground. When the player interacts with the ruined posters, an ‘inner-thoughts’ text box pops up about how the character can not read it. The function of these ruined posters is to give the player a sense that something is being hidden from them, and should give them motivation to solve the mystery presented by the semi-readable poster.

**Game UI:**  The UI in-game will be clean and simplistic, containing only the title screen, the pause screen and the inventory.  The title screen will display the game’s title, the start button, the options button and the exit button. The function of the options button is to hold the sound settings, which the player uses to adjust the volume of the sounds that play in-game to their liking. The player can adjust the volume by clicking and dragging the circle icon on the meter back and forth. Dragging the circle back makes the volume quieter whilst dragging the circle forward makes the volume louder.

The pause screen will display the resume and quit button. The function of the resume button is allowing the player to resume the game and continue playing. The player will be able to resume their game by pressing the button that says resume. Doing this takes the player back to the game screen.  The quit button will be displayed below the resume button. Its function is to allow the player to quit the game, when the player quits the game they are taken back to the title screen. This is done when the player presses the quit button.
The inventory will contain the weapons that the player can use against NPC enemies. The primary function of the inventory is displaying and containing the weapons that the player has on hand. It will be simplistic and clean in design as all the other UI are.

**Camera**: The camera will be able to follow and track the player’s movements by having the camera being a parent object of the character asset. The function of the camera is to keep track and not lose sight of the player in-game.

**NPC behaviour:**
The Bat/minotaur is the first NPC of the game. This NPC is hostile but appears blind, and will attack the player if they make any sound moving around the monster’s area. The monster may be triggered to attack if a) the player steps on a twig on the ground and makes a noise, b) the player runs or moves when the monster is listening closely, or c) the player hits the monster with a rock. The monster has two attacks, the charge attack, where it rushes in a straight line to destroy everything in its path and the Swipe attack, where the monster lashes out an arm if the player stands too close. This monster is very fast while charging, but slow when it can’t hear the player.

The Wisp (initially named Whispur) is the second NPC, though it doesn’t feature heavily in the tutorial section of the game. The player can interact with it if they can reach it, and it often talks to the player and gives them “advice”. Whispur will eventually be revealed as a secondary antagonist and although it appears to be helping the player complete their objective, following Whispur’s advice throughout the game will result in the player reaching the “Bad Ending”. Whispur does not attack the player and has no special abilities. However, it is able to move through solid objects and move without limits.


