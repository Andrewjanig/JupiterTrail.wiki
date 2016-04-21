The structure of the game is as follows:

**Aim of the game:**
The aim of the game is to traverse the universe and overcome any and all challenges in hopes of reaching the fabled colony on Jupiter where wealth, fame and happiness is abundant and experienced by all. Once the player is comfortable completing the game they may compete for a high score, this score will be calculated based on the amount of time taken, unspent money gathered and remaining items at the end of the game.

**Controls:**
Being a text-based RPG the user will have to interact with the game via entering text based commands in the form of strings of text, characters and integers. The player will automatically navigate the Universe between checkpoints, stopping at each one to perform damage control and plan provisions for the journey ahead. Positive and negative events will occur at random intervals and at a random chance (for example 5 positive and 5 negative events within the 10 intervals of moving from one checkpoint to another). The player will lose the game if they do not handle negative effects appropriately, otherwise the player will beat the game by reaching Jupiter _dead or alive_.

**Entities:**
- The player
- Items
- Monsters
- A shopkeeper (one present at every checkpoint)
- Checkpoints (Locations)
- The spaceship (the vehicle which the player pilots)
- Events - Positive and Negative (Monsters being one of the negative events for example)

**Interfaces:**
The game will have an interface for the following windows:

**_Start Menu_**
The first screen that the user will see, it will hold the following options:
- New Game
- High Score
- Options
- End Game

**_Character creation screen_**
The second screen the user will see; allowing them to customise their adventure by providing a name for their character and selecting a difficulty. **SIDENOTE:**(difficulty will influence how frequently good and bad events happen)
Options:
- Enter character name
- Enter journey difficulty
- Go back to main menu

**_Welcome screen_**
The first "in-game" screen that the user will encounter. This screen will describe the goal and provide context for the journey.
Options:
- Text box with flavor text

**_Provisions screen_**
The first of many screens that the user will encounter in-game. This interface will allow a user to see the maximum carry capacity of their ship (in kilograms) and the items which they are allowed to begin the journey with as well as their corresponding weights. Here the user will be able to balance the items necessary to a successful voyage to the first checkpoint.
Options:
- Interface showing the list of items to begin the game with (Fuel, Rations, Medicine, Water, Electrical Tape and Engine oil)
- Main menu
- Begin Journey (Confirmation screen asking if the user is sure will pop up if this option is chosen)

**_Journey screen_**
The screen that will show when a journey is in progress. This is the screen that will provide textual feedback to the user of events that occur during the trip. This screen will appear at the beginning of the game and between each checkpoint until the end destination is reached.
Options:
- None

**_Checkpoint navigation screen_**
The screen that will appear when the user successfully arrives at a checkpoint, it will provide a selection of choices which the user can explore before taking the next step in the game.
Options:
- History (provides a paragraph of text describing the checkpoint)
- Shop (a shopkeeper that purchases and sells items, prices and stock can vary between 0 and greater amounts)
- Rest (lengthens the journey but bolsters the health and morale of the player and their crew)
- Begin Journey (Confirmation screen asking if the user is sure, another screen will pop up reminding the user to visit the store if they have not done so already)

**_Success screen_**
The screen that will appear when the user arrives at Jupiter! A simple text box congratulating the player.
Options:
- Score Screen
- Main Menu
- Quit

**_Failure screen_**
The screen that will appear should the user perish before reaching Jupiter. A simple text box describing what caused the user to perish along with a list of options.
Options:
- Score Screen
- Main Menu
- Quit

**_High Score screen_**
The last screen that the user will encounter before termination of the current "run". This screen will display the number values and statistics of the player at the end of the game as well as a calculated Final Score.
Options:
- Score Board
- Main Menu
- Quit

**_Score Board screen_**
The last screen the user will see before being returned to the main menu. Shows a list of scores earned by players who have beaten the game.
Options:
- Main Menu
- Quit


 