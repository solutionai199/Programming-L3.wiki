# Functions

## Game file

**window.onload:** <br>
> Defines canvas and important variables for game setup. 

**mainloop:** <br>
> Runs 50 times a second, majority of functions will run through here.

**gameSetup:** <br>
> Sets start positions and game variables that are necessary for the game to run smoothly. 

**loadImages:** <br>
> Stores all the images required for the game into an array which can be called upon later as a variable for simplicity. 

**drawMenu:** <br>
> Displays the menu screen and related boxes for selection, also includes the hover feature for user consideration. 

**buttons:** <br>
> Checks for each of the buttons if the user has clicked on it and then runs the name function.

**nameRecorder:** <br>
> This function is responsible for the user inputting their name by checking all the keyCodes including backspace and numbers and has been tested for unexpected entries. 

**healtBar:** <br>
> Displays the player's current health on the canvas, allowing for clear system feedback. 

**nextLevel:** <br>
> Is the function for progressing the game, will activate once the conditions for clearing a level are met. 

**mouseAction:** <br>
> Returns the position of the mouse. 

**keyPressed(evt):** <br>
> Detects when a key has been pressed and if the key codes are related to the actions for the game it will change the corresponding variable. 

**keyReleased(evt):** <br>
> Detects when a key has been released and if the key codes are related to the actions for the game it will change the corresponding variable. 

**drawImage:** <br>
> Setup function for drawing an image onto the canvas 

**drawLine:** <br>
> Setup function for drawing a line object onto the canvas, a bit more complex than the image. 

**drawTriangle:** <br>
> Setup function for drawing a triangle shape onto the canvas. 

**drawSquare:** <br>
> Setup function for drawing a square object onto the canvas. 

**drawText:** <br>
> Setup function for drawing text onto the canvas. 

## Enemies file
### **Knight:** <br>
**constructor(x, y, w, h, c, xSpeed, ySpeed)** <br>
> Stores the variables for defining the knight class  

**drawRect:** <br>
> Sets up the variables to draw the knight

**movement:** <br>
> Has the limits of where the enemy can move to on the canvas but its AI movement path is decided randomly into three different functions.

**randomLocation:** <br>
> Chooses a random coordinate on the canvas and stores it into an array, then the knight will move towards that coordinate and wait for further instructions.

**attackPlayer:** <br>
> This function will make the enemy simply move in the shortest path to the player and attack them.

**decoy:** <br>
> The knights will move to the top and bottom of the screen, then moves across on the x-axis until parallel to the player, then runs the attackPlayer function.

**xDistance:** <br>
> Calculates the horizontal distance between the knight and player.

**yDistance:** <br>
> Calculates the vertical distance between the knight and player.

**attack:** <br>
> Checks if the player is inside the range of a certain zone which is called the attack range and then will 'attack' the player every 1.5 seconds if inside the attack range.

### **Archer:** <br>
**constructor(x, y, w, h, c, xSpeed, ySpeed, maxArrows)** <br>
> Stores the variables for defining the archer class.

**drawRect:** <br>
> Sets up the variables to draw the archer.

**movement:** <br>
> Movement for the archer, will move to the back of the canvas and shoot from range, changing y position every so often.

**checkPast:** <br>
> Checks if any tanks or knights are in the level and will wait for them to move out first, following in afterwards acting as the rear support.

**shooting:** <br>
> If the conditions are met and the cooldown is ready then the archer will push a projectile.

### **Tanks:** <br>
**constructor(x, y, w, h, c, xSpeed, ySpeed)** <br>
> Stores the variables for defining the tank class.

**drawRect:** <br>
> Sets up the variables to draw the tank.

**movement:** <br> 
> Movement for tank, including the limits and pathing.

**attackPlayer:** <br>
> Will target the player and attack them if in range.

### **Mage:** <br> 
**constructor(x, y, w, h, c, xSpeed, ySpeed, maxProjectiles, maxInitialPs)** <br>
> Stores the variables for defining the mage class.

**drawRect:** <br>
> Sets up the variables to draw the mage.

**distance:** <br>
> Calculates the distance in between player and mage.

**movement:** <br>
> Movement for the mage, if the distance between player and mage is less than 600 then it will move towards the player until it is in range.

**shooting:** <br>
> The mage will shoot an initial 'targeter' circle and then after a delay will spawn the actual projectile if the conditions are right.

## Player file

### **Player:** <br>
**constructor(x, y, w, h, c, xSpeed, ySpeed, maxArrows)** <br>
> Stores the variables for defining the player class.

**drawRect:** <br>
> Sets up the variables to draw the player.

**movement:** <br>
> Movement for the player, for each the corresponding key presses the player will move in the direction of the input.

**depth:** <br>
> Shrinks and grows the player's height if moving along the canvas y-axis in order to create a 'depth' feel to the game.

