# Performance and Analysis of Different Approaches
## Table of Contents
- [Performance and Analysis of Different Approaches](#performance-and-analysis-of-different-approaches)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Comparison of Different Approaches](#comparison-of-different-approaches)
    - [Result](#result)
  - [Analysis](#analysis)
## Introduction

In this project we have mainly implemented three approaches:

1. [A Star Search](Evolution#first-agent---a-star-only)
2. [Approximate Q learning](Evolution#fourth-agent---approximate-q-learning-only-final-submission-version)
3. A Star Search and Approximate Q learning ([Version 1.0](Evolution#second-agent---a-star-and-approximate-q-learning-v10) and [Version 2.0](Evolution#third-agent---a-star-and-approximate-q-learning-v20-preliminary-version))

At last, we choose the second approach [Approximate Q learning](Evolution#fourth-agent---approximate-q-learning-only-final-submission-version), which has the best performance.

## Comparison of Different Approaches

### Result
1. **A Star Search**

    **Sample selection:** from 10.1 03:04:00 to 2020-10-08 15:04:00, a total of 15 games.
    
    **Ranking top-x% of our design and other 4 staff teams:**

    ![Top-x for A star](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/Ranking-Topx-for-AStar.png)

    **The number of ranking higher than different staff teams**
    | Staff team | Counts | Percentage |
    |-----------------|:-------------|:-------------|
    | staff_team_basic | 15 | 100% |
    | staff_team_medium | 14 | 93% |
    | staff_team_top | 0 | 0% |
    | staff_team_super | 0 | 0% |

-----

2. **Approximate Q learning (The approach chosen for final submission)**

    **Sample selection:** from 2020-10-21 15:05:00 to 2020-10-24 20:05:00, a total of 14 games.
    
    **Ranking top-x of our design and other 4 staff teams:**

    ![Top-x for Approximate Q leanring](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/Ranking-Topx-for-Approximate-QLearning.png)

    **The number of ranking higher than different staff teams**
    | Staff team | Counts | Percentage |
    |-----------------|:-------------|:-------------|
    | staff_team_basic | 14 | 100% |
    | staff_team_medium | 14 | 100% |
    | staff_team_top | 6 | 42.8% |
    | staff_team_super | 0 | 0% |

-----

3. **A Star and Approximate Q learning**

    **Sample selection:** from 2020-10-09 04:05:00 to 2020-10-21 10:05:00, a total of 33 games.
    
    **Ranking top-x of our design and other 4 staff teams:**

    ![Top-x for A Star and Approximate Q leanring](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/Ranking-Topx-for-AStar-and-Approximate-QLearning.png)

    **The number of ranking higher than different staff teams**
    | Staff team | Counts | Percentage |
    |-----------------|:-------------|:-------------|
    | staff_team_basic | 31 | 93.9% |
    | staff_team_medium | 25 | 75.8% |
    | staff_team_top | 3 | 9.1% |
    | staff_team_super | 0 | 0% |

-----

**The number of ranking higher than different staff teams compared with our three approaches:**
| Approach | Staff team | Counts | Total Games | Percentage |
|-----------------|:-------------|:-------------|:-------------|:-------------|
| A Star | staff_team_basic | 15 | 15| 100% |
| | staff_team_medium | 14 |  | 93% |
| | staff_team_top | 0 |  | 0% |
| | staff_team_super | 0 |  | 0% |
| **Approximate Q learning (final submission)** | **staff_team_basic** | **14** |  **14** |**100%** |
| | **staff_team_medium** | **14** | | **100%** |
| | **staff_team_top** | **6** | | **42.8%** |
| | **staff_team_super** | **0** | | **0%** |
| A Star and Approximate Q learning | staff_team_basic | 31 | 33 | 93.9% |
| | staff_team_medium | 25 | | 75.8% |
| | staff_team_top | 3 | | 9.1% |
| | staff_team_super | 0 | | 0% |

**Position Progress Diagram** is shown below:

![Position-Progress.jpg](https://github.com/Ma-Yuyao/STEP-Written-Communications/blob/main/img/Position-Progress.jpg)

According to the data shown above, it can be seen that our final design --- **Approximate Q learning** achieves the best results. In 14 games, the probability of ranking better than staff-team-medium and staff-team-basic is 100%. The probability of ranking better than staff-team-top is 42.8%. 

Besides, as time progresses, the performance of other teams is getting better and better, which makes it increasingly difficult for us to achieve good results.

Moreover, the competition results of the current agent design are highly uncertain. In different layouts, it can reach the top 20 when performing well, but when the performance is not good, it will only be around top 60. How to improve the stability of performance is a factor that needs to be considered.

## Analysis
| Approach | Pros | Cons |
|-----------------|:-------------|----------|
| A Star Search | A Star technique is easy to implement | Considering avoiding enemies and other issues, the algorithm is not intelligent enough  |
| | Good effect in finding the shortest path to a goal    | Unexpected scenario can easily crash the agent. For example, if too much goal is given, it will cause too much calculation, and sometimes the calculation time will exceed the time limit|
| **Approximate Q learning** | The approximate Q learning algorithm is more generally applicable to different layouts. We do not need to formulate a fixed set of strategies as in the A star search algorithm. | Approximate Q learning Algorithm implementation is much more complicated. Besides, the setting of features and corresponding weights is not easy, which needs time to train  |
| | Approximate Q learning allows us to define different features to make agents fit various complex scenarios | When using Approximate Q learning, debugging is not simple: As there are many features in Approximate Q learning which affect each other. When a problem/unexpected action occurs, it is more difficult to find and fix the problem.|
A Star Search and Approximate Q learning | Approximate Q learning gives Agent the ability to handle complex environments. A Star finds the shortest path home| When the two algorithms switch, the agent sometimes shows a **conflict**, which makes some unexpected actions appear. So we have to give up the A Star algorithm and only use Approximate Q learning|


*Next chapter:[Conclusions and Reflections](https://github.com/Ma-Yuyao/STEP-Written-Communications/wiki/Conclusions-and-Reflections)*