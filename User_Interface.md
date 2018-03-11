## Workflow of menus ##

### Introduction ###
**1. Initialization screen** (weird screen) - lasts 3.00 sec approx.



![First screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0000.png)

**2. Neo-Geo screen** - lasts 7.75 sec approx.



![Second screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0001.png)

**3. Visco Games** - lasts 3.15 sec approx.



![Third screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0002.png)

**NOTE:** All these images have it's own **animations**. These are **not included in this section**, as can be seen.

### Menus ###
**1. Insert Coin screen**, 2 automatically controlled spaceships in-game used as background – 35.00 sec approx.
   
![Insert Coin screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0003.png)
  
   * **Andro Dunos** and **Visco Games** logos will appear at 25.00 sec approx (from Insert Coin screen) – lasts 5.00 sec approx.

![Insert Coin screen 2](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0005.png)
   
* **Andro Dunos best records** – lasts 5.00 sec approx, after Andro Dunos logo in Insert Coin screen.

![Insert Coin screen 3](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0006.png)

   **NOTE:** If the Player still doesn’t press the key to insert a coin, a loop is executed and brings the player screen to the Neo-Geo screen, and so on. When it reaches the Insert Coin screen, the background of the in-game gameplay is changed to another one.

**2. Main Menu screen** (if the player inserts a single coin). Maximum credits/coins: 99.
   * If the player inserts more than 1 coin, the text at the middle changes to let the players know they can play together, like so: "Press 1P or 2P START". ALso, there is a 30 seconds timer, which will start the game automatically if the player doesn't insert a coin.

![Main menu screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0010.png)

**3. Tutorial screen** 
   * A short tutorial appears in the screen to show the player how to play the game.

![Tutorial screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0011.png)

**4. Take-off screen**
   * The spaceship that the players will use appears doing take-off to the space.

![Take-off screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0013.png)

**5. First level screen**
   * This screen warns the player that the game is about to start!

![First level screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/0014.png)

**6. Continue screen**
   * This screen appears when the player dies. However, the player can use credits to revive.

![Continue screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/Continue.png)

**7. Stage clear screen**
   * This screen appears when the player completes a level. If he hasn't picked up all the Bonuses, there will be no bonus. If the player picks some Bonuses, there will be bonus points.

![Stage clear](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/Stage%20Clear.png)
![No bonus](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/Clear%20bonus2.png)
![Bonus](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/androdun053.png)

**8. Game Over screen**
   * This screen appears when the "Continue screen" counter reaches 0 and stops. This means the current game is over.

![Game Over screen](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/Game%20Over.png)

* If the player had a good score, it is given the option to write his/her correspondent name. Only three characters allowed.

![Name input](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/Insert%20name.png)

* Here the player can see the best scores.

![Best score after](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/Score%20after%20game.png)


**9. End credits screen**
   * When the player completes the game, end credits will start to scroll down.

![End credits screen](https://github.com/jorgegh2/Project1/blob/master/docs/Levels/Final%20Boss/End%20credits.png)
 
## HUD Analysis ##
![HUD](https://github.com/jorgegh2/Project1/blob/master/docs/User_Interface/HUD.png)

* **Player 1 score:** current score of the player 1.
* **Player 2 score:** current score of the player 2. If there is no player 2, it stays at zero.
* **Weapon type:** The player can change its weapon 4 times. It can be powered up by picking up the power-ups.
* **Lives:** number of lives that the player has. It starts at three lives. If the player loses all his lives, it will be needed to use a credit to continue.
* **Weapon specs:** **First spec:** secondary weapon change. For example, the laser. **Second spec:** projectiles that follow the enemies automatically. **Third spec:** shields.
* **Weapon state:** If the player picks up the Superattack power-up, the spaceship will be able to do a Superattack. The weapon state bar has to be filled up from left to right in order to do the Superattack.
* **Best score:** Highest score achieved in the game.
* **Player 2 join option:** Whenever a second players wants to join, an additional credit will be needed. If there are enough coins, the second player will need to just press the optimum button to join.
* **Total coins:** Total amount of credits or coins.


**IMPORTANT:** Click [here](https://github.com/jorgegh2/Project1/tree/master/docs/User_Interface) to check out our repository where these images are stored.

## Spritesheet of all the UI elements ##
Click [here](https://github.com/jorgegh2/Andro_Dunos/tree/master/Sprites/UI%20_%20level%20elements) to see the User Interface spritesheets.

Go to **[Home](https://github.com/jorgegh2/Andro_Dunos/wiki)**