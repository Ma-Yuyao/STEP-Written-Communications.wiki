# Design Choices
## Table of Contents
- [Design Choices](#design-choices)
  - [Table of Contents](#table-of-contents)
  - [General Strategies](#general-strategies)
  - [Offence](#offence)
  - [Defence](#defence)

## General Strategies
* **Roles of Agents**: 
There are two teams in each game and two agents in each team. The agents in our team can choose to attack by invading 
into the enemy's home and eating their food, or defend our food by prohibiting the agent(s) in the opponent team from 
entering our area. There is a trade-off between the increase of our score by attacking and limiting opponents score. 
To balance the trade-off, we need to consider how aggressive our strategy should be in terms of how much effort are 
allocated to attack.

* **Time Limit**:
There are up to 15 seconds to prepare at the beginning of each game. We can make use of this time to compute some general information like dead ends and store them in the instance variables to save computation time for each move of our agent, which also has a limit of 1 second.

* **Layout**:
The strategy should be generally applicable to various layouts randomly selected for the competition. We have no 
knowledge of the layout before the game starts, or what action our enemies will take until the action has been taken. 
Therefore, formulation of a strategy specific to some layouts or enemy behaviour is useless.

* **Dead End**:
The strategy should consider avoiding the problem of getting into dead ends. In this game, if our offensive agents can avoid getting into dead ends, in most cases the enemy's defensive agents cannot catch up with us, which guarantees safety of our offensive agents. 

    *Note: The term 'dead ends' used here represents the areas circled by red and blue rectangles in the following figure*

    ![dead-end](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/Dead-end.jpg)


## Offence
- Our attackers should eat the food and return the food as soon as possible. However, there might be a dilemma where the more food dots we eat, the more likely we are eaten by enemy defenders. 

- If we use two agents to attack without playing any defense duties, when our agents are not efficient enough, our score may be overtaken by the opponent.

- Following the shortest path can be risky. For example, if we choose the shortest path to go back home, the path can also be estimated by our opponent.

The implementation of our offence agents (attackers) can be found in the following link:

  - [Offence Agent in A Star Search](https://github.com/Ma-Yuyao/STEP-Written-Communications/wiki/AI-Method-1-A-Star-Search#offence)

- [Offence Agent in Approximate Q Learning](https://github.com/Ma-Yuyao/STEP-Written-Communications/wiki/AI-Method-2-Approximate-Q_Learning#offence)

## Defence

The biggest challenge for our defence agent is the observation limit. If we can only observe the enemy invaders within a distance of 5 and the invader tries to go back home immediately when it can observe our defender, we may never be able to catch and eat the invader.

The implementation of our defence agents (defenders) can be found in the following link:

- [Defence Agent in A Star Search](https://github.com/Ma-Yuyao/STEP-Written-Communications/wiki/AI-Method-1-A-Star-Search#defence)

- [Defence Agent in Approximate Q Learning](https://github.com/Ma-Yuyao/STEP-Written-Communications/wiki/AI-Method-2-Approximate-Q_Learning#defence)


*Next Chapter: [AI Method 1 - A Star Search](https://github.com/Ma-Yuyao/STEP-Written-Communications/wiki/AI-Method-1-A-Star-Search)*
