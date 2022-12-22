# Evolution of the approach

In this section, we will be critically analysing different approaches that we have attempted and implemented in this project. We will try to outline the strengths and weaknesses of each approach using situations from our self-attempted game and pre-competition replays. Note that, we will only display the best performance of each strategy in this wiki to ensure the originality of the data. We are actually averaging out the results across various feedbacks behind the scenes when making a decision.

### Table of Contents
- [Approach 1 - BFS and A* Agent](#approach-1---bfs-and-a-agent)
  * [Decision Tree Tuning](#11-decision-tree-tuning)
  * [Heuristic Improvement](#12-heuristic-improvement)
  * [Defending Small Food Cluster](#13-defending-small-food-cluster)
  * [Cooperative Food Search](#14-cooperative-food-search)
  * [Strategy Summary](#strategy-summary)
- [Approach 2 - Reinforcement Learning Agent](#approach-2---reinforcement-learning-agent)
  * [Difficulties in Deployment](#difficulties-in-deployment)
  * [Strategy Summary](#strategy-summary-1)


# Approach 1 - BFS and A* Agent (Final Submitted Agent)
----

In this section, we will be explaining and discussing the performance of our BFS and A* Agent approach. Our team decided to start this project with A* search as it is the first heuristic algorithm attempted in our previous assignment and we thought that it is easy to implement. We are pretty confident to make our agents attract more than 53% of points in the preliminary contest. After the preliminary submission, our team preforms above average and we decided to stick with the current solution and build more features upon it. We tried reinforcement learning approach along the way but unfortunately it did not work. So, we ended up integrating one method (heuristic search algorithm) only in our final submission. [Back to top](#table-of-contents)

## 1.1 Decision Tree Tuning
The agent used for the preliminary submission and had an overall above-average performance. However, it has a lot of shortcomings in our opinion due to having a flawed offensive decision tree. 
![image](https://user-images.githubusercontent.com/50645262/196036622-aff0e0b0-e64e-43ca-a98a-0d87a57ee5f4.png)

### Remove Hunter Problem

At first, our offensive agent is a hybrid agent which will hunt enemy pacman that is close to it. In the end, we found it wasting a lot of time as there is no cooperative defense between our ghosts and an enemy pacman can escape easily by eating a capsule or escape back to their territory. Therefore, we remove the hunter problem from the decision tree. Note in the below scenario we are the blue team.

![ezgif com-gif-maker (9)](https://user-images.githubusercontent.com/50645262/196043064-358af577-333c-4aa2-8cb8-507777182cc1.gif)

### Rearrange the sequence of Escape Problem and Search Safe Food Problem

Next, having to choose escape problem before any other problem caused our agent to repeat choosing the escape problem over and over again if enemy ghosts stay around the border even if we are in our own territory. Note in the below scenario we are the blue team.

![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/50645262/196037030-0a92f13d-0bb8-4266-939f-35f3d33278d5.gif) 

As a result, we are forced to implement a problem that allows pacman to move 5 horizontal distance deeper from our home boundary hoping that enemy ghosts move away from the border after losing sight of our agent. It reduces the efficiency of scoring as most of the moves taken do not help in progressing to collect enemy food dots. Therefore, we modified the decision tree to allow our offensive agent to use A* search to search for safe food whenever it is not carrying any food (reaching the home boundary will deposit all the carrying food) while the heuristic function enables our agent to dodge enemy ghosts. After our pacman eats a safe food, we can choose to escape or search for capsules without the need to turn back and bump into enemy ghosts as safe food has more than one escape route. Note that we are the blue team.
| Before | After |
|-----------------|-------------|
| ![ezgif com-gif-maker (2)](https://user-images.githubusercontent.com/50645262/196038235-28740f9f-adeb-44bc-b474-61b816281acf.gif)  | ![ezgif com-gif-maker (12)](https://user-images.githubusercontent.com/50645262/196045578-b2fe7857-f845-401b-ba37-809472b6db68.gif) |

### Remove Dangerous Food problem
Searching for dangerous food while the enemy ghost is scared was also removed from our decision tree after we found the results to be counterproductive. Often, the agent will ignore safe food along its path to dangerous food. From the gameplay below, it can be seen that the agent goes for further second food dots instead of the first food dot. Note that we are the blue team.

![ezgif com-gif-maker (6)](https://user-images.githubusercontent.com/50645262/196042381-5733caa4-739f-44c3-9dde-981f73e42b55.gif)

### _Trade-offs_
One of the trade-offs of this strategy is that our offensive agent will be eaten by an enemy ghost when it searches for food after escaping back to the home boundary if there is no more safe food on the map. Note that we are on the red team in the scenario below.

![ezgif com-gif-maker (3)](https://user-images.githubusercontent.com/50645262/196103415-de372698-f81b-4c0a-8501-98a8dd28d925.gif)


Visit [Offensive Governing Strategy Tree](../AI-Method-1#governing-strategy-tree) to see the full implementation and details of the modified decision tree.

### Preliminary contest results: 

* Position - 6/60 
* Percentile - 68%

![image](https://user-images.githubusercontent.com/50645262/196215560-0ea3e3ac-68a5-411b-938d-5a4951490e7a.png)

### Feedback contest results after change:

* Position - 2/34 
* Percentile - 83%

![image](https://user-images.githubusercontent.com/50645262/196215075-514a188a-c9cc-4f5a-b9b2-04040bbf1ddc.png)

[Back to top](#table-of-contents)

## 1.2 Heuristic Improvement
Our heuristic function used in the preliminary contest only allows our pacman to avoid ghosts when escaping or searching for food in enemy territory. To improve the agent's performance, multiple scenarios need to be considered by the heuristic for each problem.

### Avoid Enemy Ghost
We started implementing a heuristic function to avoid ghosts while searching for enemy food. This heuristic function is used for problems where our offensive agent is escaping a ghost or collecting the first food if they are not currently carrying any food. The heuristic influences the search result by returning a search result that may not be optimal to the goal but will avoid paths where a ghost may be en route. Therefore, we reduce the agent's probability of being caught.

**Escape problem** 

![ezgif com-gif-maker (9)](https://user-images.githubusercontent.com/50645262/196479556-1000995c-219c-4acf-85c7-29018d11da72.gif)



**Search Safe Food problem**

![ezgif com-gif-maker (8)](https://user-images.githubusercontent.com/50645262/196474482-c89b62d3-a882-48c3-a6fd-7b305db0e4a0.gif)


### Avoid Enemy Pacman
Our defensive agent tries to search for enemy food from our side of the map whenever it is scared. Sometimes, it bumps into the enemy Pacman in our territory and starts over again at its starting position which delays our strategy of encouraging the defensive agent to turn offensive. Therefore, we decided to implement an algorithm to allow our feared ghost to avoid Pacman and enter enemy territory successfully. The heuristic value is similar to the heuristic value to avoid Pacman. See [Heuristic Implementation](../AI-Method-1#avoid-enemy-pacman) for more details. Note that we are on red team in the gif below.

| Before | After |
|-----------------|-------------|
| ![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/50645262/196081598-55732aa2-2a83-4b5c-afa9-9e128cb9cd5b.gif)  | ![ezgif com-gif-maker (5)](https://user-images.githubusercontent.com/50645262/196082751-cf3555fb-1ddc-439b-b83a-a9678d0f68fa.gif) |

### Feedback contest results after changes: 

* Position - 1/42
* Percentile - 90%

![image](https://user-images.githubusercontent.com/50645262/196214423-0b0a3ca3-0fec-441f-a8f0-da7596537917.png)

### Avoid Getting "Stuck"
As we tested our agents with the baseline team, it seems that our agents will get stuck at some positions if the chasing enemy agent mimics our actions. To solve this problem, we created an algorithm that increases the heuristic value by the max heuristic value it can achieve based on the previous heuristic values if our Pacman has not visited more than 4 different states in 14 moves. This allows our Pacman to break free by choosing other paths instead of choosing the optimal path to avoid ghosts or suicide to enemy ghosts if necessary (when trapped in an alley in enemy territory which inhibits scoring). This feature is only applied whenever our agents are avoiding enemy ghosts as it is ideal for our ghosts to trap enemy Pacman in our territory which inhibits the opponent's scoring. See [Heuristic Implementation](../AI-Method-1#avoid-getting-stuck) for more details. Note that we are on the blue team below.

| Before | After |
|-----------------|-------------|
| ![ezgif com-gif-maker (6)](https://user-images.githubusercontent.com/50645262/196095159-25e8a187-3b10-48a9-90ae-8a7a697c1cf9.gif)  | ![ezgif com-gif-maker (7)](https://user-images.githubusercontent.com/50645262/196095379-ce058000-7018-43ad-9c90-5664f033f921.gif) |

### _Trade-offs_
One of the trade-offs of this strategy is that our offensive agent will be eaten by an enemy ghost if the enemy ghost is blocking the only route back home. It puts us at a great disadvantage if our offensive agent has collected some food, the opponent's agents have an overall better technique or the game time is almost over. Note that we are on the red team below. After our offensive agent suicide to the enemy ghost, the enemy ghost takes the opportunity to collect our food dots to close the score.

![ezgif com-gif-maker (4)](https://user-images.githubusercontent.com/50645262/196107970-190ee2f0-6122-4cd3-bf7f-e96af474b5bb.gif)

### Feedback contest results after the change:

* Position - 1/45
* Percentile - 92%

![image](https://user-images.githubusercontent.com/50645262/196214192-b3eba152-283b-483d-bb6c-38a4d0778ba6.png)

[Back to top](#table-of-contents)

## 1.3 Defending Small Food Cluster (Experiment)
To test if creating a more defensive agent returned better results, we created a function that activates when the food left defending is less than or equal to 10. This function is used to calculate the mean point and distribution of the food defending, using standard deviations to eliminate outliers. Once the mean point of the food is found, we find the furthest food away from the mean within 2.5 standard deviations. With this, we find the distance between them and use it as the radius of the food left defending. If the radius is less than 5, we set the mean point as the goal state of the defensive agent. This strategy was devised to see if making the defensive agent camp around the last small cluster of food would completely prohibit the enemy Pacman from making any progress. However, because of time constraints, we were unable to refine this strategy and take into account more factors. This strategy was removed from the final version. Note that we are on the blue team below:

| Before | After |
|-----------------|-------------|
|![before-small-cluster-problem-small](https://user-images.githubusercontent.com/41408837/196737296-05812e7e-b19c-474e-a02f-c2b09ab6812b.gif)|![after-small-radius-problem-small](https://user-images.githubusercontent.com/41408837/196737338-f1488ef6-3030-44ac-a8fc-758cc6cbe772.gif)|

### _Trade-offs_
As we did not take into account more factors such as, how far should the defensive agent chase the enemy Pacman before returning to the cluster, if there is still a capsule that the enemy can eat which would nullify the strategy, and is the mean point the correct goal state or should we find the only escape route from the food cluster and camp that instead. We were trading offensive power for this strategy to work, as it means the defensive agent would not be hunting for food near the end of a round if the enemy team collected most of our food. The results show that the strategy was not complete and if time constraints were not an issue, it could have been improved immensely.

### Feedback contest results after the change:

* Position - 2/45
* Percentile - 89%

![image](https://user-images.githubusercontent.com/50645262/196213566-97a5653b-3e08-4dea-836c-b816b4200713.png)

[Back to top](#table-of-contents)

## 1.4 Cooperative Food Search
As we made both our agents more offensive, we realized that they could be more optimised. The main problem was that both agents are hunting for the same foods instead of separating and hunting different foods. To fix this problem we created a new strategy for the defensive agent's food search function. Here we used the **self.agentsOnTeam** variable to retrieve the position of our offensive agent so that our defensive agent can use it to search for food that is further away from our offensive agent. This strategy changes throughout a match, as the food left to hunt decreases, the defensive agent can hunt for food closer and closer to the offensive agent. Overall, this allowed for great coordination between our agents and improved the efficiency of our food search functions immensely. Note that we are the red team in the before section, and the blue team in the after section below:

| Before | After |
|-----------------|-------------|
|![ezgif com-gif-maker (18)](https://user-images.githubusercontent.com/50645262/196724790-7955f925-4b35-40ff-ae82-c1bcdcf43b7d.gif)|![ezgif com-gif-maker (17)](https://user-images.githubusercontent.com/50645262/196724275-92e55611-e4f5-4964-95d9-20daf89c3062.gif)|

### Feedback contest results after the change:

* Position - 1/48
* Percentile - 94%

![image](https://user-images.githubusercontent.com/50645262/196213539-70d443c4-ee78-4760-90d8-b770363925a1.png)

[Back to top](#table-of-contents)

## Strategy summary

| Pros | Cons |
|-----------------|:-------------|
| Excellent offensive power | Average defensive power |
| Good coordinated food hunting | No defensive coordination |
| Great Danger Avoidance | More information on enemy could have been used |

[Back to top](#table-of-contents)

----
## Approach 2 - Reinforcement Learning Agent
----

As is discussed in [Reinforcement Learning](AI-Method-2), the second approach was unable to be successfully deployed as adapting to the capture environment was not achieved. Detailed below are the results found, both the difficulties and also the evidence of a successful RL agent if provided the right game space. [Back to top](#table-of-contents)

## Difficulties in Deployment

This agent did not commence development until after we achieved successful results in the preliminary testing and in the following week. For the first week of development for this agent, we were unsure as to what material from the P3 assignment was available for use with the training of the agent. There were attempts to recreate novel reinforcement learning agent classes from scratch, however, none came close to being able to be run. After confirmation with the course staff, we were given permission to use classes from the P3 assignment to train the agent. These classes were designed to be used for a generalised Pacman game, and could not simply be extended to the capture rule set. Design changes were made to best facilitate valuable Q-Values for the food search problem, as is detailed in the agent approach documentation. A unique training routine that would run episodes to train the agent against null agents was developed at first as a script and then adapted to be conducive to the command line arguments and the capture.py script. The agent was able to run, however, the values of the weights had an incredibly large magnitude when they weren't zero. 

![image](https://user-images.githubusercontent.com/79881171/196863662-b7d3d2e7-0185-40c0-ac57-11313dd87506.png)

This indicated that the agent was continually visiting these specific feature sets as the maximum reward possible would have to be visited thousands of times to produce these values. A separate [captureTraining.py](https://github.com/RMIT-COSC1127-1125-AI22/contest-nazca_x2/blob/main/captureTraining.py) script was then also developed to help visualise the training by hard coding the game display for even if the agent was training. From there we could see that the capture rule set was failing to load. There were two major indicators of this shown in the image below.

![image](https://user-images.githubusercontent.com/79881171/196864062-f1bae35b-aab7-4e20-8775-445c2a5c2b26.png)

* First, there is no colour for each side of the map and no divider signifying each teams base.
* Second, as seen in the printout at the bottom of the image, the red agent would only ever identify its own food as target food, even when using the correct functions provided by the GameState. This occurred for both red and blue agents.

This explained why the training weights were so large, as the agent would find a path to the incorrect food, continually reward itself by staying in those positions, and the food would never get consumed and disappear. Therefore, we had a successful RL agent with a working update function, but no correct way to interpret its environment. Many days were spent trying to figure out the stem of the issue and correct it but to no avail. Eventually, with only days to submission, the RL agent was abandoned in favour of optimising the current agent. [Back to top](#table-of-contents)


## Strategy summary

Partial success, but not deployed.

[Back to top](#table-of-contents)