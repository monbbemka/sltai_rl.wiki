## Project scope

The planned scope of this project encompasses the following:

* Implementation of a Vanilla DQN and training on the FirecastRL Wildfire Suppression Environment

## Experiments

Possible further experiments for comparison against Vanilla DQN include:

* Implementation of Double DQN
* Domain Randomization (train agent on certain domain conditions and then change them during inference -> behaves like transfer learning?)
* Feature Ablation (test various CellObservationWrappers to gauge which features are most influencial during training)
* Reward Function shaping (using CustomRewardWrapper)

## Evaluation techniques

How to evaluate DQNs and compare two distinct architectures:

* Plot learning curves over steps
* Plot cumulative reward over episodes
* Compare win rates
* Look online for leaderboards on our environment, compare them to the ones published in their paper

## General thoughts

* Remember to randomize spawning positions of helicopter and fire so that agent does not memorize a fixed path