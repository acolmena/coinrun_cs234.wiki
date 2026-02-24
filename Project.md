# Our Research
We're interested in exploring ways to create generalizable agents in CoinRun. 

Research question: 
1. How can we improve agent generalization through ways other than training the agent on a substantial number of levels?

# Our motivation:
The authors of [Quantifying Generalization](https://www.alphaxiv.org/abs/1812.02341?chatId=019c64eb-c99a-77e8-baad-c33befaea2b9) saw significant generalization at up to **4000 levels**. 

// TODO: estimate the time/compute it would require to reproduce the experiments in [Quantifying Generalization](https://www.alphaxiv.org/abs/1812.02341?chatId=019c64eb-c99a-77e8-baad-c33befaea2b9)

Why is this important? This work will serve as an example of comparing performance between training an agent on many different procedurally generated levels and training on fewer data-augmented levels. Data collection is expensive so having a way to use available data effectively is essential. 


# Our Architecture
We will use a CNN and PPO. We will do both online and offline RL training.  

For offline training, we will use the following trajectory [data from HuggingFace](https://huggingface.co/datasets/EpicPinkPenguin/procgen/viewer/coinrun)

# Experiments 
Using behavior cloning and offline training
1) Shift type ablation:
* Clean-only PPO (baseline)
* Mixture training: Gaussian noise only
* Mixture training: Cutout only
* Mixture training: Noise + Cutout

2) Shift ratio ablation: 

Keep shift type and severity fixed, vary the proportion of **shifted** samples in training batches. This would be one ablation PER shift type. 
* 0% of samples shifted (clean-only)
* 25% shifted
* 50% shifted
* 75% shifted 

3) Online training: the difference between this and behavior cloning is where the data comes from and how the model updates. The behavior cloning setting is a supervised learning setting and the data comes from a dataset of trajectories. In the online setting, we generate the data we train on as we interact with the environment. 

X) Reach: 
Inspired by this paper: [Reinforcement Learning from LLM Feedback to Counteract Goal Misgeneralization](https://www.alphaxiv.org/abs/2401.07181)

There are two main failure modes we found for CoinRun agents: (1) capability generalization failure and (2) [goal misgeneralization](https://www.alphaxiv.org/abs/2105.14111?chatId=019c64ba-cd12-7836-b2a3-b290c2720eae). 

As we perform our ablations maybe we can use this method to detect whether our experiments are improving the first, second, or both generalization categories. 

I personally wonder if compressing the image and feeding that will work for this method (as a way to save up on tokens). 

* (Reach) Save best agent and watch it play!

