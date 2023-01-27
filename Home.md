# PR1 Assessment: Testing by Ethan Smith
## Crab Game
This is a game where you control the crab to eat the worms while avoiding the lobsters
## Main Features
* Player control over the crab
* Randomly spawning worms for the crab to eat
* Lobsters that will hurt the crab if they collide
* Increasing difficulty as the player gains more score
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
### Black Box Tests on Menu Choice
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Menu Choice | 1 | Add song called | Add song called | ok |
| Menu Choice | 2 | Remove song called | Remove song called | ok |
| Menu Choice | 3 | List songs called | List songs called | ok |
| Menu Choice | 4 | List top songs called | List top songs called | ok |
| Menu Choice | 5 | Exit program | Exit program | ok |
| Menu Choice | 0 | Error Message | Error Message | try again |
| Menu Choice | 6 | Error Message | Error Message | try again |
| Menu Choice | two | Error Message | Error Message | try again |
### Black Box Tests on Add Song
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Add Song | Song: "Holiday" Artist: "Green Day" Plays: "116219539" | Add song | Add song | ok |
### Black Box Tests on Remove Song
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Remove Song | Song: "Holiday" | Remove Song | Remove song | ok |
| Remove Song | Song: "Non-Existent Song" | Song not found | Song not found | return to main menu |
### Black Box Tests on Print Songs
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| List Songs | option: "3" | List All Songs | List All Songs | ok |
| List Top Songs | Minimum Plays: "0" | List 10 Songs | List 10 Songs | ok |
| List Top Songs | Minimum Plays: "100000000" | List 7 Songs | List 7 Songs | ok |
| List Top Songs | Minimum Plays: "1000000000" | List 3 Songs | List 3 Songs | ok |
## Evaluation
1. The Program could have database functionality added so songs are stored after the program is exited
2. The program could have more ways of searching for the song you want to remove, such as being able to input an artist and have their songs listed to choose from to remove, or by showing songs under a certain number of plays.
3. Similarly, the program could have more ways to specify which songs you want listed, not just songs over a certain number of plays.
4. The program could be able to pull data from the internet about the number of plays a song has, so it automatically fills in the number of plays and updates them over time.
5. The program could check for duplicate songs in case a song that is already entered is entered again, however it could also ask if the number of plays would like to be updated, if the number of plays is different.
