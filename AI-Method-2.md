# AI Method 2 - Reinforcement Learning

This section explains the attempted implementation of a Reinforcement Learning (RL) agent. The Reinforcement Learning agent designed is an Approximate Q-learning agent that was given specific, small goals to be trained on. The idea was to generate multiple features and weight function pairs that would be trained in individual problem sets, such as hunting for food or escaping a ghost, so as to implement the RL agent seamlessly into the already functioning Governing Strategy Tree. Due to difficulties adapting the environment into a training program that would train the Approximate Q-learning agent for each specific problem set, the agent was ultimately un-functioning. However, we were able to successfully implement a training routine with a successful update function, but other "capture" rule environment factors resulted in the weight and features being unusable. Therefore the RL agent was not submitted as a competitive agent in the final submission, as it was fundamentally disfunctional. 

Implementations:   
[qLearningAgents.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/qLearningAgents.py)
[TrainQLearn.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/TrainQLearn.py)

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
- [Motivation](#motivation)
- [Application](#application)
  * [Search Food Problem Design](#Search-Food-Problem-Design)
    * [Identity Extractor](#"Identity-Extractor")
    * [Reward](#Reward)
  * [Customising the Capture Rules and Developing Training Routine](#Customising-the-Capture-Rules-and-Developing-Training-Routine)
  * [Errors in Training](#Errors-in-Training)
- [Future improvements](#future-improvements)

# Governing Strategy Tree  

The Governing Strategy Tree was to follow the design made in the [BFS and A* Search (Heuristic Search Algorithms)](AI-Method-1) implementation. This is because through the preliminary submission we found excellent success with this governing strategy tree, and felt that an RL agent would not necessarily be able to be trained to handle the complexities of the tree that was developed. Therefore, the design was to develop multiple Q-Value sets, with each trained on the specific problem that was to be used in the decision tree. Leveraging the tree, we had five separate problems to train the RL agent on: 

  * Search capsules problem
  * Search safe food problem
  * Search food problem
  * Escape problem 
  * Return problem

Therefore, if successful, we would simply be replacing the A-start and heuristic for each problem with a trained agent that would handle the problem better. Certain aspects of the Governing Tree's selection process also influence the way the agents are to be trained, and this is explored in depth in the **Search Food Problem Design**.

# Motivation  

The team was intent on exploring the powerful use of the RL agent after seeing its efficacy in Assignment P3. Given the "Capture the Flag" game mode provided an extended depth and complexity to the Pacman game, it was decided that producing a single RL agent for the entire problem space would have extensive challenges and prove largely ineffective. Therefore, we opted to maintain the governing tree decisioning process and discretise the RL agent into multiple trained value sets that would be individually called when the current game-context required them. The agent would then follow an action set that would be based on a getQValue function which would be using the respective problem's previously trained Q-Values (calculated from the features and weights dot product). All weights would be pre-trained and in the implementation in the competition there would not be an update function with each observation, simply an action returned based on the Q-Value returned.

[Back to top](#table-of-contents)

# Application  

To implement the agent the generalised ReinforcementAgent class from Berkeley P3 was extended to a Q-Learn agent and then an Approximate Q-learn agent. Such that the agent would appropriately load and behave in the capture rule set and also have access to previously developed agent functions, the ReinforcementAgent class was re-written to extend the ReflexCaptureAgent implemented in [myTeam.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/myTeam.py). These classes would be used in the training process, updated features and weights as they were run through a randomised set of capture maps with different rewards and feature sets depending on the problem at hand (searching food, escaping etc). The intention was to save these features and weights as a Q-value dataset per problem, which would be loaded at the beginning of the offensive or defensive agent's registerInitialState function. From there, each agent would be able to choose an action from the Q-Values returned that were optimised for the current problem chosen by the Governing Tree. Therefore, the main challenge of the RL agent is implementing an effective training program.

## Search Food Problem Design

The first agent set to be trained was for the search food problem. This is because the search food problem is simple in both the ability to reward the agent and is fundamental to the success of the capture team. The basic ApproximateQAgent functions were developed and tested against the P3 assignment, passing the assignment's autograder which confirms the agents getWeights, getQValue, getPolicy, and update functions were all operational. The changes required to adapt this Approximate Q-Learn infrastructure to the Capture game were in how the agent is rewarded, and how the features are defined.  

### Identity Extractor
The identity extractor class provides a data structure for which the feature set searched and its respective value can be extracted and used in the calculation of the Q-Value. The extractor was designed such that the feature itself would hold relevant information to the search food problem, and its value would also be meaningful in what the feature represented in terms of the search food goal. 
```python
    def getFeatures(self, state, action, agent):
        """
            Get the feature values for a state/action pairs.
        """
        feats = util.Counter()
        successorGameState = agent.getSuccessor(state, action)
        foodList = agent.getFood(successorGameState).asList()
        agentState = state.getAgentState(agent.index).getPosition()
        dist, minDistFood = self.minDistToFoodCluster(state, agent, agentState, foodList)
        sizeOfCluster = self.sizeOfFoodCluster(minDistFood, foodList)
        if dist == 0:
            feats[(dist, sizeOfCluster)] = sizeOfCluster
        else:
            feats[(dist, sizeOfCluster)] = (1.0 / dist) * sizeOfCluster
        return feats
```

The getFeatures function is provided with a gamestate, an action, and the RL agent itself. In P3 we saw the state and action used as a feature tuple, as with a static map type each position of the agent and following action made was meaningful information with regards to how the Pacman was going to perform. In our context we are developing an agent that is to perform with dynamic and randomized capture maps. While provided with the same information, the getFeatures function is designed to use the state and action of the agent to interpret a more general feature set about the current game state which could be meaningful across all map types in the search for food. Therefore, the feature used as the key in the features data structure is a tuple of the calculation of the agent's distance to the nearest food, and the size of the cluster of that food. These features are considered relevant in the search for food as we want to prioritise the closest food, however, if there is a lower density of nearby food to that position then we should consider it less attractive an option than if there were a high density. These food densities are calculated by forming a radius around the food, and considering the number of food within that radius the "cluster" size.

```python
    def sizeOfFoodCluster(self, foodZero, foodList):
        clusterRadius = 3
        sizeOfCluster = len([food for food in foodList if util.manhattanDistance(foodZero, food) <= clusterRadius])
        return float(sizeOfCluster)

    def minDistToFoodCluster(self, state, agent, agentState, foodList):
        aStarRes = agent.aStarSearch(SearchFood(state, agent, agent.index), state, agent.manhattanHeuristic)
        return len(aStarRes), tracePosMoves(agentState, aStarRes)

    def tracePosMoves(pos, moves):
        for action in moves:
            action = action.lower()
            if action == 'west':
                pos = (pos[0] - 1, pos[1])
            elif action == 'east':
                pos = (pos[0] + 1, pos[1])
            elif action == 'north':
                pos = (pos[0], pos[1] + 1)
            elif action == 'south':
                pos = (pos[0], pos[1] - 1)
        return pos
```

The above three functions are used to calculate the distance-to-nearest-food and size-of-cluster tuple. Initially, the distance to the food was found using the manhattan distance function, however, this was considered to be too general and misleading for the agent given that walls in the randomised capture layouts could provide confusing results, with a Pacman agent stuck on the other side of an extended wall with food just on the other side. Given we have agent class functions present in the agent due to the extension of ReflexCaptureAgent, the A-Star search function was implemented as a way to find the closest food. Given this function was also the way the A-Star agent was locating food in the same problem space, extending the A-Star search using a learning agent along with the food cluster information was a logical next step in optimising the problem. Using the AStar search did come at a computational cost, however, the training times were not unreasonable and as our agent would not be trained during the competition, it should not affect our resulting performance. The tracePosMoves function was developed to help adapt the ReflexCaptureAgent's aStarSearch function to the current context, where a final position coordinate is required rather than a set of moves to get there. By traversing the set of moves in question, the final position could be found.

Once the distance and cluster values were calculated, a resulting value needed to be assigned to the feature.  
```python
        if dist == 0:
            feats[(dist, sizeOfCluster)] = sizeOfCluster
        else:
            feats[(dist, sizeOfCluster)] = (1.0 / dist) * sizeOfCluster
        return feats
```
The above *if-else* block covers the calculation and assignment of the feature value. Given the capture rules, the distance to the nearest food should never be zero. This is because the food is no longer present in the game state if this is the case, and we use the successor state to acquire the food list. However, for safety and to avoid a division by zero error, the case where this occurs is covered with an if statement, and the value assigned will always be greater than the maximum value of the case where a food's distance is greater than zero. The most utilised case where distance is greater than zero uses the product of the inverse of the distance (to penalise further away foods) and the size of the cluster (to incentivise large clusters). This is all returned as a Features Counter class, which is an extension of the python dictionary class adapted for improved use with numbers.

### Reward
When performing observations with each action the update function is called. The update function takes relevant information on the game context, and a value for the reward experienced in that context. In the original [learningAgents.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/learningAgents.py) supplied by P3, the reward is determined by checking for a difference in score. In the capture rules, the score is only changed when captured food is returned to the home base, and this is not conducive to effectively rewarding an agent searching for food. 
```python
    def observationFunction(self, state):
        """
            This is where we ended up after our last action.
            The simulation should somehow ensure this is called

            -- THIS IS EDITED BY STUDENTS --
            The function is edited to observe a reward for eating a dot, not tracking the score specifically.
            This is because the score is measured differently in the capture game.
        """
        if not self.lastState is None:
            reward = 0
            previousGameState = self.getPreviousObservation()
            if previousGameState is not None:
                previousFood = self.getFood(previousGameState).asList()
                if state.getAgentState(self.index).getPosition() in previousFood:
                    reward = 2
            self.observeTransition(self.lastState, self.lastAction, state, reward)
        return state
```

Given the value for a feature could be significant (up to 2 or 3) it was decided that the reward value should reflect a similar increase when a food is eaten, that way producing better Q-Values. The reward value itself may have been updated later to optimise the training, however, as is discussed further the training routine was never successfully completed. The observation function above was edited to give a reward if the current position of the agent is in the food list of the previous state. Therefore, food has been consumed. This was functional and reward printouts were seen during testing.

## Customising the Capture Rules and Developing Training Routine
During development of the RL agent, the Governing Tree contained a rule that we would only consume eight food dots before depositing them back to the base. This was later optimised, however, at the time of development was considered and passed into the training of the RL agent. The Capture rules were altered so as to exit the game after eight food dots were consumed. Supporting code was written in the myTeam.py, and a new file [captureTraining.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/captureTraining.py) was produced which was mainly a copy of the capture.py file but with changes made to exit the game after eight food were consumed and also to toggle the graphics display.

Initially, the file [TrainQLearn.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/TrainQLearn.py) was produced to run the training routine on the Approximate Q-learning agent. This was used to utilise the capture rules, capture map generation, and customise the input agents so only one was the Q-Learn, learning uninterrupted, while the other three agents playing were novel NullAgents.
```python
    class NullAgent(CaptureAgent):
    '''
        A Null Agent to handle other agents required for training.
    '''
    def chooseAction(self, gameState):
        return 'Stop'
```

Later the agent was trained using the commands through the command line options. 

## Errors in Training
After much development, the agent was able to train error-free and was running games, with the weights data updating as the agent made observations. However, as seen below, the magnitude of the weights being observed were incredibly large.  

![image](https://user-images.githubusercontent.com/79881171/196836719-f88c1a4c-40ff-44b0-8a6d-c1bc1b42a6e3.png)  

The graphics were turned on to find that the Capture rules were not loading properly, and there was no red or blue division in the map. Further, through printouts, the agent's food list was always reflecting its own team's food. 

![image](https://user-images.githubusercontent.com/79881171/196846922-0ca94d71-7a5c-4fe8-bb65-a3c24731e5e1.png)


This was the cause for the incredibly high magnitude weights, as the agent would approach the food, and then oscillate between each food dot, never capturing it such that it disappears, but continuing to gain high reward values for occupying the same position. After countless hours the issues with the agent's ability to load the correct rules and food list could not be fixed, and with submission fast approaching the RL agent was abandoned.


[Back to top](#table-of-contents)



# Future improvements  

The key to improving the Approximate-QLearn RL agent implemented in this submission is to ensure that the rule-set and capture game are correctly loaded for the agent. Despite best efforts, this appears to be the only thing limiting the agent's implementation, as we saw evidence of the weights correctly learning and updating values as per the training. However, given the fundamental basis of the training was incorrect as the agent was trying to consume its own food, the weight values were meaningless.  

Once the agent is properly loaded into a game context, it should be written to save the Q-Values data after training, and in the governing tree of the competition agent the actioning for the problem space should be decided from the respective trained Q-Values. This can then be compared to the previous agent performance in each problem context and implemented appropriately.


[Back to top](#table-of-contents)
