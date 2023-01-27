# PR1 Assessment: Testing by Ethan Smith
## Crab Game
This is a game where you control the crab to eat the worms while avoiding the lobsters
## Main Features
* Player control over the crab
* Randomly spawning worms for the crab to eat
* Lobsters that will hurt the crab if they collide
* Increasing difficulty as the player gains more score
## Design
* I created 6 classes for this game: CrabWorld, Counter, Crab, Worm, HorizontalLobster, VerticalLobster.
* The player controls the crab, the worms are randomly spawned in the world to be eaten by the crab and the Counter displays the score.
* The two lobster classes are used in different orientations, as they are checking for different coordinate types (one is checking X coordinates, the other is checking Y coordinates) to make sure they keep wrapping around the world.
## Testing
### Beginning With 0 Score, 3 Lives and Explanation Text
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Score_%26_Text_Test_Before.png)
### After Eating a Worm and Gaining 100 Score
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Score_%26_Text_Test_After.png)
### Before Hitting a Lobster
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Lives_Test_Before.png)
### After Hitting a Lobster and Losing a life
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Lives_Test_After.png)
### After Losing All Lives and Losing the Game
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Lose_Screen.png)
### After Gaining 1000 Score and 2 Worms Spawn at a Time and a 2nd Lobster Spawns
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/2_Worms_%26_Lobsters.png)
### After Gaining 2000 Score and a 3rd Lobster Spawns
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/3_Lobsters.png)
### After Gaining 2500 Score and All Current Worms are Eaten so 3 Worms Spawn at a Time
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/3_Worms.png)
### After Gaining 3000 Score and a 4th Lobster Spawns
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/4_Lobsters.png)
### After Gaining 4000 Score and a 5th Lobster Spawns
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/5_Lobsters.png)
### After Gaining 5000 Score and the Player Winning the Game
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Win_Screen.png)
### Black Box Tests on Movement Keys
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Key Press | 'UP' | Moves crab in direction it's facing | Moves crab in direction it's facing | ok |
| Key Press | 'DOWN' | Moves crab backwards | Moves crab backwards | ok |
| Key Press | 'LEFT' | Rotates the crab left | Rotates the crab left | ok |
| Key Press | 'RIGHT' | Rotates the crab right | Rotates the crab right | ok |
| Key Press | 'R' | Nothing | Nothing | ok |
| Key Press | 'W' | Nothing | Nothing | ok |
| Key Press | 'J' | Nothing | Nothing | ok |
## Evaluation
* The main thing I learnt was the user of object-oriented programming, helping to break up code and make it easier to tell what does what
* There are still some improvements that I believe would make the game better:
1. The game could have sound effects for when the crab eats a worm or for when it collides with a lobster.
2. The counter for score could be fixed so that the score instantly goes to 5000 when the game ends so that on the final screen it displays 5000 rather than 4901. 
3. The lives display could be turned into a counter.
4. The game could have another type of worm that moves around and gives more points if eaten.
5. The game could have another type of enemy that follows that player, making it harder as they can't stop and wait for lobsters to move.
