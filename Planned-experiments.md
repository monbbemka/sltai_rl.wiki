## Project scope

The planned scope of this project encompasses the following:

* Implementation of a Vanilla DQN and training on the FirecastRL Wildfire Suppression Environment

## Experiments

Possible further experiments for comparison against Vanilla DQN include:

* Implementation of Double DQN
    * Since Vanilla DQNs tend to overestimate predicted Q-values, a Double DQN should exhibit less of this behavior
* MLP v.s. CNN with 2D-convolution
    * Contrary to MLPs, CNNs preserve spatial relationships and might thus perform better during tasks such as wildfire suppression
* Comparison to rule-based agent
* Domain Randomization
    * Use varying domain conditions during training to gauge how agent reacts to unknown conditions during inference
* Zero-Shot Generalization
    * Train agent on certain domain conditions and then change them during inference -> behaves similar to transfer learning?
    * Could possibly be compared to Domain Randomization
* Feature Ablation
    * Test various CellObservationWrappers to gauge which features are most influential during training
* Reward Function shaping
    * Using CustomRewardWrapper

## Evaluation techniques

How to evaluate DQNs and compare two distinct architectures:

* Plot learning curves over steps
* Plot cumulative reward over episodes
* Compare win rates
* Look online for leaderboards on our environment, compare them to the ones published in their paper

## General thoughts

* Remember to randomize spawning positions of helicopter and fire so that agent does not memorize a fixed path