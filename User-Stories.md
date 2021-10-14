# Requirements, User Stories, and Acceptance Tests

## Non-Functional Requirements

- Java 8+
- No
  - Database or other software packages that need to be installed
  - Javascript UIs
- [JavaFX](https://openjfx.io/)
  - We anticipate using this for our in-application graphics
  - The reasoning for this choice is that JavaFX is a powerful framework that is capable of doing the graphics we need for this application, it is open source and has a permissible license, it is very actively developed and maintained, and it has good documentation and a decent-sized community around it.

## Board Game Editor User Stories

_User: Game Developer (Marius)_

### User Story 1: Marius, the game developer, launches the application

Marius opens the application by selecting to run it in the JVM on his local machine. Upon selecting to run the application, it loads and Marius is taken directly to a menu. This does not require him to login, or to be connected to the internet. In the menu, he is shown two options: &#39;Play&#39;, and &#39;Edit&#39;.

#### Example of Application Main Menu

![](https://raw.githubusercontent.com/david-fisher/320-F21-Track-1/main/docs/img/mainMenu.png)

### User Story 2: Marius, the game developer, selects what to open in the Game Editor

Marius selects &#39;Edit&#39;. The application now displays three selectable buttons labeled &#39;From Scratch&#39;, From &#39;From Template&#39;, and &#39;From Existing&#39;. Marius has the option to start designing the game board from a blank board, use an existing template, or edit a previously saved game by selecting the associated button.

#### User Story 2.1: Marius, the game developer, chooses to create a new board game from a blank board

Marius selects the &quot;From Scratch&quot; button and is brought to the GUI editor with an empty board canvas.

#### User Story 2.2: Marius, the game developer chooses to create a new board game using a template

Marius selects the &quot;From Template&quot; button, and is brought to a page where he can scroll through all of the existing template options that he can pick from. He picks one of the templates and is brought to the GUI editor with the template board on the board canvas.

#### User Story 2.3: Marius, the game developer chooses to edit a previously created/saved game

Marius selects the &quot;From Existing&quot; button, and is brought to a page where he can scroll through all of the user created games that have been previously saved to the system. He clicks on the game he wants to open in the editor and the interface changes to the editor GUI.

#### Example of Menu to Open Editor

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/chooseGameTypeToEdit.png)

#### Example of Menu to Choose Existing Game to Open in Editor (Similar for Opening a Template)

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/openSavedGame.png)

### User Story 3: Marius, the game developer, explores the game editor

After Marius, the game developer, has selected what he wanted to open in the editor, the application changes the display to that of the Game Editor GUI. This is a &#39;panel based&#39; graphical board game editor. Marius can see a panel to the left with a variety of game board tile shapes. Most of the center of the screen is occupied by the game board itself. Marius can drag shapes from the left side panel onto the board to create the board he wants. At the top of the interface is another panel with some other options that open different menus over top of the center display that displays the game board by default. The options function like &#39;tabs&#39; and include a button to switch to the rule editor, the board editor, the RNG menu and the save game menu.

#### Example of the Editor UI with Board Editor Selected

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/boardEditor.png)

### User Story 4: Marius, the game developer, modifies the board game design

#### User Story 4.1: Add a shape to the board canvas

Marius, the game developer, selects a shape from the general shape library to add to the board canvas. He can drag the shape from the library to a specific position on the board canvas.

#### User Story 4.2: Move a shape on the board canvas

Marius, the game developer, selects and drags a shape that is on the board canvas to another position on the canvas

#### User Story 4.3: Resize a shape on the board canvas

Marius, the game developer, selects a shape that is on the board canvas and drags one of its &quot;grab&quot; handles to make the shape smaller or larger.

#### User Story 4.4: Rotate a shape on the board canvas

Marius, the game developer, selects a shape that is on the board canvas and drags the rotation &quot;grab&quot; handle to rotate the shape around the shape&#39;s center point.

#### User Story 4.5: Delete a shape on the board canvas

Marius, the game developer, selects a shape that is on the board canvas and deletes it using the Backspace or Delete key.

