# Our Research
We're interested in exploring ways to create generalizable agents in CoinRun. 

Research question: 
1. How can we improve agent generalization through ways other than training the agent on a substantial number of levels?

# Our motivation:

The authors of [Quantifying Generalization](https://www.alphaxiv.org/abs/1812.02341?chatId=019c64eb-c99a-77e8-baad-c33befaea2b9) saw significant generalization at up to 4000 levels. 

// TODO: estimate the time/compute it would require to reproduce the experiments in [Quantifying Generalization](https://www.alphaxiv.org/abs/1812.02341?chatId=019c64eb-c99a-77e8-baad-c33befaea2b9)

Why is this important? Maybe it could offer a new way to create generalizable agents without having to spend so much compute on training on entire levels. --> but then we would have to explore how much compute our methods used. 

This work will serve as an example of comparing performance between training an agent on many different procedurally generated levels and training on fewer data-augmented levels. 

# Our Architecture
We will use a CNN and PPO. We will do both online and offline RL training.  

For offline training, we will use the following trajectory 

# Experiments 

