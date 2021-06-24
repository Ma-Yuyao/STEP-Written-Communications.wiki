# Evolution of the approach

## Table of Contents
- [Evolution of the approach](#evolution-of-the-approach)
  - [Table of Contents](#table-of-contents)
  - [First Agent - A Star Only](#first-agent---a-star-only)
    - [Demo](#demo)
      - [Competition results: Position - 10/20 | Percentile - 50%](#competition-results-position---1020--percentile---50)
      - [Strategy summary](#strategy-summary)
      - [Main Issues](#main-issues)
      - [Further improvement to be considered:](#further-improvement-to-be-considered)
  - [Second Agent - A Star And Approximate Q learning V1.0](#second-agent---a-star-and-approximate-q-learning-v10)
    - [Demo](#demo-1)
      - [Competition results: Position - 33/55 | Percentile - 60%](#competition-results-position---3355--percentile---60)
      - [Strategy summary](#strategy-summary-1)
      - [Main Issues](#main-issues-1)
      - [Further improvement to be considered:](#further-improvement-to-be-considered-1)
  - [Third Agent - A Star And Approximate Q learning V2.0 (Preliminary version)](#third-agent---a-star-and-approximate-q-learning-v20-preliminary-version)
    - [Demo](#demo-2)
      - [Competition results: Position - 60/81 | Percentile - 74%](#competition-results-position---6081--percentile---74)
      - [Strategy summary](#strategy-summary-2)
      - [Main Issues](#main-issues-2)
      - [Further improvement to be considered:](#further-improvement-to-be-considered-2)
  - [Fourth Agent - Approximate Q learning Only (Final submission version)](#fourth-agent---approximate-q-learning-only-final-submission-version)
    - [Demo](#demo-3)
      - [Competition results: Position - 50/89 | Percentile - 56%](#competition-results-position---5089--percentile---56)
      - [Strategy summary](#strategy-summary-3)
      - [Main Issues](#main-issues-3)
      - [Further improvement to be considered:](#further-improvement-to-be-considered-3)

## First Agent - A Star Only

Date: October 1st. 

<!-- Source File: [approach1-AStartOnly.py](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/approach1-AStartOnly.py) -->

### Demo
*Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>.*

![Demo 1](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.1-Astar-Demo.gif)


#### Competition results: Position - 10/20 | Percentile - 50%

![Result](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.1-result-short.png)

#### Strategy summary
- Only use A Star algorithm to find the shortest path to the specific goal.
- Both agents are more inclined to attack, and will only consider defence if there is an enemy within 5 moves.
  - One agent tries to eat all the food in the upper part of the enemy’s home.
  - Another agent tries to eat all the food in the lower part of the enemy’s home.

| Pros | Cons |
|-----------------|:-------------|
| A Star technique is easy to implement | Considering avoiding enemies and other issues, the algorithm is not intelligent enough  |
| Good effect in finding the shortest path to a goal    | Unexpected scenario can easily crash the agent. For example, if too much goal is given, it will cause too much calculation, and sometimes the calculation time will exceed the time limit|

#### Main Issues
1. Our Pacman sometimes ran into the enemy. The logic to escape from a defender on enemy’s side is problematic.
   
   *Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>. Our agent ran into an enemy defender **in the lower part of the blue area**.*
    ![Issue 1](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.1-Q1.gif)
    
    Possible reasons:
    - The position of the enemy defender is erroneous.
    - The planned logic to escape from the enemy is not well implemented.

2. Our attacker hovers around the border.
   
   *Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>.*
    ![Issue 2](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.1-Q2.gif)
    
    Possible reasons:

    It was intended to let the attacker come back home by following the shortest path from the current position to a point on the border when :
    - an enemy is near and
    - Our agent is in enemy’s home and 
    - the enemy is a ghost (at enemy's home) rather than Pacman (at our home)

    However, the implementation skipped the last condition.

#### Further improvement to be considered:
- Use **Approximate Q learning** to make our attack and defense more efficient and intelligent. 
- Goal defined by us may not be generalisable. The agent may have poor performance when the comes into a situation that has not been defined.
 
## Second Agent - A Star And Approximate Q learning V1.0

Date: October 9th. 

### Demo
*Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>.*

![Demo 2](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.9-AstarandQ-Demo.gif)

#### Competition results: Position - 33/55 | Percentile - 60%

![Result](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.9-result-short.png)

#### Strategy summary
- Combine both A star and Approximate Q learning algorithms
- One attacker and one defender in our team. 
  - Attacker
    - The attacker eats food and avoids the enemy defenders by Approximate Q learning. 
    - The attacker goes back to home by A star search.
  - Defender
    - The defender patrols our midline. If it finds information about the enemy, it will go to chase.

| Pros | Cons |
|-----------------|:-------------|
| The agent is much more intelligent and reasonable in dealing with complex situations by using Approximate Q leanring | Approximate Q learning Algorithm implementation is much more complicated  |
| Use Approximate Q learning to make Agents better deal with complex environments. Using the A star algorithm to find the shortest path feature makes the Agents go home more efficiently    | The setting of features and corresponding weights is not easy, which needs time to train  |

#### Main Issues
1. The chosen entry to the enemy area should be optimised. The enemy defender may patrol on the border and our attacker cannot enter the enemy's area. As shown in the animation below, our attacker stubbornly attempts to enter the enemy’s area multiple times.
   
   *Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>.
    ![Issue 3](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.9-Q1.gif)
    
    Possible reasons:
    - Our Approximate Q learning algorithm has included a feature to accommodate this issue. It is believed that the weight for this feature is not big enough to let the agent choose another path to enter the enemy's area when the enemy defender is nearby.

2. Our attacker goes into the dead end and is bound to be eaten if followed closely by enemy defender. 
   *Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>. As shown in the animation below. Our attacker (<font color=red>red</font>), goes into a deadend while escaping from the enemy.*
    ![Issue 2](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.9-Q2.gif)
    
    Possible reasons:
    - Our deadend detection is problematic so the entry to the deadend has not been added to the list of deadends.
    - The deadend has been detected but the feature dealing with deadend was not well implemented.

#### Further improvement to be considered:
- **One attacker and one defender** may not be the optimal solution. The benefit of defenders is not significant. The shift between attacker and defender should be considered. For example, we can have two attackers when our score is low. One attacker and defender, or two defenders when our score reaches some threshold.
- The strategy of our attacker can be improved. Our attacker seems to be too **greedy**. We set it to eat half of all food dots at the beginning before coming back home. However, such behaviour turned out to be very reckless as there are multiple times when the attacker is captured by the enemy defender(s). In this scenario, all the efforts made to eat the food by the attacker is wasted. We should consider how many food dots to eat before our attacker should go back home.

## Third Agent - A Star And Approximate Q learning V2.0 (Preliminary version)

Date: October 12th. 

<!-- Source File: [approach2-AStartandApproxQlearning.py](https://github.com/COMP90054-classroom/contest-tang/blob/master/approach2-AStartandApproxQlearning.py) -->

### Demo
*Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>.*

![Demo 3](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.9-AstarandQ-Demo.gif)

#### Competition results: Position - 60/81 | Percentile - 74%

![Result](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.12-result.png)

#### Strategy summary
- Combine both A Star and Approximate Q leanring algorithms
- One attacker and one defender in our team. 
  - Attacker
    - The attacker eats food and avoids the enemy defenders by Approximate Q Learning. 
    - The attacker goes back to home by A Star search.
    - When the attacker is about to enter the enemy area near the midline, it will judge whether the selected entrance is defended by the enemy, and if so, choose another entrance
  - Defender
    - The defender patrols up and down our midline
    - If defender gets the enemy's information (within five moves), goes to chase the enemy
    - If our food is eaten, goes to the eaten food and chases the enemy

#### Main Issues
1. Our attacker hovers and circles with the enemy defenders near the midline.
   
   *Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>.
    ![Issue 3](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.12-Q1.gif)
    
    Possible reasons:
    - The function of reselecting the entrance when the enemy's defense is blocked in the midline has BUGs and does not play its due effect.

2. Our attacker sometimes crashes into the enemy defense when preparing to cross the midline and enter the enemy area.
   *Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>.*
    ![Issue 2](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.12-Q2.gif)
    
    Possible reasons:
    - The possible reasons are the same as for issue 1.
  
3. When the two algorithms switch, the agent sometimes shows a **conflict**, which makes some unexpected actions appear. Besides, the A star algorithm is mainly used to find the shortest path home, which can be achieved by Approximate Q learning, so it is of little significance to use A star in our design. So we choose to give up the A Star algorithm and only use Approximate Q learning.

#### Further improvement to be considered:
- Give up the A Star approach and try to use **only Approximate Q learning**.
- Continue to optimize the current offensive and defensive logic. Consider adding an **offensive and defensive conversion mechanism** --- when our team scores less, double attackers; when our team scores to an advantage, switch to defensive mode.

## Fourth Agent - Approximate Q learning Only (Final submission version)

Date: October 21st. 

<!-- Source File: [myTeam.py](https://github.com/COMP90054-classroom/contest-tang/blob/master/myTeam.py) -->

### Demo
*Our team is <font color=red>red</font>, and the enemy is <font color=blue>blue</font>.*

![Demo 3](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.25-Qlearning-Demo.gif)

#### Competition results: Position - 50/89 | Percentile - 56%

![Result](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/10.25-result.png)

#### Strategy summary
- Only use Approximate Q learning.
- Complete offense and defense conversion function. When certain conditions are met (such as when the score exceeds the enemy), the offensive mode is switched to the defensive mode.
- Keep the two agents as far away as possible to achieve separate attacks from the top and bottom when attacking, which improves the attack efficiency

| Pros | Cons |
|-----------------|:-------------|
| The agent is much more intelligent and reasonable in dealing with complex situations by using Approximate Q leanring | Approximate Q learning Algorithm implementation is much more complicated  |
| Approximate Q learning allows us to define different features to make agents fit various complex scenarios | The setting of features and corresponding weights is not easy, which needs time to train| 
The approximate Q learning algorithm is more generally applicable to different layouts. We do not need to formulate a fixed set of strategies as in the A star search algorithm.  | When using Approximate Q learning, debugging is not simple: As there are many features in Approximate Q learning which affect each other. When a problem/unexpected action occurs, it is more difficult to find and fix the problem. |

#### Main Issues
1. The competition results of the current agent design are highly uncertain. In different layouts, it can reach the top 20 when performing well, but when the performance is not good, it will only be around top 60.
  
    Possible reasons:
    
    - The reward setting is not reasonable enough, which makes the two sides of the games tend to tie. In this case, training is meaningless.
    - There are not enough training times, resulting in some states that are not considered, so the learning approximation is not good enough for some special states.
    - The layout used for training is too single.
 
2. When our offensive agents eat food with a dead-end depth ≥ 3, it is overtaken by enemy defenders and eaten then.

    *Note: The term **'dead-end depth'** used here represents the distance from the dead-end food to the dead-end entrance.*
    
    *For example, as shown in the figure below, there are 2 dead-end foods 2 and 3 circled in red. The entrance of the dead-end area is defined as the position where 1 is located. Then the dead-end depth of food 2 is the distance from the dead-end entrance(1's position), namely 5. Similarly, the dead-end depth of food 1 is 6.*

    ![dead-end-depth](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/master/img/Dead-end-depth.png)
   
    Possible reasons:

    - The food-eating strategy is risky: we can only get the information of enemy defenders within 5 steps from us. This leads to a higher risk of choosing to eat food with a dead-end depth >=3, which is easy to be blocked by the enemy at the door and then eaten.
  
#### Further improvement to be considered:
- Train more times using different layouts. Try to **improve the stability** of performance.
- The current features and corresponding weights in Approximate Q learning need to continue to be optimized to find the best parameters.
- Figure out how to achieve **'mutual assistance'** between our two agents. For example, when one of our offensive agents is in danger (such as being surrounded by 2 enemy defenders), another offensive agent chooses to eat capsules to help it out.