### User Story 5: Marius, the game developer changes tile/shape properties

Each tile/shape in the board game is designed with either a background color or an image and some text.

#### User Story 5.1: Change a shape&#39;s color

Marius, the game developer, selects a shape that is on the board canvas and then clicks the small color wheel displayed next to it. This opens a color picker and the developer can drag a pin to the desired color.

#### User Story 5.2: Change a shape&#39;s background image

Marius, the game developer, selects a shape that is on the board canvas, selects the &quot;Add Background Image&quot; Button and picks an image to use either from the existing image library or uploads a new image.

#### User Story 5.3: Add text to a shape

Marius, the game developer, double clicks a shape that is on the board canvas, selects the text box inside the shape to type or paste the text.

### User Story 6: Marius, the game developer, changes the RNG mechanics

Marius now wishes to change the mechanics of his game&#39;s random number generator (RNG) system. He selects the tab in the upper editor menu. This opens the RNG menu over the &#39;center&#39; and &#39;left panel&#39; portions of the UI. This UI has three options. The top one is a blank field. Marius clicks this field and a drop down appears with the choices spinner and dice in it. Marius selects dice and looks to the next option. The next option is an integer input field labeled quantity. Marius chooses 2 for the quantity. He now has two dice as his RNG. Finally, he looks at the last option which is a pair of signed integer input fields labeled range. Marius inputs 1 into the first field and 6 into the second field. He has now created a random number generator for his game that rolls two dice with sides 1 through 6 on each.

#### Example of UI with RNG Editor Open

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/rngEditor.png)



### User Story 7: Marius, the game developer adds game rules

Marius, the game developer, is in the Game Editor GUI. He then presses a button that says &quot;Edit Game Rules,&quot; which opens the rule-editing interface. In the interface, Marius presses the &quot;Add Rule&quot; button which opens a menu with an array of options.

#### User Story 7.1: Marius, the game developer adds a tile rule

Marius chooses &quot;Tile Rule&quot; and is prompted to select a tile to add a rule to. He selects Tile 5 and is shown empty boxes that correspond to game events; next to them is a side box containing nodes representing game actions. These actions can be dragged to the event boxes to link them to an event. The events are: On Tile Enter&#39; and &#39;On Tile Exit&#39;. The actions are: &#39;Move player to…&#39;, &#39;Give player..., and Take from player…&#39;. The side box also holds game objects such as &#39;points&#39;, &#39;cards&#39;, and &#39;tiles&#39;, as well as the logical node &#39;and&#39;. Marius drags &#39;Give player...&#39; to the event &#39;On Tile Enter&#39;. The GUI now displays this action node in the event&#39;s box. He then drags the &#39;points&#39; game action next to it. This displays an empty field in which the user can submit the value of points to be given. Marius inputs &#39;5&#39; and this is updated in the GUI so that it now reads, &#39;On Tile Enter: Give player 5 points&#39;.

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/ruleEditor.png)

#### User Story 7.2: Marius, the game developer, adds a win condition

Marius chooses &quot;Win Condition&quot; and is able to input the number of points needed to win the game. He enters &#39;15&#39; so that 15 points are needed to win the game.

#### User Story 7.3: Marius, the game developer, adds a turn rule

Marius chooses &quot;Turn Rule&quot; and sees an empty list for actions a player takes during their turn. Next to it is a box where he can drag actions onto the list. He drags &#39;Roll Dice&#39; onto the top of the list. Below it, he drags &#39;Move&#39;. The player&#39;s turn now consists of rolling the dice and then moving.

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/turnRule.png)

#### User Story 7.4: Movement Rule

