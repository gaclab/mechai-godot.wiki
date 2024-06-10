# 1. About
Target players: 13+; We choose this age because the players at least need logical mindset.\
Genre: Turn-based Tactic (TBT), Strategy. \
Platform: Desktop, Web. \
Current members: Hery, Nafa, Fajar, Iqbal, Marcel, Bagus. \
Engine: Godot.  

# 2. Game Overview 
TBD

# 3. Core Game Design 
## a. Environment
The battle arena is made in a scene. The game space is a map with `n x n` sized grid. The grid is arranged rectangle pattern which contains cells. As a default, the map is `10 x 10` grid, means 10 cells horizontally (column) times 10 cells vertically (rows). The starting cell (0,0) is on the top left. An implementation of a cell in the actual scene is called a tile. 

![image](https://github.com/gaclab/mechai-godot/assets/7081534/bff6fd82-37a5-4d59-af2b-21c5b892a4dc)

## b. Tiles
Tile is the smallest unit of the game space that may has an object. It is identified by (x,y) coordinate and a type. 
There are two types of tile/ cell: 
1. Arena (onsite): is a type of tile which contained in the main arena (gameplay). Player can do action from or onto. A tile might have an object on it. 
2. Offsite: is a type of tile in which arranged outside of arena for aesthetic environment. 

There are two types of object in a tile: 
1. Obstacle: a type of object which blocks the movement of the robots. Obstacle has 2 break points, meaning the player can destroy it in 2x attacks. Once the obstacle is destroyed, the tile automatically becomes passable. 
2. Robot: the main unit controlled by player to do some actions. 

## c. Robot
A robot or mecha robot is the main unit controlled by players. Robot has a set of stats and list of actions. 

### Team or Party
There are two team of robot in a match. As for now we call it Blue Team and Red Team. Which each contains 3 robots.

### Stats or Status 
The status in a robot including: 
1. Basic Damage: the value of damage produced when basic attacking an enemy. 
2. Skill Damage: the value of damage produced when skill attacking an enemy. 
3. Energy: the amount to spend to do action. 
4. Health: the amount to indicate robot's health.  

### Actions
Each robot has two actions for now, and each needs energy to perform. Generally, each action can only be performed once in a robot's turn of play and it will get reset on the next round. 
1. Move: the action is used to change the robot position from one tile to another. When the player want to move, blue highlights appear to the surrounding possible tiles to be moved onto. When the robot's move animation is played, blue line also appear to indicate the pathfinding. Robot need TBD energy to move. Diagonal movement is allowed. 
2. Attack: the action is used to damage the enemy's robots, decreasing their robots' health. When the player want to attack, red highlights appear to the surrounding possible tiles where there are robots. When the attack action is performed, the attacking robot shows quick little explosion, and the targeted robot shows bigger explosion and health bar. Robots may also target the obstacle in an attempt to destroy the obstacle. 
3. Skill: the action used to produce significant amount of damage with high cost of energy, compared to basic attack.

### Energy Usage 
The default initial energy on a robot is 10 Energy Point (EP). 

| Action | Energy Cost |
| --- | --- |
| Move | 1 |
| Attack | 3 |
| Skill | 5 |

### Equipment
TBD

## d. Highlight
Highlight is a sub-module of our UI to indicate the possible tiles for doing some actions. A highlight has a specific range, and colours (white for movement, red for attack, purple for skill). There are two type of highlight: 
1. Movement Highlight: blue-coloured highlight to indicate all possible passable tiles. 
2. Attack & Skill Highlight: red-coloured highlight to indicate all possible target around.  

| Action | Range |
| --- | --- |
| Move | 5 |
| Attack | 3 |
| Skill | 1 |

# 4. Gameplay 
There is one game mode as for now, player vs player (PVP). The flow summary of game core loop is as follow: map selection, robot deployment, battle, match end. The objective of the game is to destroy all robots of opponent, and the whoever gets more remaining health point of the robots wins the battle. 

1. Select Map: As for now, we only have two maps as default, one is map with all passable tiles, and the second is hand-tailored map with some obstacles on it. 
2. Robot Deployment: The match is prepared with deploying each robot sequentially to the tiles for a team, and followed by another. The robots' placement may affect players' strategies. Basically, there are two main regions of team deployment area. see figure below as illustration. 

![image](https://github.com/gaclab/mechai-godot/assets/7081534/2066199a-710b-4131-b6c6-afa4b80321d3)

3. Battle: This is the main loop of the gameplay, where two teams are given a turn to play all of their robots as long as they have energies and play time. So, each player turn a player can play move and attack action for each robot, or just idle to regain energy. Player can choose robot and robots' action non-sequential order, as long as the 30s timer is not done. Exception: in round 1, players cannot attack. 

4. End of Match: in the end of the match, the winner is announced and the robots' stats are shown to inform player of game play data. 

# 5. Game States 
There are three level of states in MECH.AI: 
1. Game States: states to handle game scenes flow. 
2. Battle States: states to handle a battle flow. 
3. Robot States: states in a robot for core battle flow. 

Examples of robot states: 

```GDScript
State {
    deploy, turn, 
    waitturn, endturn, 
    attack, skill, 
    move, idle 
}
```