Welcome to the 8x6 version of the famous Connect Four games wiki!

By Tuvshinsanaa Yalalt.

Basic Description.

My initial plan was to make a NxM version board but ended up doing it with fixed sizes due to running out of time. Will probably implement it during break. The game will be played on FPGA board and the pin assignments are specifically set up for Altera De2-115 board and will use a VGA to create a gird 
![](https://github.com/Sanaa35/ECE287_Connect_Four/blob/main/Screenshot_20231217_161637_Video%20Player.jpg)
![Screenshot_20231217_161637_Video Player](https://github.com/Sanaa35/ECE287_Connect_Four/assets/153986348/2c8597d4-6be3-439e-973c-176166c2df78)

The game engine is written in "game_logic.v" file and you can use SW[0] to SW[7] to pick which column to place your checker. Then if you're Player one you flip SW[12] and SW[11] if you're Player two. The switches are a bit buggy so you might have to flip it a few times. 
![Screenshot (177)](https://github.com/Sanaa35/ECE287_Connect_Four/assets/153986348/7323d600-a2d5-4666-a1c6-3cb8f860daba)

The game automatically checks for win conditions and once someone wins the screen will show the winners colour. Player 1 is pink while Player 2s is green(Because they're coll colours.) which also will be the checkers colour. To run the game simply download all the codes, put it in the same folder,  adjust the pins if you're using a different board, then run it.
![Screenshot (178)](https://github.com/Sanaa35/ECE287_Connect_Four/assets/153986348/d4bd4a17-6ab3-4299-a87b-f920547ce51b)

Problems and potential solutions:
The only real problem for the current game is that the SW's are buggy. This could be due to my debounce having inadequate time in which case testing different times could yield better results. 

I create my grid alongside the checkers or lack thereof, hence a coding problem that kept popping up was that when a switch is flipped that entire column was coloured. Meaning the game_logic didn't stop after placing one checker and inputted the next players move as the same as the first instantly. Initial solution was introducing a checker_placed variable that would either allow or disallow if placing a checker was allowed by checking if a different switch was flipped or not. Sadly this meant that the players couldn't place checkers in the same column one after another. So I changed it to so that this switch must be flipped for a checker to be placed which ofcourse meant we were back to square one with whenever one SW[7] to SW[0] was flipped the entire column was coloured. Then I found the current solution where each player would be assigned a switch that need to be slipped for their respective checker is placed.  

Unimplemented ideas and possible executions