Marius, the game developer, selects &quot;Movement Rule&quot; and the screen transitions to the &quot;Movement Rule Editor&quot; GUI. He sees a panel that covers 1/5th of the screen from the left side consisting of a checkbox titled &quot;Allow multiple players on the same tile&quot; and a button labeled &quot;Save&quot; below it. The right side has the board designed previously which now has directed edges pointing to and from each tile indicating the tiles that can be moved to from any tile on the board and a button below the board labelled &quot;Add transition&quot;. Marius clicks on a double directed edge at the center of the board and sees 2 floating buttons in the bottom-center of the screen labelled &quot;Change Transition&quot; and &quot;Delete Transition&quot;. He clicks on the &quot;Switch Directions&quot; button and the edge now points in just 1 direction. He clicks the &quot;Change Transition&quot; button again to see that the edge now points in the opposite direction. He clicks the &quot;Change Transition&quot; button one last time to see that the edge becomes double directed again (the beginning state of the edge). He then clicks the &quot;Delete Transition&quot; button and the chosen edge vanishes. Then he clicks the &#39;Save&#39; button and is brought back to the &quot;Edit Game Rules&quot; interface.

#### Example of Editor UI with Rule Editor Selected (UIs Below Will be Displayed in the Center Panel&#39;)

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/ruleEditorMenu.png)

The Edge Transitions Between Two Tiles When &quot;Change Transition&quot; is Selected After Selecting an Edge

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/movementRule1.png)

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/movementRule2.png)

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/movementRule3.png)

### User Story 8: Marius, the game developer, saves his game and exits the editor GUI

Marius is currently looking at the board editor, and has just decided that he is ready to stop working on his game for now. He now wants to save the work that he did. Marius selects the &#39;Game Options&#39; button from the top tab panel. This opens a new UI display that shows a list of options and settings in the center panel display. Marius clicks on the button in the center panel display labeled &#39;Save Game&#39;. The system saves the entirety of the game into persistence storage. Marius now decides that he wants to leave the editor, so he clicks the button labeled &#39;Quit&#39;. The editor GUI closes and Marius now sees the main menu GUI displayed with the options &#39;Play&#39; and &#39;Edit&#39;.

## Board Game Editor Acceptance Tests

### Acceptance Test 1: Professor Fisher launches the application

Professor Fisher opens the application by selecting to run it in the JVM on his local machine. Upon selecting to run the application, it loads and Professor Fisher is taken directly to a menu. This does not require him to login, or to be connected to the internet. In the menu, he is shown two options: &#39;Play&#39;, and &#39;Edit&#39;.

### Acceptance Test 2: Professor Fisher selects what to open in the Game Editor

Professor Fisher selects &#39;Edit&#39;. The application now displays three selectable buttons labeled &#39;From Scratch&#39;, From &#39;From Template&#39;, and &#39;From Existing&#39;. Professor Fisher has the option to start designing the game board from a blank board, use an existing template, or edit a previously saved game by selecting the associated button.

#### Acceptance Test 2.1: Professor Fisher chooses to create a new board game from a blank board

Professor Fisher selects the &quot;From Scratch&quot; button and is brought to the GUI editor with an empty board canvas.

#### Acceptance Test 2.2: Professor Fisher chooses to create a new board game using a template

Professor Fisher selects the &quot;From Template&quot; button, and is brought to a page where he can scroll through all of the existing template options that he can pick from. He picks a template name &#39;Checkers&#39; and is brought to the GUI editor with the template board for the game &#39;Checkers&#39; on the board canvas.

#### Acceptance Test 2.3: Professor Fisher chooses to edit a previously created/saved game

Professor Fisher chooses to open an existing game in the editor by clicking the &#39;From Existing&#39; option, and is brought to a page where he scrolls through all of the previously saved games on the system. He clicks on a saved game called &#39;Candy Earth&#39; that he wants to open in the editor and the interface changes to the editor GUI where the &#39;Candy Earth&#39; game is loaded and visible.

### Acceptance Test 3: Professor Fisher explores the game editor

Professor Fisher is now in the game creation interface after choosing to start from scratch, a template, or an existing game. Professor Fisher is able to see the different panels in this panel based graphical board game editor. He can see a panel to the left with a variety of shapes that he is able to drag and drop onto the board to create what he wants. He drags a square onto the center of the board to test its functionality. Most of the center of his screen is occupied by the game board itself. At the top of the interface is another panel with some other options that open different menus over top of the center display that displays the game board by default. The options function like &#39;tabs&#39; and include a button to switch to the rule editor, the board editor, and a button to switch to the save game menu. Professor Fisher is able to open and close these other menus by selecting the corresponding buttons.

