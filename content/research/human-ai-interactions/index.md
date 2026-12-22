---
title: "Human-AI Interactions"
date: 2026-09-15
summary: "How humans interact with embodied AI agents in spatial environments"
weight: 4
---

AI systems are increasingly deployed in the physical world as embodied agents.
Autonomous vehicles already share the road with human drivers as co-equal agents.
Both humans and machines must continuously adjust their actions to account for the behavior of the other.
This opens a new frontier for cognitive neuroscience.
How do humans understand and predict other agents, and how should we build AI agents that humans find intuitive to interact with?
The brain systems that mediate these interactions hold the key to both questions.

## Brain-AI alignment during driving

Driving is an ideal domain in which to study this problem.
In an ongoing collaboration with Claire Tomlin's group in Electrical Engineering and Computer Sciences at UC Berkeley, supported by the Office of Naval Research, we tackle both questions simulaneously.
AI algorithms provide testable hypotheses for how the brain implements dynamic control, and brain data provides a metric for how well an AI system's internal representations match those of the humans it must interact with.

We developed a paradigm that evaluates the internal computations of AI models against human brain data for alignment, and compared control-theoretic models of human driving and end-to-end driving neural networks against cortical activity recorded during active navigation.
Brain data can disambiguate between behaviorally identical human driver models: a forward-predictive driver model is much better aligned with the brain than purely dynamical models, suggesting that the human brain implements forward-predictive control to account for other agents on the road ([Strong et al., 2024](https://proceedings.mlr.press/v242/strong24b/strong24b.pdf)).
In parallel, we found that while the perceptual input and action output modules of end-to-end driving networks match the representations in visual and motor cortex relatively well, the internal modules that transform inputs to outputs explain much less variance in the brain.
Neural networks may perceive the world and act similarly to human drivers, but they may use different algorithms to arrive at those actions (Neuroscience of the Everyday World conference, 2026).
Together, these studies establish a general framework for evaluating brain-AI alignment in interactive behavior.

## Interactive experiments with AI agents

The current framework compares an AI agent's representations against human brain data to the scane scenarios.
The next step of this work puts AI and humans navigators in the same world.
In a new pilot experiment, humans navigate through a world with AI agents controlled by parameterically variable control algorithms, and we will model the brain activity recorded in this scenario.
