# Details of CoinRun Environment
* Agent collects a reward of 10 when it collects the coin or otherwise a reward of 0
* Level terminates when the agent dies (caused by collision with an obstacle, which there are stationary and non-stationary obstacles in this environment), a coin is collected, or after 1000 timesteps.
* an optimal agent takes between 50-500 timesteps to [Quantifying Generalization in Reinforcement Learning](https://alphaxiv.org/abs/1812.02341).
* procedurally generated: each level is generated from a specific seed. There are 2^32 unique seeds.
* Levels: generated deterministically from seed. 
> * Levels have difficulty from 1 to 3. 
> * they uniformly sample over difficulties to generate new levels. 
> * Num. of sections in level, length and height of each section, and frequency of obstacles, etc. are conditioned on this difficulty setting. 
* agents trained in this environment exhibit substantial when trained on less than 4,000 training levels. Overfitting still occurs even when trained on 16,000 training levels. 
* In the seminal paper of this environment, the agent spawns on the far left and the coin spawns on the far right (this is later changed in other papers investigating generalization within this environment).


# Architecture
* The authors of the seminal paper compare two CNN architectures: IMPALA-CNN and Nature-CNN baseline. 

# Previous Work on Generalization
There are 2 main failure modes for agents in this environment:
1. Capability Generalization Failure:
> * Much of the work regarding generalization in CoinRun has been related to situations where an agent fails to take useful actions when it is placed in an environment that is different from its training set. 
2. [Goal Misgeneralization](https://www.alphaxiv.org/abs/2105.14111?chatId=019c64ba-cd12-7836-b2a3-b290c2720eae)
> - Authors of this paper note that this failure mode may be more dangerous than capability generalization failures "since an agent that capably pursues an incorrect goal can leverage its capabilities to visit arbitrarily bad states (Zhuang & Hadfield-Menell, 2021)".
> - Authors point out several strategies to 
3. [Leveraging weights signals - Predicting and improving generalizability in reinforcement learning](https://arxiv.org/html/2511.20234v1)