### Acceptance Test 4: Professor Fisher modifies the board game design

#### Acceptance Test 4.1: Professor Fisher adds a shape to the board canvas

Professor Fisher selects a square from the general shape library to add to the board canvas. He drags the square from the library to the center of the board canvas and releases his mouse button. The shape is now a tile on his game board located in the position it was in when he released his mouse button.

#### Acceptance Test 4.2: Professor Fisher moves a shape on the board canvas

Professor Fisher selects the square he previously placed and drags it to the center of the board canvas. He releases the square and it remains in the new position in the center of the board canvas.

#### Acceptance Test 4.3: Professor Fisher resizes a shape on the board canvas

Professor Fisher selects the same square yet again and drags the square&#39;s &quot;grab&quot; handle located in the upper-right corner of the tile selection outline further to the upper-right to make the shape slightly larger, and then, before releasing, drags it the opposite direction, towards the lower-left, to make the shape 0.75x the size it originally was. He releases the &#39;grab handle&#39; and the shape remains at this new size.

#### Acceptance Test 4.4: Professor Fisher rotates a shape on the board canvas

Professor Fisher selects the square that he previously placed on the board again and drags the rotation &#39;grab&#39; handle clockwise to rotate the shape. He rotates it approximately 200 degrees and then releases the &#39;grab&#39; handle. The square remains in this rotated orientation on his board.

#### Acceptance Test 4.5: Professor Fisher deletes a shape on the board canvas

Professor Fisher selects the same square that he previously placed on the board and deletes it by pressing the Backspace or Delete key.

### Acceptance Test 5: Professor Fisher defines each shape in the board game design

Each shape in the board game is designed with either a background color or an image and some text.

#### Acceptance Test 5.1: Professor Fisher changes a shape&#39;s color

Professor Fisher selects a tile that is already on the board and then clicks the small color wheel displayed next to it. This opens a color picker. Professor Fisher drags the color picker pin around the color picker before finally releasing his mouse button while the picker is over the color #0000ff. The square remains this color after the color picker closes when Professor Fisher clicks on the board in an empty space.

#### Acceptance Test 5.2: Professor Fisher changes a shape&#39;s background image

Professor Fisher selects a square tile that is already placed on the currently open board. Professor Fisher then selects the &quot;Add Background Image&quot; button and selects a file containing an image of a tree to include in the game. The tile now displays the specified image of a tree.

#### Acceptance Test 5.3: Professor Fisher adds text to a shape

Professor Fisher double clicks a square tile that is already on the currently open board. He then selects the text box inside the square tile and types the word &quot;Jail&quot;. He presses enter and the text field closes. The square tile now displays the text &quot;Jail&quot;.

### Acceptance Test 6: Professor Fisher changes the RNG mechanics

Professor Fisher now wishes to change the mechanics of his game&#39;s random number generator (RNG) system. He selects the tab in the upper editor menu labeled &#39;RNG&#39;. This opens the RNG menu over the &#39;center&#39; and &#39;left panel&#39; portions of the UI. This UI has three options. The top one is a blank field. Professor Fisher clicks this field and a drop down appears with the choices spinner and dice in it. Profesor Fisher selects &#39;dice&#39; and looks to the next option. The next option is an integer input field labeled quantity. Professor Fisher enters &#39;2&#39; for the quantity. He now has two dice as his RNG. Finally, he looks at the last option which is a pair of signed integer input fields labeled range. Professor Fisher inputs &#39;1&#39; into the first field and &#39;6&#39; into the second field. He has now created a random number generator for his game that rolls two dice with sides 1 through 6 on each.

### Acceptance Test 7: Professor Fisher adds game rules

Professor Fisher is in the Game Editor GUI. He then presses a button that says &quot;Edit Game Rules,&quot; which opens the rule-editing interface. In the interface, Professor Fisher, the game developer, presses the &quot;Add Rule&quot; button which opens a menu with an array of options.

