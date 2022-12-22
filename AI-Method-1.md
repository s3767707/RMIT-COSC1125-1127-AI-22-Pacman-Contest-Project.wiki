# AI Method 1 - BFS and A* Search (Heuristic Search Algorithms)

In this section, we will explain the methodologies of our implementation of BFS as the blind search strategy and A* Heuristic search as the informed (heuristic) search strategy. Both search methods aim to find the optimal path from the current location to the goal states. Based on the Pacman Capture the Flag rules, we need different goal states depending on the current game state as it is a multiplayer game that requires both sides to score while restricting the opponent’s scoring at the same time. For example, our offensive goal will be enemy food when there is no ghost nearby while the goal can either be enemy capsules or our home boundary if there is a ghost nearby.  

Implementations: [myTeam.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/myTeam.py)

# Table of Contents
- [BFS and A* Agent Architecture](#bfs-and-a-agent-architecture)
- [Problems Implementation](#problems-implementation)
  * [Problem Formulation](#problem-formulation)
- [Heuristic Implementation](#heuristic-implementation)
  * [Avoid Enemy Ghost](#avoid-enemy-ghost)
  * [Avoid Enemy Pacman](#avoid-enemy-pacman)
  * [Avoid Getting "Stuck"](#avoid-getting-stuck)
- [Offensive Agent](#offensive-agent)
  * [Motivation](#motivation)
  * [Safe Food Definition](#safe-food-definition)
  * [Governing Strategy Tree](#governing-strategy-tree)
- [Defensive Agent](#defensive-agent)
  * [Motivation](#motivation-1)
  * [Other Food Definition](#other-food-definition)
  * [Taken Food Definition](#taken-food-definition)
  * [Governing Strategy Tree](#governing-strategy-tree-1)
- [Application](#application)
- [Trade-offs](#trade-offs)
  * [Advantages](#advantages)
  * [Disadvantages](#disadvantages)
- [Future improvements](#future-improvements)

# BFS and A* Agent Architecture
A* search makes use of a heuristic function that specifies domain-specific hints about the goals based on the current game state to find the optimal path. It is worth mentioning that all our agent’s decision is made using A* search while BFS is used to define specific goals that pose a great advantage under certain conditions.

![image](https://user-images.githubusercontent.com/50645262/195961402-2bf8a4ea-dcea-4c6c-83e9-39974db8f790.png)

To cover expected conditions during a game, a decision tree plan is necessary to decide what problem should be used to achieve the relevant goal state. The process of action calculations is:
1.	(Executed once) Both offensive and defensive agents register the initial state of the game and the starting position. There exists a special case that uses BFS to formulate the goal state. We use BFS to search for food on the map that has two ways home (will be discussed further later) and pass it as a goal state of a problem. Blind search is used here as we do not need to take into account other factors like the position of the enemy or game time.
2.	Both agents choose their problem using a decision tree plan based on the current game state. A problem contains methods that define the start state, check if the goal state is reached and generate successors of the expanded state. 
3.	Agents pass the respective problem to the A* star search algorithm to find the list of actions and we select the first action to be the next action for the agent. This action will lead to a new game state and we need to repeat the above-mentioned steps to find the next action in the new game state. [Back to top](#table-of-contents)

# Problems Implementation
Problem definition for our agents consists of the following main methods:

1. Initializing the problem
2. Setting initial state
3. Checking goal state
4. Generating the successors

[Back to top](#table-of-contents)

## Problem Formulation
| Problems | States| Initial state | Actions | Transition model | Goal states | Action cost |
|-----------------|:-------------|:-------------|:-------------|:-------------|:-------------|:-------------|
Search capsules problem| Grid position (x, y) | Agent current position | NORTH, EAST, WEST, SOUTH | New game state with new agent grid position | Enemy capsules | 1 |
Search safe food problem| Grid position (x, y) | Agent current position | NORTH, EAST, WEST, SOUTH | New game state with new agent grid position | Enemy safe food dots | 1 |
Search food problem| Grid position (x, y) | Agent current position | NORTH, EAST, WEST, SOUTH | New game state with new agent grid position | Enemy food dots | 1 |
Escape problem| Grid position (x, y) | Agent current position | NORTH, EAST, WEST, SOUTH | New game state with new agent grid position | Home boundary or enemy capsules | 1 |
Return problem| Grid position (x, y) | Agent current position | NORTH, EAST, WEST, SOUTH | New game state with new agent grid position | Home boundary| 1 |
Hunt pacman problem| Grid position (x, y) | Agent current position | NORTH, EAST, WEST, SOUTH | New game state with new agent grid position | Closest enemy pacman | 1 |
Hunt scared ghost problem| Grid position (x, y) | Agent current position | NORTH, EAST, WEST, SOUTH | New game state with new agent grid position | Closest enemy scared Ghost | 1 |
Search taken food problem| Grid position (x, y) | Agent current position | NORTH, EAST, WEST, SOUTH | New game state with new agent grid position | Food most recently taken by enemy | 1 | 
Search other food problem| Grid position (x, y) | Agent current position | NORTH, EAST, WEST, SOUTH | New game state with new agent grid position | Enemy food dots away from our offensive agent | 1 |

[Back to top](#table-of-contents)

# Heuristic Implementation
The heuristic function is called when using the A* search algorithm. Our heuristic function is pacman-specific and is general enough to fit into every problem in our implementation. In this project, all transition between states has a uniform cost of 1 and we can get the maze distance between the current position of Pacman and its food location with the provided function named **getMazeDistance** in captureAgents.py. It is unnecessary to implement a heuristic that estimates the nearest food location as the action cost is uniform which means we will get similar results even without a heuristic function. [Back to top](#table-of-contents)

## Avoid Enemy Ghost
One of our Pacman's top priorities is to avoid enemy ghosts as huge penalties are applied for being caught by a ghost where we need to return to our starting position as ghosts and lose all the food collected in the process. Therefore, we increase the heuristic exponentially when the distance between our pacman and the observed enemy ghost decreases. It ensures that our pacman will avoid the observed enemy ghost at all costs even if it means to choose a longer route. The formula used to calculate the heuristic value above is:
```python
if ghostDistance < 2:
    heuristic = pow((5 - ghostDistance), 5)
```
Notice that the heuristic value only applies when the ghost is within 2 Manhattan distance from our Pacman as we can still collect food that is close enough when a ghost is observed to ensure efficiency. If there are more than one ghost observed, we choose the ghost that is closer to our pacman. Go to line 174 to 205 in [myTeam.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/myTeam.py) to see the full implementation. [Back to top](#table-of-contents)

## Avoid Enemy Pacman
Our defensive agent tries to search for enemy food from our side of the map whenever it is feared. Sometimes, it bumps into the enemy Pacman in our territory and starts over again at its starting position which delays our strategy of encouraging the defensive agent to turn offensive. Therefore, we decided to implement an algorithm to allow our scared ghost to avoid Pacman and enter enemy territory successfully. The heuristic value is similar to the heuristic value to avoid Pacman. If there is more than one pacman observed, we chose the ghost that is closer to our pacman. Go to line 207 to 222 in [myTeam.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/myTeam.py) to see the full implementation. [Back to top](#table-of-contents)
```python
if pacmenDistance < 2:
    heuristic = pow((5 - ghostDistance), 5)
```
                 
## Avoid Getting "Stuck"
As we tested our agents with the baseline team, it seems that our agents will get stuck at some positions if the chasing enemy agent mimics our actions. To solve this problem, we created an algorithm that increases the heuristic value by the max heuristic value it can achieve based on the previous heuristic values if our Pacman has not visited more than 4 different states in 14 moves.
```python
# The heuristic below is to avoid pacmen to repeat the same move if it is stuck in a certain area
# check observation history to see if pacman has been repeating the same states for the last 14 moves
if len(self.observationHistory) > 14:
    previousObservations = self.observationHistory[-14:]
    uniquePreviousObservations = set()

        # store all observations in a set to get a list of unique position
        for obs in previousObservations:
            uniquePreviousObservations.add(obs.getAgentState(self.index).getPosition())

            # if pacman has not visited more than 4 states in 14 moves, we assume it is stuck.
            if len(uniquePreviousObservations) < 5:
                if state in uniquePreviousObservations:
                    # the heuristic is equals to the heuristic when the pacman and ghost is in the same state.
                    # This allows pacman to suicide to the ghost if necessary or choose another path
                    heuristic += pow(5, 5)
```
This allows our pacman to break free by choosing sub-optimal paths instead of choosing the optimal path to avoid ghosts or suicide to enemy ghosts if necessary (trapped in an alley in enemy territory which inhibits scoring). This feature is only applied whenever our agents are avoiding enemy ghosts as it is ideal for our ghosts to trap enemy pacman in our territory which inhibits the opponent's scoring. [Back to top](#table-of-contents)

# Offensive Agent

In this section, we are going to discuss design strategies and decisions for the implementation of the offensive agent and its problem definition.
[Back to top](#table-of-contents)

## Motivation
The objective of this agent is to collect as much food as possible without being eaten by the enemy and return to our area. When a Pacman returns to his side of the board, he "deposits" the food dots he is carrying, earning one point per food pellet delivered. Besides that, agents can only observe an opponent's configuration (position and direction) if they or their teammate is within 5 squares (Manhattan distance). Combining these two rules, we generated an idea where our Pacman avoids the enemy ghost when they come within observed range by retreating to our home border which enables them to deposit their collected food and prevent our Pacman from being eaten at the same time.

If Pacman eats a power capsule, agents on the opposing team become "scared" for the next 40 moves, or until they are eaten and respawn, whichever comes sooner. Specifically, if Pacman collides with a "scared" ghost, Pacman is unaffected and the ghost respawns at its starting position (no longer in the "scared" state). This rule is pretty favourable to the offensive agent as we can make use of it to escape a chasing enemy ghost. We also present a new idea that identifies 'safe' food on the map and searches for capsules whenever we are running out of safe food to increase the survival rate of our Pacman. We will discuss it further in the next section about this feature. [Back to top](#table-of-contents)

## Safe Food Definition
Our team scans the map using BFS to identify safe food and store them in a list before the game starts. Blind search is used as it is a plain search that does not require the calculation of the opponent's move. We assume that the food is safe if it has at least two directions back home. We determine the valid paths by choosing the next possible state of a food as the start state and use BFS to find the closest path back to the home border without revisiting the food position. It allows us to identify food that is located inside an alley with a dead end which our Pacman may get caught in (unable to escape) if we go to eat that food.

```python
def getNumOfValidDirectionBackHome(self, food):
        """
    We use BFS search to indicate whether all the legal neighbors of the food eventually lead the pacman back home.
    This method aims to identify food that are located in alleys that have dead end.
    """
        count = 0
        stateReached = []
        stateReached.append(food)

        # get all legal next state (last state is the state checked)
        legalNeighbors = Actions.getLegalNeighbors(food, self.walls)
        for legalNeighbor in legalNeighbors[:-1]:
            closed = copy.deepcopy(stateReached)
            if self.Search(legalNeighbor, closed, self.homeBoundaries):
                count += 1

        return count

def getSafeFood(self, food):
"""
Return a list of safe food
"""
    safeFood = []
    for f in food:
        count = self.getNumOfValidDirectionBackHome(f)
        if count > 1:
             safeFood.append(f)
    return safeFood

def registerInitialState(self, gameState):
    # We store them in a list when registering the initial state of an agent before the game starts
    self.safeFood = bfs.getSafeFood(self.getFood(gameState).asList())
```

### Food that is not 'Safe'  
The selected food dot in the left picture has two legal actions (EAST, WEST), however, it has only one direction home (EAST). The selected food dot in the right picture has two legal actions (NORTH, SOUTH), however, it has only one direction home (NORTH).  

![alt-text-1](https://user-images.githubusercontent.com/50645262/195961216-30a8934b-ac4b-42e1-97e7-f53c7f8a4bc2.png)
![alt-text-2](https://user-images.githubusercontent.com/50645262/195961198-c256c1cf-703a-4190-b66c-947e6fcf7ea7.png)


### Food that is 'Safe'
The selected food dot in the left picture has three legal actions (NORTH, WEST, SOUTH) and has two directions home (WEST, SOUTH). The selected food dot in the right picture has three legal actions (NORTH, WEST, SOUTH) and has three directions home (NORTH, WEST, SOUTH).  

![alt-text-1](https://user-images.githubusercontent.com/50645262/195960818-f2be5e6d-fcbe-435d-bd50-6311c52f20bd.png)
![alt-text-2](https://user-images.githubusercontent.com/50645262/195960832-0c0b9cb9-36be-4086-9d6e-b6b49e6bfc76.png)

To reduce computation workload, we do not run a BFS to identify the safe food for each new game state. Instead, we compare it with the opponent's current food dots and return the safe food that exists in the current opponent's food dots after every move in the agent's **chooseAction** function. [Back to top](#table-of-contents)
```python
def chooseAction(self, gameState):
    currSafeFood = [food for food in self.getFood(gameState).asList() if food in self.safeFood]
    self.safeFood = copy.deepcopy(currSafeFood)
```

## Governing Strategy Tree
The decision tree is hand-coded, we use if else to decide which "problem" is passed into A star algorithm. In brief:  
* use "search capsules problem" when there is no safe food, enemy ghosts position is known and enemy ghosts scared moves are almost up.
* use "search safe food problem" when there is safe food and agent is not carrying any food
* use "search food problem" when ghost position unknown and there is no safe food 
* use "escape problem" when a ghost is chasing after our agent
* use "return problem" when food left is less than 3 or game time is almost over

![image](https://user-images.githubusercontent.com/50645262/196984324-051a4bcd-45c7-4153-9ae1-f6203bbee4f9.png)

Our own interpretation of game factors that played the most important role in a game is the capsules. It can sometimes turn the tides of a game and enables pacman to eat freely which maximize scoring. Therefore, our pacman is coded in a way that searches for capsules first if there is no safe food on the map to increase its survivability and preserve its eating momentum. Next, avoiding enemy ghosts is our second priority as a huge penalty is applied whenever a pacman is eaten, and will lead us to great disadvantages. However, escaping back to home boundary does not always put our pacman out of the opponent's observation distance which causes both enemy ghosts and our pacman to mimic each other's action on the border. This is where the interesting part of our implementation comes in where agent uses A* search to search for safe food whenever it is not carrying any food (reaching the home boundary will deposit all the carrying food) while the heuristic function enables our agent to dodge enemy ghosts in the process. After our Pacman eats safe food, we can choose to escape or search for capsules without worrying about getting trapped as safe food has more than one escape route. Last but not least, our Pacman will return to the home boundary if there are two enemy food dots left or the time is almost up. If none of the above conditions matched the current game state, the default search food problem is chosen. [Back to top](#table-of-contents)

# Defensive Agent

In this section, we are going to discuss design strategies and decisions for the implementation of the defensive agent and its problem definition.
[Back to top](#table-of-contents)

## Motivation
The objective of this agent is to protect the food in our territory by chasing away the enemy Pacman or eating them. One rule is that our ghost can eat the enemy Pacman unless it is scared due to the enemy Pacman eating our capsule. If we are unable to hunt the enemy Pacman (because we are scared) then we need to do something else instead of wandering around. So we created a strategy where our defensive agent becomes offensive and hunt for food while it is scared to maximize scoring, however, while hunting for food the defensive agent will prioritize eating a scared ghost over food, to allow for the offensive agent to eat food without any threats. [Back to top](#table-of-contents)

## Other Food Definition
Since our defensive agent is implemented with offensive features, we need to make sure both our agents search efficiently (minimize overlapping in searching food routes). As there is a lot of food at the start of the game, the defensive agent aims to collect food that is very far away from the offensive agent. As the food left decreases, the defensive agent starts to collect food that is closer to the offensive agent. [Back to top](#table-of-contents)

This list of Other foods is defined by using the **getMazeDistance** function, as shown in this code snippet:
```python
        if len(getFood) > 20:
            getotherfood = [food for food in getFood if
                            self.getMazeDistance(getSelf.getPosition(), food) <= 3 or self.getMazeDistance(
                                getTeam.getPosition(), food) > 20]
        elif len(getFood) > 10:
            getotherfood = [food for food in getFood if
                            self.getMazeDistance(getSelf.getPosition(), food) <= 3 or self.getMazeDistance(
                                getTeam.getPosition(), food) > 10]
        elif len(getFood) > 5:
            getotherfood = [food for food in getFood if
                            self.getMazeDistance(getSelf.getPosition(), food) <= 3 or self.getMazeDistance(
                                getTeam.getPosition(), food) > 5]
        else:
            getotherfood = getFood
```

## Taken Food Definition
Since the defensive agent is going to spend a lot of time on the enemy side we need a way to find where the attackers are on our side. To do this we keep track of all the locations of our food, then if an enemy Pacman takes our food we will update the taken food to that coordinate and move towards it.

We define the most recent taken food with the following method:
```python
def getMinFoodTakenDistance(self, gameState):
        '''
    returns nearest recently taken food position
    '''
        preState = self.getPreviousObservation()
        preFood = self.getFoodYouAreDefending(preState)
        crntFood = self.getFoodYouAreDefending(gameState)

        # Checks if food has been taken
        if len(crntFood.asList()) < len(preFood.asList()):
            for food in preFood.asList():
                if food not in crntFood.asList():
                    return food

        return None
```
This method is called every turn. It gets the food we are defending from the previous game state and compares it to the current game state. If there is a difference in the food lists it means that the enemy has collected food, we then find the coordinates of that food and update the food taken to those coordinates. [Back to top](#table-of-contents)

## Governing Strategy Tree
This decision tree is used by the defensive agent to decide which 'problem' to pass to the A-star algorithm:

![Defensive Agent Governing Tree](https://user-images.githubusercontent.com/41408837/196861443-74a60879-11f8-4946-90be-f6b00934ccc0.png)

In creating the decision tree for the defensive agent, we wanted to make it support our offensive agent while also being able to defend. As defence is still important, our main priority is it hunt the enemy Pacman away from our base using the 'Hunt Pacman problem', we also use the 'Search taken food problem' for when the defensive agent cannot directly see the enemy Pacman but still needs to find it and eat or chase it away. If our defensive agent is attacking it will search for food away from our offensive agent with the 'search other food problem' but will prioritise eating the scared enemy ghost to clear the path for the offensive agent. The defensive agent, just like the offensive agent, has the 'Escape problem' to avoid the ghost while hunting for food. It also uses the 'return problem' if there are fewer than 3 foods left to hunt or if the time is almost up. If none of the above conditions match the current game state, the default search food problem is chosen. [Back to top](#table-of-contents)

# Application

We used these agents for the preliminary contest and refined them throughout the final contest. These agents perform above average at the preliminary stage and we decide to build our final agents based on them. It requires a lot of trial and error to design and tune the decision tree or the range in the cooperative food searching of the defensive agent to improve their performance. Our way of experimenting is to participate in the feedback contest and run a retrospective analysis of games that we lose and build our decision tree based on it. In the end, We successfully build our strategy where good action plans are chosen with clear decision trees and goals.
[Back to top](#table-of-contents)


# Trade-offs  

## *Advantages*  
* BFS and A* heuristic search algorithms are easy to implement.
* A* search algorithms can provide ideal action plans with a good governing strategy and heuristic.

## *Disadvantages*
* The goal state definition is dependent on the problem definition, follows by a governing strategy. We need to decide the problem to search at each game state explicitly. The optimal action plan will not be useful if the decision strategy is not optimal.
* A* search depends heavily on the heuristic function. A wrong heuristic produces a suboptimal or no solution.
* Search algorithms are dependent on the size of game states. The computation time and space are large for the huge map as we need to expand more states and might not provide the optimal action in the given time limit.
[Back to top](#table-of-contents)

# Future improvements  
We can utilise the feature where agents can share information about the opponent's configuration between themselves. Our defence is quite weak and we can improve it by enabling both agents to generate a plan to chase invaders where one will chase and the other will block invaders' escape route. This will require additional decision trees but can produce better results than the existing solution for this approach.

[Back to top](#table-of-contents)