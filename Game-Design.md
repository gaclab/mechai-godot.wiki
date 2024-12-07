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
The battle arena is made in a scene. The game space is a map with `n x n` sized grid, defined as Battle Map. The grid is arranged rectangle pattern which contains cells, defined as Tile. As a default, the map is `10 x 10` grid, means 10 cells horizontally (column) times 10 cells vertically (rows). The starting cell (0,0) is on the top left. An implementation of a cell in the actual scene is called a tile. 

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
5. Move Range: the distance of possible movement (tiles with "+" pattern). 
6. Attack Range: the distance of possible attack (tiles with "+" pattern). 

* Each action has `Action point` associated to the action where 1 means the action is available and 0 means already performed. Performed action cannot be performed again in the same turn or round.  

### Actions
Each robot has two actions for now, and each needs energy to perform. Generally, each action can only be performed once in a robot's turn of play and it will get reset on the next round. 
1. Move: the action is used to change the robot position from one tile to another. When the player want to move, blue highlights appear to the surrounding possible tiles to be moved onto. When the robot's move animation is played, blue line also appear to indicate the pathfinding. Robot need TBD energy to move. Diagonal movement is not allowed. Each tile passed costs 1 energy point. 
2. Attack: the action is used to damage the enemy's robots, decreasing their robots' health. When the player want to attack, red highlights appear to the surrounding possible tiles where there are robots. When the attack action is performed, the attacking robot shows quick little explosion, and the targeted robot shows bigger explosion and health bar. Robots may also target the obstacle in an attempt to destroy the obstacle. There is no friendly attack. 
3. Skill: the action used to produce significant amount of damage with high cost of energy, compared to basic attack. 

* Robot may also do nothing (idle) to get more energy regeneration in the next round. 
* 

### Energy Usage 
The default initial energy on a robot is 10 Energy Point (EP). Please note that each tile passed by Move action costs 1 energy. 

| Action | Energy Cost |
| --- | --- |
| Move | 1 |
| Attack | 3 |
| Skill | 5 |

### Regeneration
The energy regeneration is performed in the beginning of each round. All robots get 2 energy points, and get 4 energy if the robot did not perform any action in the previous round. 

### Equipment
TBD

## d. Highlight
Highlight is a sub-module of our UI to indicate the possible tiles for doing some actions. A highlight has a specific range, and colours (white for movement, red for attack, purple for skill). The default shape of highlight is "+", meaning the range only covers for vertically and horizontally 1 distance, not diagonally. There are two type of highlight: 
1. Movement Highlight: blue-coloured highlight to indicate all possible passable tiles. 
2. Attack & Skill Highlight: red-coloured highlight to indicate all possible target around.  

| Action | Range |
| --- | --- |
| Move | 2 |
| Attack | 2 |
| Skill | 1 |

# 4. Gameplay 
There is one game mode as for now, player vs player (PVP). The flow summary of game core loop is as follow: map selection, robot deployment, battle, match end. The objective of the game is to destroy all robots of opponent, and the whoever gets more remaining health point of the robots wins the battle. 

1. Select Map: As for now, we only have two maps as default, one is map with all passable tiles, and the second is hand-tailored map with some obstacles on it. 
2. Robot Deployment: The match is prepared with deploying each robot sequentially to the tiles for a team, and followed by another. The robots' placement may affect players' strategies. Basically, there are two main regions of team deployment area. see figure below as illustration. 

![image](https://github.com/gaclab/mechai-godot/assets/7081534/2066199a-710b-4131-b6c6-afa4b80321d3)

3. Battle: This is the main loop of the gameplay, where two teams are given a turn to play all of their robots as long as they have energies and play time. So, each player turn a player can play move and attack action for each robot, or just idle to regain energy. Player can choose robot and robots' action non-sequential order, as long as the 30s timer is not done. Exception: in round 1, players cannot attack. 

4. End of Match: in the end of the match, the winner is announced and the robots' stats are shown to inform player of game play data. Winning conditions: 
- Team that destroys all opponent's robots. 
- Team with greater total Sum of HP when all 30 rounds are passed. 

# 5. Game States 
There are three level of states in MECH.AI: 
1. Game States: states to handle game scenes flow. 
2. Battle States: states to handle a battle flow. 
3. Robot States: states in a robot for core battle flow. (This can even be more separated as Robot state and Action state)

Examples of robot states: 

```GDScript
State {
    DEPLOY, TURN 
    WAITTURN, ENDTURN 
    ATTACK, SKILL 
    MOVE, IDLE 
}
```

# 6. Inventory System 
This subchapter discusses about the inventory system. 
1. Player has an inventory system that stores all equipments and consumables for all robots (on the pre-battle phases/ scene). Before the battle/ gameplay scene, player must decide which equipments need to used by robots. The equipments cannot be changed during the battle. 
2. Each robot has its own backpack (smaller inventory system) which the robot can carry consumables. Max items can be carried are 3 consumables. 

## 1. Equipments 
1. Helmet ()
2. Body Armour (Short(Block: 2), Launcher(1), Sniper(0)) 
3. Weapon (Short(Dmg: 3, Range: 2, Square, Stamina: 1), Launcher(2, 4, Diamond, 1), Sniper(1, 6, Cross, 1))

## 2. Consumables 
1. Repair (5 HP)
2. Damage Buff (1 Dmg x3 turns)
3. Defense Buff (1 Block x3 turns)