#### Acceptance Test 7.1: Professor Fisher adds a tile rule

Professor Fisher chooses &quot;Tile Rule&quot; and is prompted to select a tile to add a rule to. He selects Tile 5 and is shown empty boxes that correspond to game events; next to them is a side box containing nodes representing game actions. These actions can be dragged to the event boxes to link them to an event. The events are: &#39;On Tile Enter&#39; and &#39;On Tile Exit&#39;. The actions are: &#39;Move player to…&#39;, &#39;Give player&#39;..., and &#39;Take from player…&#39;. The side box also holds game objects such as &#39;points&#39;, &#39;cards&#39;, and &#39;tiles&#39;, as well as the logical node &#39;and&#39;. Professor Fisher drags &#39;Give player...&#39; to the event &#39;On Tile Enter&#39;. The GUI now displays this action node in the event&#39;s box. He then drags the &#39;points&#39; game action next to it. This displays an empty field in which the user can submit the value of points to be given. Professor Fisher inputs &#39;5&#39; and this is updated in the GUI so that it now reads, &#39;On Tile Enter: Give player 5 points&#39;.

#### Acceptance Test 7.2: Professor Fisher, the game developer, adds a win condition

Professor Fisher chooses &quot;Win Condition&quot; and sees a value input. He inputs &#39;15&#39; so that players need 15 points to win.

#### Acceptance Test 7.3: Professor Fisheradds a turn rule

Professor Fisher chooses &quot;Turn Rule&quot; and sees an empty list for actions a player takes during their turn. Next to it is a box where he can drag actions onto the list. He drags &#39;Roll Dice&#39; onto the top of the list. Below it, he drags &#39;Move&#39;. The player&#39;s turn now consists of rolling the dice and then moving.

#### Acceptance Test 7.4: Movement Rule

Professor Fisher selects &quot;Movement Rule&quot; and the screen transitions to the &quot;Movement Rule Editor&quot; GUI. He sees a panel that covers 1/5th of the screen from the left side consisting of a checkbox titled &quot;Allow multiple players on the same tile&quot; and a button labeled &quot;Save&quot; below it. The right side has the board designed previously which now has directed edges pointing to and from each tile indicating the tiles that can be moved to from any tile on the board and a button below the board labelled &quot;Add transition&quot;. Professor Fisher clicks on a double directed edge at the center of the board and sees 2 floating buttons in the bottom-center of the screen labelled &quot;Change Transition&quot; and &quot;Delete Transition&quot;. He clicks on the &quot;Switch Directions&quot; button and the edge now points in just 1 direction. He clicks the &quot;Change Transition&quot; button again to see that the edge now points in the opposite direction. He clicks the &quot;Change Transition&quot; button one last time to see that the edge becomes double directed again (the beginning state of the edge). He then clicks the &quot;Delete Transition&quot; button and the chosen edge vanishes. Then he clicks the &#39;Save&#39; button and is brought back to the &quot;Edit Game Rules&quot; interface.

### Acceptance Test 8: Professor Fisher saves his game and exits the editor GUI

Professor Fisher is currently looking at the board editor, and has just decided that he is ready to stop working on his game for now. He now wants to save the work that he did. Professor Fisher selects the &#39;Game Options&#39; button from the top tab panel. This opens a new UI display that shows a list of options and settings in the center panel display. Professor Fisher clicks on the button in the center panel display labeled &#39;Save Game&#39;. The system saves the entirety of the game into persistence storage. Professor Fisher now decides that he wants to leave the editor, so he clicks the button labeled &#39;Quit&#39;. The editor GUI closes and Professor Fisher now sees the main menu GUI displayed with the options &#39;Play&#39; and &#39;Edit&#39;.

## Board Game Player User Stories

User: Game Player (Simon, and his friend Garfunkel)

### User Story 9: Playing a game versus AI

