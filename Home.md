Welcome to the 8x6 version of the famous Connect Four games wiki!

By Tuvshinsanaa Yalalt.

# Basic Description.

My initial plan was to make a NxM version board but ended up doing it with fixed sizes due to running out of time. Will probably implement it during break. The game will be played on FPGA board and the pin assignments are specifically set up for Altera De2-115 board and will use a VGA to create a gird 
![](https://github.com/Sanaa35/ECE287_Connect_Four/blob/main/Screenshot_20231217_161637_Video%20Player.jpg)

The game engine is written in "game_logic.v" file and you can use SW[0] to SW[7] to pick which column to place your checker. Then if you're Player one you flip SW[12] and SW[11] if you're Player two. The switches are a bit buggy so you might have to flip it a few times. 
![](https://github.com/Sanaa35/ECE287_Connect_Four/blob/main/Screenshot%20(177).png)

The game automatically checks for win conditions and once someone wins the screen will show the winners colour. Player 1 is pink while Player 2s is green(Because they're coll colours.) which also will be the checkers colour. To run the game simply download all the codes, put it in the same folder,  adjust the pins if you're using a different board, then run it.
![](https://github.com/Sanaa35/ECE287_Connect_Four/blob/main/Screenshot%20(178).png)

# Code logic
The VGA operates by coloring pixels at specific x, y coordinates with a given color. To create the grid appearance on the screen, the code segments the screen into 'tiles'. This is achieved by coloring the grid lines blue whenever either the x or y mod (40) (equivalent to x % 40) is less than 4. This approach effectively creates blue grid lines every 40 pixels, both horizontally and vertically, forming the grid.

The game logic is centered around an array named game_board[7:0][5:0]. This array tracks the state of each tile, indicating whether it's empty or occupied by a checker from either player. The possible states are: 2'b00 for an empty tile, 2'b01 for a checker from player 1, and 2'b10 for a checker from player 2. These states are used for rendering the checkers on the screen and for determining the win condition in the game.

The win_flag variable plays a key role in the game's flow. Initially set to 0, win_flag changes to 1 when a Connect Four is detected. Once this happens, the game switches its display to show only the winning player's color, abandoning the grid and checker renderings. This change in display effectively highlights the victory moment in the game. The rest of the game logic, including checker placements and win condition checks, should be straightforward to follow from the code.

# Problems and potential solutions:
The only real problem for the current game is that the SW's are buggy. This could be due to my debounce having inadequate time in which case testing different times could yield better results. 

I create my grid alongside the checkers or lack thereof, hence a coding problem that kept popping up was that when a switch is flipped that entire column was coloured. Meaning the game_logic didn't stop after placing one checker and inputted the next players move as the same as the first instantly. Initial solution was introducing a checker_placed variable that would either allow or disallow if placing a checker was allowed by checking if a different switch was flipped or not. 

Sadly this meant that the players couldn't place checkers in the same column one after another. So I changed it to so that this switch must be flipped for a checker to be placed which ofcourse meant we were back to square one with whenever one SW[7] to SW[0] was flipped the entire column was coloured. Then I found the current solution where each player would be assigned a switch that need to be slipped for their respective checker is placed.  

# Unimplemented ideas and possible executions

Two main ideas was scrapped due to time mismanagement.
* First being the idea to show texts. For example "PLAYER 1 WINS!". Wasn't able to put much time into it but here is how I would of done it: Create a 8x8 or 12x12 square modules and use them to divide up the screen to 'tiles'(This is very similar to how I mad the grid in the actual finished game) then you'll have a screen[i][j] with each tile being 8x8 or 12x12 or any other nxn that's useful. Then simply divide each letter into these squares and colour the corresponding tiles.

* Second idea was to make the players choose the grid and how many checkers need to be connected to win. Using the first not implemented idea when the game resets we will show a screen with "COLUMN" "ROW" "WIN_CONDITION" on it. Each 3 having a number on top currently equal to 1. each number is connected to a button. Once that button is pressed the number goes up by 1 at a time, up to 12.Once the players are done they'll press the fourth(KEY[0]) and final button and if WIN_CONDITION is less than both ROW and COLUMN it will start the game.

using CELL_WIDTH = 360 / COLUMN, CELL_HEIGHT = 240 / ROW we get each cells sizes. And GRID_LINE_WIDTH = ((360 % COLUMN) > (240 % ROW)) ? (360 % COLUMN) : (240 % ROW), then it should work as intended. Of course a few things will have change with WIN_CONDITION.

# Youtube Video
https://www.youtube.com/watch?v=lVVKZBd7-AI

This shows me demoing it and showing 3 win conditions(upwards 4, horizontal 4, diagonal upwards 4) with each player winning at least once and resetting it twice.

# CITATIONS

I DID NOT BUILD THE VGA I BORROWED IT. 
Following is where I found the code: https://github.com/hmcdougall/missile-command
Here is where they found it: https://github.com/hmcdougall/missile-command/wiki/E:-Conclusion