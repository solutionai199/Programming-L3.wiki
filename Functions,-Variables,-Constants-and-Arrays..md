# Functions
**window.onload:** <br>
//defines canvas and important variables for game setup <br>
**mainloop:** <br>
//runs 50 times a second <br>
//majority of functions will run through here <br>
**gameSetup:** <br>
//sets start positions and game variables that are necessary for game to run smoothy <br>

# Variables
  var mouseX = 0; <br>
  var mouseY = 0; <br>
  var mouseDown = false; <br>

  var yWall = 0; <br>

  var arrowCount = 0; <br>
  var maxArcherArrows = 0; <br>
  var maxPerArcher = 3; <br>

  var maxArchers = 3; <br> 
  var maxKnights = 3; <br>
  var maxTanks = 3; <br>
  var maxMages = 3; <br>

  var levelArcherCount = 0; <br>
  var levelKnightCount = 0; <br>
  var levelTankCount = 0; <br>
  var levelMageCount = 0; <br>
  var kRandomActionSelect = Math.floor(Math.random() * 3); <br>
  var aRandomActionSelect = Math.floor(Math.random() * 3); <br>
  var gameState = 'mainMenu'; <br>
  var name = ''; <br>
  var difficulty = 'easy'; <br>
  var difficultyPercentage = 1; <br>
  var maxHealth = 100; <br>
  var runOnce = true; <br>

  //movement

  //player 1 

  var aKeyPressed = false; <br>
  var dKeyPressed = false; <br>
  var wKeyPressed = false; <br>
  var sKeyPressed = false; <br>
  var spacePressed = false; <br>
  var qKeyPressed = false; //shoot <br>
  var xKeyPressed = false; //attack <br>
  var gravity = 0.1; <br>
  var jumpForce = -30; <br> 
  var jumping = false; <br>

  //player 1 <br> 
  var pXpos = 0; <br>
  var pYpos = 0; <br> 
  var pXspeed = 5; <br> 
  var pYspeed = 5; <br> 

  var player = new Player(pXpos, pYpos, P_SIZE, P_SIZE, 'blue', pXspeed, pYspeed); <br>

# Constants

  const A_KEY = 65; <br>
  const D_KEY = 68; <br>
  const W_KEY = 87; <br>
  const S_KEY = 83; <br>
  const SPACE_KEY = 32; <br>
  const Q_KEY = 81; <br>
  const X_KEY = 88; <br>
  const P_SIZE = 40; <br>


# Arrays