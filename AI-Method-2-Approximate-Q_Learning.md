# AI Method 2 - Approximate Q_Learning


# Table of Contents
- [AI Method 2 - Approximate Q_Learning](#ai-method-2---approximate-q_learning)
- [Table of Contents](#table-of-contents)
  - [Approximate Q learning](#approximate-q-learning)
    - [Motivation](#motivation)
    - [Application](#application)
      - [Offence](#offence)
      - [Defence](#defence)
    - [Trade-offs](#trade-offs)
      - [*Advantages*](#advantages)
      - [*Disadvantages*](#disadvantages)
    - [Future improvements](#future-improvements)

## Approximate Q learning

### Motivation  
Q learning is believed to be more generalisable compared to heuristic search. However, Q learning algorithm is unable to deal with any unknown scenarios and it can be extremely time-consuming to train a Q learning agent given the large number of possible states. Therefore, we decided to use approximate Q learning agent, which simplifies the problem by only considering a limited number of features and can approximate the states that have not been encountered previously.

[Back to top](#table-of-contents)

### Application 
We need to choose a number of features to be considered for our agents to take appropriate actions.

#### Offence

- The list below shows the features we used for our attackers.
    * stop: stay in the same location
    * Be-eaten: whether the agent is eaten by an enemy ghost
    * Go-home: if the number of food dots left is less than 2, we can go home and win the game
    * Eats-food: whether the agent eats a food 
    * Distance-ghost: the distance to the nearest ghost if observable
    * eat-capsule: whether the agent eats a capsule
    * Distance-capsule: distance to the capsule
    * Temp-go-home: similar to but distinct from go-home, the agent can eat some food on the way home if it is safe to do so
    * eat-ghost: whether the agent eats a scared enemy ghost
    * distance-food: distance to the nearest food dot
    * Dist2bestentry: distance to the best entry, which is calculated based on the distance from the entry to the ghost and food
    * In-dead-end: whether the agent is in a dead end
    * Returns-food: return the eaten food to the home near the midline
    * Bias and Bias1 : It is likely that features can be the same and therefore the calculated Q value for two or more actions can be the same. The bias features are introduced to break the tie.


#### Defence
- The list below shows the features that we used for our defender.
    * On-defences: The number of agents as defenders in our team
    * Numinvaders: The number of agents as attackers in the enemy's team
    * Invader-disatance: The distance between the agent and an invader
    * stop: stay in the same location
    * Reverse: whether the agent hovers around some locations
    * to-secfood: the distance between the agent and the food lost if the invader's location is not observable
    * defencePosition: the position that is most close to all entries, used for the game state where no food to defend has been eaten by an enemy invader
    * eat-invader: eat the invader
    * bias: It is likely that features can be the same and therefore the calculated Q value for two or more actions can be the same. The bias features are introduced to break the tie.
    
    * (if the agent is in the enemy's area, the features below will encourage the agent to return home and defend our food)
    * Go-home: the distance to home
    * Distance-ghost: the distance to an enemy ghost
    * In-dead-end: whether the agent is in a dead end
    * far-away-each-other: the distance between two defender agents, aimed to coordinate two defenders to eat invader

All the features related to distance has been normalised. The normalisation is performed by dividing the actual distance and a normalisor, which is the total number of cells that is not walls in the map.
The identification of dead ends is performed at the start of each game and relevant information is stored in instance variables.

- Reward: An intuitive reward is the game score we get but it is very sparse. We need to shape the reward so that the agent is encouraged to do something beneficial and use a negative reward to penalise the agent when it does something we do wish it to do.
    * Rewards for the attacker agent:
       * if it eats a food, reward + 1
       * if it eats a capsule, reward + 10
       * if it is eaten by a ghost, reward -100
       * if it stops, reward -1
       * if the food it carries now is more than the food it carried in the previous game state and it is not eaten by a ghost, reawrd + 4 * number of food it carries now
       * if it is any increase in the game score, reward + the increase in the game score  
       
- Switch between the attacker and defender
    * At the start, both agents act as attackers. One of them attempts to enter the enemy's area by the best entry in the upper part, the other attempts to enter the enemy's area by the best entry in the lower part.

    * On their way to the enemy's area, if they can observe an enemy, the attacker will be switched to a defender.

    * If the number of food dots left for us to eat is below a certain threshold, one of the attackers goes back home and becomes a defender. If the defender can observe the invader and the number of food the invader carries exceeds a certain amount, the other attacker goes back home and two defenders try to surround the invader.

- Training:
  - We have initially trained out one attacker agent and one defender agent against the baselineTeam.
  - We also trained our approximate Q learning agent against the a* agent. If there is hard promotion,
  - We train two attacker agents against two defender agents.

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
- The approximate Q learning algorithm is more generally applicable to different layouts. We do not need to formulate a fixed set of strategies as we do in the A star search algorithm.  

- The computation time for each move is significantly shorter than A star search. It does not require the a long path finding for most of the time.

#### *Disadvantages*
- Modification of the features is more costly. Adding or deleting a feature requires retraining of the agents, which could be time consuming.

- We do not have a strong opponent to train our agents. We can only train our agents against the baseline team or the agents developed by ourselves.
We can not keep improving our agent without a stronger opponent for the training and feature selection. 
[Back to top](#table-of-contents)

### Future improvements 
- We found that our dead end detection method worked well overall but it ignored dead end in certain shape. In the default layout, the dead end shown in the picture below has not been identified.
  
  ![DeadEndIgnored](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/DeadEndIgnored.png)
  
  If a dead end has not been detected, the agent may rush into it when it is chasing by an enemy defender. 
  
  For some layouts where there are some food dots in deep dead ends, the enemy defender can be alerted if we have eaten those food, and then they can easily capture us. It can be hard for us to escape from such chase as we may not be aware of the location of the enemy defender(s) before going into the dead ends. We need to balance the trade-off between the risk of being eaten by the defender and eating the food in the deep dead ends.

- It still takes a long time to converge to the optimal policy even if we have reshaped the reward. We can shape more reward to encourage intended behaviours or penalise unintended behaviours. For example, we find our agent does not strictly follow the shortest path when going back home. We can penalise the agent if it deviates from the optimal path found by heuristic search algorithms like A star search. 
[Back to top](#table-of-contents)

*Next chapter: [Evolution and Experiments](https://github.com/Ma-Yuyao/STEP-Written-Communications/wiki/Evolution)*