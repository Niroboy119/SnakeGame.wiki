# Snake Game

## Introduction

This is a very traditional snake game. One of the most famous games of all time, that is still going strong and is beloved by everyone. In this game there are several parts present that can interacted with
and controlled. The first part is the snake which is controlled by the player, the snake can move up, down, left or right. The other part of the game are the edibles, items which
the snake eats to grow. These edibles appear on random areas of the screen and sometimes their size varies depending on the score. The other part are the obstacles these are obstructions
that make it harder for the snake to navigate and get to the edibles. The last part of the game is the scoreboard, which shows the player how he/she is currently performing. The 
game can end in one of two ways, either the snake collides with itself or the snake hits an obstacle. This snake game is a legendary game, it is a very simple yet fun game to play for everyone.     

## Is the Program Complete? 

### 1. No Items to Eat, so the Snake Does Not Grow

In a traditional snake game, the snake starts off as a very small creature 
and on the screen, there are small edibles present on the screen, items which the snake eats to grow larger. These items appear randomly on the screen, anywhere and at anytime.
Within this code implementation, there is no code for making these items which means the snake cannot eat them, which consequently means the snake cannot grow. These items make up a huge part of the game, a lot of processes in the game rely on these objects. The snake's growth relies on these items and how the game end relies on these items because the snake cannot collide with itself if it does no grow. So the code has to involve the items and there should be a code which states what happens after the snake eats the items. 

### 2. The Score is Not Visible

On the screen, the score is not visible and so the score is not shown to the player. There is no way for the player to know how he/she is doing, there is no way for them to see their performance. In the traditional snake game when the snake eats an item
the score increases and it is displayed clearly. The whole point of the game is to see what your score will be and how may points you will accumulate. This part will take some coding to do and it will be linked with the previous part discussed above, so essentially for this part to be completed the previous part has to be completed first.

### 3. There are No Obstacles

Another thing that needs to be added to the game are the obstacles. As the snake
navigates through the screen, it will have to find items to eat so that it can grow
but there should be obstacles in between to make it harder on the player to accomplish these tasks (like in the traditional game).
So this part will need to be added carefully and diligently. These obstacles can appear randomly and they can appear in random positions.
They do not have to look the same either, one obstacle can be way bigger than the other or it can be way smaller than the other. When the snake will hit these objects the game will end.

## Functional Issues 

### 1. Snake movement restricted

The snake is not able to go anywhere on the screen. It should be able to traverse the entire area of the game screen. This is a major functionality issue as it restricts the snake’s movement within the game. For example, if the point object that the snake has to eat in order to grow is at the edge of the screen there is no way that the snake can get to it, therefore making the player unable to progress further in the game.

### 2. Snake movement speed is not constant

The snake’s movement speed is not consistent. At a point when the up or down arrow keys are pressed, the movement speed of the snake changes (it accelerates drastically). This should not happen as the movement of the snake is supposed to be uniform for all the arrow keys.

### 3. Color Inconsistency

The game doesn’t follow a set color palette. Random and unmatching are displayed each time an arrow key is pressed. This can greatly hinder player experience playing the game as sometimes the color might make them lose the point object or crash into an obstacle.