Simon wants to play a board game made by Marius. He opens the application, and is taken to a main menu. In the menu he selects the option to play a new game. He is prompted with a list of the games he can play. Simon chooses the saved game created by Marius. He then selects that board game. A menu appears with two options: play against the computer, or play against another player. Additionally, there is a toggleable option to play with tutorial mode. Simon chooses to play against the computer, and forgoes tutorial mode. Simon moves first, and is allowed to roll the dice and draw a card. He moves his piece based on the number on the dice. At the end of the turn, the UI displays a message letting Simon know it is the AI&#39;s turn. The AI moves and at the end of the AI&#39;s move the UI displays a message alerting Simon that it is his turn again. Simon plays to the best of his ability but unfortunately loses to the AI. He quits the game.

#### Example of the Main Play Menu GUI

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/startGame.png)

#### Example of the List of Possible Board Games

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/playSavedGame.png)

#### Example of the Mode Selection Menu

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/gameSelection.png)

### User Story 10: Playing a game versus another player

Simon and Garfunkel want to play a 1v1 board game. Simon opens the application and chooses to play an existing game from the main menu. He then chooses the game board he wants to play. Then, he chooses to play against another player with tutorial mode off. Simon goes first. Simon draws a card and rolls the dice, then selects his piece and moves it an amount of squares based on the number he rolled. At the end of his turn the players are notified that it is player 2&#39;s turn. Garfunkel makes his moves, and then it is player 1&#39;s turn again. They alternate until Garfunkel wins.

### User Story 11: Playing a saved game from saved games menu

Simon has to go to the career fair, while he is playing this board game. So, he saves the game by selecting the Saved Games menu and save button, and then he drives his car to the career fair. After he goes back home, he wants to continue to play the board game. He opens the application and selects the Saved Games button from the menu. In Saved Games menu, there will be a list of games being saved. Simon can select the games he saved before to continue last round. After selecting his game, there are two options: Playing a game versus AI and Playing a game versus another player. Because only Simon is at home, he chooses the Playing a game versus AI option and continues the last round.

#### Example of the Saved Games Menu

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/savedGameSelection.png)

### User Story 12: Playing with tutorial mode

Simon decides he needs help in order to win more games. He starts a new game against the computer, but this time he enables tutorial mode by toggling the radio button next to &quot;tutorial mode&quot;. On the screen, whenever it is his turn he can see all the possible moves he can make, as well as their point value. Simon tries his best to make the optimal moves, but still loses to the computer.

#### Example of the Appearance of Tutorial Mode

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/tutorialMode.png)

### User Story 13: Interacting with in game menu

While playing Marius&#39;s game, Simon is allowed to roll a dice and draw a card. In the in-game menu for Marius&#39;s game, Simon selects the &quot;Roll Dice&quot; button, and a dice is automatically rolled for Simon, generating a random number. In the same menu, Simon selects the &quot;Draw Card&quot; button, and a random card is chosen from the deck and given to Simon.

#### Example of an In-Game Menu

![](https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/inGameMenu.png)

## Board Game Player Acceptance Tests

### Acceptance Test 9: Playing versus a computer

Professor Fisher selects to play a new game and then selects the game board he wants to play on. A menu is shown where Professor Fisher can choose to play against another player or a computer. Additionally he can toggle tutorial mode.

### Acceptance Test 10: Saving the game

Professor Fisher is in the middle of playing a game, but needs to close the application. In the game menu, he chooses to save the game. The game is saved in the current state and can be reopened at that state any time later.

### Acceptance Test 11: Playing from a saved point

In the main menu, Professor Fisher chooses to continue the saved game he had previously saved which is labeled &quot;Fisher&#39;s Fishing Simulator 10:31 AM&quot;. The game starts with all the same settings as last time and from the same board state at which Professor Fisher saved.

### Acceptance Test 12: Playing with tutorial mode

When Professor Fisher plays a new game, he selects to turn on tutorial mode. During the game, reachable squares are indicated with their point value.

### Acceptance Test 13: Interacting with game

Professor Fisher has designed a game which requires him to draw a card and roll a dice. In the game&#39;s menu, he sees two options, one for rolling the dice and one for drawing from the deck. When he selects the roll dice button, a dice is rolled and a random number is returned. When he selects the draw card button, a card is drawn from the deck and given to him.
