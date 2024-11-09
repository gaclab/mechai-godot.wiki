# Project Setup
To start contributing on the MECH.AI development, please follow the following instructions. 

## Prerequisite
1. Install the latest Godot engine. We recommend you to use the latest stable version of [Godot](https://godotengine.org/). In this project, we use `GDScript` as the programming language.
2. Clone this repo. We recommend you clone by ssh. Open your terminal or command prompt app, and paste `git@github.com:gaclab/mechai-godot.git`. You will have local version of the project. 
3. Read and learn the [GitHub basic](https://docs.github.com/en/get-started/start-your-journey/hello-world) like how to do commit, fetch, push, pull, checking status, and so on.
4. Learn the basic of [Godot](https://docs.godotengine.org/en/stable/getting_started/step_by_step/index.html). 
5. You may need to read the Game Design document first on the wiki's home. 

----

## Start Contributing 
1. If you are new to Godot, after Godot installation, open the Godot engine. Press on the `Import` button and direct to your local, cloned repository. Then, press `Select this folder`.

<img width="748" alt="image" src="https://github.com/gaclab/mechai-godot/assets/7081534/7f7bed3c-7326-4b77-8f5b-0103d9bea102">

2. To run the project, just click on the `Run` button on the top-right as indicated by `4-labeled` rect. Generally, `1. Scene` shows the game object hierarchy, `2. FileSystem` shows all of the project resources, `3. Script and Scene` shows the opened scenes and scripts, `4. Run` to run the program, and `5. Inspector` to show the properties of the selected object.   

<img width="1266" alt="Start Contributing" src="https://github.com/gaclab/mechai-godot/assets/7081534/cbd95c98-b0e6-481b-ba88-691173357604">

3. Happy coding. :watermelon: 

----


# Scene Flow

![image](https://github.com/gaclab/mechai-godot/assets/7081534/3c528d70-5027-42d8-99f7-bfea126921c6)
Figure 3. The flow summary of MECH.AI. 

**Please note that we use:**
1. 1600x900 as default resolution.
2. 800x480 as default pop up window size. Alternatively, we can use 640x480 or 854x480, and 400x300 as the minimum size of the pop up window.
Ref: https://jvm-gaming.org/t/favorite-window-size/40753/11 

## 1. Splash Scene
Show a logo of GACLab with a simple fade-in and fade-out animation. Showing the audiences the capabilities of our team members in GACLab. 

## 2. Main Menu Scene 
This is the central hub of all scenes. Players can choose various game modes and configure setups. 

As for now, there is only 3 buttons:
1. Tutorial 
2. Multiplayer
3. Exit

## 3. Tutorial Scene 
This is a tutorial scene where player learn how to play the game. In the beginning of each section, players will be served a pop up dialogue that show an action and how it can be done and controlled. 
- How to click a robot. 
- How to deploy a robot to a tile. 
- How to move a robot. 
- How to do attack. 
- Ending the turn. 
- Waiting the turn. 
- How to do skill attack. 
- What can be obtain from the battle overview. 
The tutorial requires preconfigured robots' stats. For examples, a robot with full energy to show action availability, a robot with a half HP to show that it can be damaged, and a robot with surrounding obstacle to show that obstacle can be destroyed. There is a back button to go back to main menu scene. 

## 4. Multiplayer Scene 
In this scene, there is only a `PvP (3x3)` button. It means, there is only player vs player mode as for now, and each player will be given a team of 3 mecha robots each. The default flow of the gameplay is shown in Figure 3. There is a back button to go back to main menu scene. 


## 5. Battle Scene
This is the most important scene in the game. As shown by FIgure 4, the main flow of battle is consisted of: deployment, loop of battle turns (turn cycle), and a battle end. 

### Deploy
- Player 1 will deploy the robots in team 1 until all is done sequentially. Player choose a robot and where it will be placed.   
- Then, Player 2 will have the turn to deploy the robot similarly to player 1. 
- Once all robots from both teams are deployed, the battle's `deploy state` becomes `battle state`. 

### Battle 
- Round 1 start when the battle entered the `battle state`. In the first round, both player will not be able to do any attacking skill. 
- The default maximum round on a battle is 30 rounds. 
- In each round, the first team of first player will have the turn to play all three robots un-orderly, and the 30 seconds timer started. 
- For each robot, `10 Energy Point` and `3 Action Points` are given as initial resources. As long as it has sufficient amount of energy, it can do any action once. Each action will consume `1 Action Point`, and player will automatically end a robot's turn if a robot's `Action Point` is 0 (robot is disabled and deem-highlighted). 
- If both teams (both players) already finish their turn, the round is ended and start the new round. 
- If the game reach 30 rounds or 3 robots from any players are destroyed, the battle end immediately. The game state becomes `battleend`. 
- The possible states in battle `{ battle, team1turn, team2turn, endround, endbattle}`. 

### Battle End 
- The battle end is indicated by a state of battle `endbattle`. 
- The battle overview screen will popped-up to show the summary of battle, such as the damage produced and taken from a robot, the remaining HP and EP, the number of killing of each robot, and the `survived or destroyed`status of each robot. 
- There is an exit button to go back to main menu scene. 

![image](https://github.com/gaclab/mechai-godot/assets/7081534/970db945-870f-47b2-bb03-b250b0f60bed)
Figure 4. The detailed flow in Battle scene. 

----


# Live Commands Specification

Live command is a feature of UI in MECH.AI where player interact with the game using command instead of UI buttons. The ultimate purpose is to  spread the concept of programming and familiarised it to the young generations. Therefore, they will be familiar with the concept of writing a program. 

## Command Structure
In this current version of MECH.AI (stage 2 of development), we implement the commands with the third-person perspective, not the typical object-oriented programming perspective. The following is the example of a command structure: 

```GDSCript
command(i,x,y)
```
- The `command` is written in lowercase and always followed by `()`. 
- The example parameters: `i` is the index of or an object, it could be robot index or other objects; `x` and `y` are the target coordinate the object `i` will be taken an action into. 

### Validation
TBD

## Command Categories
There are categories of commands: 
1. Battle commands: commands related to actions and activities in a battle.  
2. Status commands: commands related to checking the status of the battle's environments. 
3. Terminal commands: commands related to generic terminal activities.  

Battle Commands: 
1. `move(i,x,y)`: Move robot `i` to the target tile `x,y`. 
2. `attack(i,x,y)`: Attack with robot `i` to the target tile `x,y`.
3. `skillattack(i,x,y)`: Special attack with robot `i` to the target tile `x,y`.
4. `endturn()`: End the turn of the team. 

Status Commands: 
1. `teamstatus(i)`: Check the status of a team `i`. 
2. `robotstatus(i) | robotstatus(x,y)`: Check the properties' status of a specific robot `i` or robot in `x,y`.
3. `robotactionstatus(i) | robotactionstatus(x,y)`: Check the actions' status of a specific robot `i` or robot in `x,y`. 
4. `tilestatus(x,y)`: Check the status of a tile `x,y`. 
5. `highlight(a,i) | highlight(a,x,y)`: Create a highlight of action `a` from the object `i`'s position or tile `x,y`.
6. `checkstatus(x,y)`: General function to check anything in tile `x,y`. 

Terminal Commands: 
1. `clear()`: Clear all previously rendered information in terminal and in scene. 
2. `~ button`: Open the command terminal.  
3. `esc button`: Close the command terminal. 