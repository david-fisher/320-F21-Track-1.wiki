# Team Fisher's Fish
## Team Members:
* **Project Manager**: Tara Yadav (Github: tarayadav)
* **Team Leader**: Nathaniel Grebelsky (Github: nategreb)
* **Secretaries**: Kelly Sun and Vinisha Dhuleshia (Github: ksun154, vinishadhuleshia)
* **Customer Liason**: Gabrielle Albrecht (Github: kimikohi)
* **Integration Liason**: Spencer Stevens (Github: Sad-0w)


***

## User Stories

**Token User Stories**


User Story: Choosing the cards
Mr. Smith also wants to include cards in his game, so he clicks on the “Cards” tab in the game editor. He can add a new deck of cards, and input how many cards will be in the deck, or create new cards one by one. He can determine the function for each card, and change its quantity, as well as rename the decks and cards.

User Story: Choosing Game Tokens
Mr. Smith wants his game to have some tokens, so he clicks on the “Tokens” tab. He can add preset tokens. 

User Story: Editing Existing Token
After designing his game, Mr. Smith decides he doesn’t like one of his movement pieces, so he wants to edit it. He navigates to the “Movement Pieces” tab and finds the piece that he wants to edit. He makes his changes and saves his changes.

User Story: Deleting a token
Mr. Smith decides he no longer wants one of the tokens he made. He navigates to the token tab and selects the token that he wants to delete and clicks the delete button. 

User Story: Creating New Custom Token
Mr. Smith wants to create his own customized tokens. He wants to be able to create a random one with a name, an image, a color, and a type of his choice. In addition, he wants to choose how many of them a player gets. 

User Story: Saving a token 
For any type of token that Mr.Smith creates, he wants to save the preset or custom token, and know he has saved it. 


***

User stories from Te4m

**User story 3: Marius, the game developer, explores the game editor**

After Marius, the game developer, has selected what he wanted to open in the editor, the application changes the display to that of the Game Editor GUI. This is a 'panel based' graphical board game editor. Marius can see a panel to the left with a variety of game board tile shapes. Most of the center of the screen is occupied by the game board itself. Marius can drag shapes from the left side panel onto the board to create the board he wants. At the top of the interface is another panel with some other options that open different menus over top of the center display that displays the game board by default. The options function like 'tabs' and include a button to switch to the rule editor, the board editor, the RNG menu and the save game menu.

Example of the Editor UI with Board Editor Selected
https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/boardEditor.png

**User Story 6: Marius, the game developer, changes the RNG mechanics**

Marius now wishes to change the mechanics of his game's random number generator (RNG) system. He selects the tab in the upper editor menu. This opens the RNG menu over the 'center' and 'left panel' portions of the UI. This UI has three options. The top one is a blank field. Marius clicks this field and a drop down appears with the choices spinner and dice in it. Marius selects dice and looks to the next option. The next option is an integer input field labeled quantity. Marius chooses 2 for the quantity. He now has two dice as his RNG. Finally, he looks at the last option which is a pair of signed integer input fields labeled range. Marius inputs 1 into the first field and 6 into the second field. He has now created a random number generator for his game that rolls two dice with sides 1 through 6 on each.

**User Story 7: Marius, the game developer adds game rules**


Marius, the game developer, is in the Game Editor GUI. He then presses a button that says "Edit Game Rules," which opens the rule-editing interface. In the interface, Marius presses the "Add Rule" button which opens a menu with an array of options.

**User Story 7.1: Marius, the game developer adds a tile rule**

Marius chooses "Tile Rule" and is prompted to select a tile to add a rule to. He selects Tile 5 and is shown empty boxes that correspond to game events; next to them is a side box containing nodes representing game actions. These actions can be dragged to the event boxes to link them to an event. The events are: On Tile Enter' and 'On Tile Exit'. The actions are: 'Move player to…', 'Give player..., and Take from player…'. The side box also holds game objects such as 'points', 'cards', and 'tiles', as well as the logical node 'and'. Marius drags 'Give player...' to the event 'On Tile Enter'. The GUI now displays this action node in the event's box. He then drags the 'points' game action next to it. This displays an empty field in which the user can submit the value of points to be given. Marius inputs '5' and this is updated in the GUI so that it now reads, 'On Tile Enter: Give player 5 points'

https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/ruleEditor.png

**User Story 7.2: Marius, the game developer, adds a win condition**

Marius chooses "Win Condition" and is able to input the number of points needed to win the game. He enters '15' so that 15 points are needed to win the game.

**User Story 7.3: Marius, the game developer, adds a turn rule**

Marius chooses "Turn Rule" and sees an empty list for actions a player takes during their turn. Next to it is a box where he can drag actions onto the list. He drags 'Roll Dice' onto the top of the list. Below it, he drags 'Move'. The player's turn now consists of rolling the dice and then moving.

https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/turnRule.png

**User Story 7.4: Movement Rule**

Marius, the game developer, selects "Movement Rule" and the screen transitions to the "Movement Rule Editor" GUI. He sees a panel that covers 1/5th of the screen from the left side consisting of a checkbox titled "Allow multiple players on the same tile" and a button labeled "Save" below it. The right side has the board designed previously which now has directed edges pointing to and from each tile indicating the tiles that can be moved to from any tile on the board and a button below the board labelled "Add transition". Marius clicks on a double directed edge at the center of the board and sees 2 floating buttons in the bottom-center of the screen labelled "Change Transition" and "Delete Transition". He clicks on the "Switch Directions" button and the edge now points in just 1 direction. He clicks the "Change Transition" button again to see that the edge now points in the opposite direction. He clicks the "Change Transition" button one last time to see that the edge becomes double directed again (the beginning state of the edge). He then clicks the "Delete Transition" button and the chosen edge vanishes. Then he clicks the 'Save' button and is brought back to the "Edit Game Rules" interface.

Example of Editor UI with Rule Editor Selected (UIs Below Will be Displayed in the Center Panel')

https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/ruleEditorMenu.png

The Edge Transitions Between Two Tiles When "Change Transition" is Selected After Selecting an Edge


https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/movementRule1.png

https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/movementRule2.png


https://github.com/david-fisher/320-F21-Track-1/raw/main/docs/img/movementRule3.png


**User Story 8: Marius, the game developer, saves his game and exits the editor GUI**

Marius is currently looking at the board editor, and has just decided that he is ready to stop working on his game for now. He now wants to save the work that he did. Marius selects the 'Game Options' button from the top tab panel. This opens a new UI display that shows a list of options and settings in the center panel display. Marius clicks on the button in the center panel display labeled 'Save Game'. The system saves the entirety of the game into persistence storage. Marius now decides that he wants to leave the editor, so he clicks the button labeled 'Quit'. The editor GUI closes and Marius now sees the main menu GUI displayed with the options 'Play' and 'Edit'.


MockUps and Acceptance Tests: https://docs.google.com/document/d/1ddH-umJuOChMWOEWQFiv3FO7ss_zn4W6oE6Sn09n6_0/edit?usp=sharing