**attackRange:** <br>
> Determines the range between the enemy and player and will return true if inside it.

**attacking:** <br>
> Runs through a for loop to determine which enemy is inside attackRange and then executes the attack, damaging the enemy.

**shooting:** <br>
> Function for pushing a projectile for player.

**gameOver:** <br>
> If the player's health is equal to zero then it will run the gameOver function, stopping the game and displaying the loss screen.

## Projectile file

### **PlayerProjectile:** <br>
**constructor(x, y, w, h, c, xSpeed, direction)** <br>
> Stores the variables for defining the player class.

**drawRect:** <br>
> Sets up the variables to draw the player's projectile.

**movement:** <br>
> sets movement across canvas based on the player's direction (ie left or right).

**outOfBounds:** <br>
> returns true if the projectiles array has gone outside the canvas.

**hitItem:** <br>
> Checks if has hit item collision.

**hitKnight, hitArcher, hitTank, hitMage:** <br>
> Determines if that item is one of the enemies. 

**knightCollision, archerCollision, mageCollision, tankCollision:** <br>
> Runs through the array of the enemy and finds which one it hit, minusing its health and if less than zero deleting it.

### **archerProjectile** <br>
**constructor(x, y, w, h, c, xSpeed)** <br>
> Stores the variables for defining the archer's projectile.

**drawRect:** <br>
> Sets up the variables to draw the archer's projectile.

**movement:** <br>
> sets movement across canvas based on the archer's direction (ie left or right).

**outOfBounds:** <br>
> returns true if the projectiles array has gone outside the canvas.

**hitItem:** <br>
> Checks if has hit item collision.

**hitPlayer:** <br>
> returns if the projectile has hit the player.

**playerCollision** <br>
> Takes off player's health from the hitPlayer function and will run the gameOver function if health is equal to zero.

### **mageInitial** <br>
**constructor(x, y, r, c)** <br>
> Stores the variables for defining the mage's inital projectile.

**drawRect:** <br>
> Sets up the variables to draw the mage's inital projectile.

### **mageProjectile** <br>
**constructor(x, y, r, c)** <br>
> Stores the variables for defining the mage's projectile.

**hitItem:** <br>
> Checks if has hit item collision.

**hitPlayer:** <br>
> returns if the projectile has hit the player.

**playerCollision** <br>
> Takes off player's health from the hitPlayer function and will run the gameOver function if health is equal to zero.

## Level file

**KnightPush:** <br>
> function to push the knights into the level array.

**archerPush:** <br>
> function to push the archers into the level array.

**tankPush:** <br>
> function to push the tanks into the level array.

**magePush:** <br>
> function to push the mages into the level array.

***




# Variables
  var mouseX; <br>
  var mouseY; <br>
  var mouseDown = false; <br>

  var yWall; <br>

  var arrowCount; <br>
  var maxArcherArrows; <br>
  var maxPerArcher; <br>

  var maxArchers; <br> 
  var maxKnights; <br>
  var maxTanks; <br>
  var maxMages; <br>

  var levelArcherCount; <br>
  var levelKnightCount; <br>
  var levelTankCount; <br>
  var levelMageCount; <br>
  var kRandomActionSelect; <br>
  var aRandomActionSelect; <br>
  var gameState = 'mainMenu'; <br>
  var name = ''; <br>
  var difficulty = ''; <br>
  var difficultyPercentage; <br>
  var maxHealth; <br>
  var runOnce = true; <br>

  //movement

  //player 1 

  var aKeyPressed = false; <br>
  var dKeyPressed = false; <br>
  var wKeyPressed = false; <br>
  var sKeyPressed = false; <br>
  var spacePressed = false; <br>
  var qKeyPressed = false; <br>
  var xKeyPressed = false; <br>
  var gravity; <br>
  var jumpForce; <br> 
  var jumping = false; <br>
  var levelCounter; <br> 
  var currentLevels; <br>


  //player 1 <br> 
  var pXpos; <br>
  var pYpos; <br> 
  var pXspeed; <br> 
  var pYspeed; <br> 

  var player = new Player(pXpos, pYpos, P_SIZE, P_SIZE, 'blue', pXspeed, pYspeed); <br>


***


# Constants

  const A_KEY; <br>
  const D_KEY; <br>
  const W_KEY; <br>
  const S_KEY; <br>
  const SPACE_KEY; <br>
  const Q_KEY; <br>
  const X_KEY; <br>
  const P_SIZE; <br>


***


# Arrays
  var knights = []; <br>
  var archers = []; <br>
  var tanks = []; <br>
  var mages = []; <br>

  //projectiles <br>
  var playerArrows = []; <br>
  var archerArrows = []; <br>
  var mageInitialPs = []; <br>
  var mageProjectiles = []; <br>

  imgs = []; <br>
  var randomLocation = []; <br>
  var levels = [];

