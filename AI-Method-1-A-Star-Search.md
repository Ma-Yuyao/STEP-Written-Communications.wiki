# AI Method 1 - A Star Search


# Table of Contents
- [AI Method 1 - A Star Search](#ai-method-1---a-star-search)
- [Table of Contents](#table-of-contents)
  - [A Star Search](#a-star-search)
    - [Motivation](#motivation)
    - [Application](#application)
      - [Offence](#offence)
      - [Defence](#defence)
    - [Trade-offs](#trade-offs)
      - [*Advantages*](#advantages)
      - [*Disadvantages*](#disadvantages)
    - [Future improvements](#future-improvements)

## A Star Search

### Motivation  
We can easily access the getMazeDistance function to know the distance between each pair of locations. The breath of any point is limited to 4 in this application and the depth of path is usually under 100. A star search has both time and space complexity of b to the power of the d is considered as an efficient search algorithm. Its guarantee of optimality ensures our agents can use the moves efficiently. We need to consider where should the agents go (goal) under what condition.

[Back to top](#table-of-contents)

### Application  

#### Offence

We may have multiple goals and we just need to achieve one of them as quickly as possible for some strategies. For example, if our agents have eaten some food and need to go back home as quickly as possible, we just need to find one column of the locations in our home that borders with the enemy' area. A star search can be used iteratively to find the path length between the agent's current location and each of the point in the column.

We first considered the strategy of a dedicated defender and a dedicated attacker for the game. However, we found such allocation could be inefficient, especially when our defender could not detect the invader. Therefore, we formulated a strategy shown in the picture below.

![A Star Attacker Strategy](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/AStarAttackerStrategy.png)

![A Star Attacker Strategy text](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/AStarAttackerText.png)

One particularly important parameter to consider is how many food dots to eat before going back home. If the number is set too low, the agents may waste a lot of moves going between the home area and the enemy's food dots. The waste of moves can be magnified near the end of the game where the food left to eat are far from the middle line. If the number is set too high, it will be more likely for our agent to be eaten by the enemy defender.

To eat the food in the enemy's area more efficiently, a partition of the enemy's area is proposed. One of our agents is responsible for eating the food in the upper half of the enemy's region, another is responsible for eating the food in the lower half of the enemy's region.

#### Defence

Instead of a clear split the responsibility of attack and defence, both of the agents take eating the food in the enemy's area as their top priority. At the beginning of the game, they will only perform defence duties when they are on their way to the enemy's area and found an enemy.


![A Star Defence Strategy](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/AStarDefenceStrategy.png)

![A Star Defence Strategy text](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/AStarDefenderText.png.png)

The defence duties are also performed when our Pacmans have been eaten by an enemy ghost. On the way back to the enemy's area, our agent will count the number of our food to defend. A loss of our food indicates there is some invader(s) and we need to eliminate them. However, the enemy's exact location is not always obtainable. If we do not know where the enemy is, a possible good spot to explore is the lost food dot. Due to the long distance between our current location and the lost food, it is highly likely that the enemy has run away from the food so we may not find the enemy by the time we arrive the lost food spot. Therefore, we set a limit of attempts to chase enemy invader by food lost to 3. If the limit has been reached, meaning that we are decreasingly likely to find the invader, we can give up the defence and become an attacker with a probability considering the number of food eaten by the enemy and the total number of food we need to defend.

We found that sometimes our agent may wander around the middle line and does not perform any useful action. If that is the case, our similar behaviours are assigned to our agent ass discussed above. In the scenario where our score is far less than that of the enemy, we need to go home while searching for the enemies in our home.
[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
- The big complex problem can be easily divided into smaller problems. We can easily change the response for each leaf of the decision tree and also tuning the parameters like the number of attempts or the number of food to eat before coming home.

- If a goal is specified, the agent can also find the shortest path to reach the goal where the path is possible.

#### *Disadvantages*
- We may not be able to thoroughly consider all possible scenarios. Our predefined strategy may not work well on all possible layouts.

- Even if we are able to do consider all scenarios, the strategy we choose to respond to each scenario may be not perfect. For example, we partitioned the enemy's area into two half for our agents. There may be some food near the partition line but on the other side of the partition, our agent will ignore these food dots and go for the food in the corner.

- The game state may switch frequently between some leaves on the decision tree, which our defined strategy may have opposite actions for. This causes our agent to move back and forth around some points
[Back to top](#table-of-contents)

### Future improvements  
- We may need to change the threshold in the splitting node of our decision tree. Some threshold such as the number of food to eat before returning home can be based on the layout and score.

- We need to refine our decision tree to handle more possible scenarios. For example, we found the agent could be more intelligent by avoiding eating food in some dead ends if an enemy is nearby.

- We need to consider dead ends in while eating food dots. We found our attackers sometimes eat the dots in the dead end and can be easily eaten by enemy defenders.
[Back to top](#table-of-contents)

*Next chapter: [AI Method 2 - Approximate Q_Learning](https://github.com/Ma-Yuyao/STEP-Written-Communications/wiki/AI-Method-2-Approximate-Q_Learning)*
