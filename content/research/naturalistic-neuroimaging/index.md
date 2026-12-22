---
title: "Naturalistic Neuroimaging Methods"
date: 2026-09-15
summary: "Building the experimental platform and modeling tools for closed-loop neuroimaging experiments that engage the full perception-cognition-action loop"
weight: 2
---

In the real world, we simultaneously perceive the environment, make decisions based on these perceptual inputs, and act upon these decisions.
These actions then change our perceptual inputs and require new decisions and actions, creating a continuous perception-cognition-action loop.
The brain is a nonlinear system that behaves differently under constrained laboratory conditions than it does in the real world, so classical experimental paradigms that tightly control the stimulus and task are unlikely to provide a full description of how the brain operates in the real world.
Indeed, even in passive perceptual tasks, attention causes visual semantic tuning to shift towards the attentional target across the cortex ([Çukur et al., 2013](https://www.nature.com/articles/nn.3381)), and I have shown that visual semantic tuning shifts substantially between active navigation and passive movie watching, and that these shifts differ across functional networks ([Zhang & Gallant, 2026](/publications/visual-semantic-tuning-shifts-between-tasks/)).
The brain reconfigures its functional networks to match task demands, and studying the full perception-cognition-action loop therefore requires tasks that resemble real-world situations.

Naturalistic neuroimaging experiments face a two-fold challenge.
First, most experimental software packages are poorly suited to implementing complex experiments.
Second, data from naturalistic tasks are heavily correlated across many cognitive domains and are difficult to analyze with traditional fMRI analysis methods.
To tackle the first problem, I build experiment infrastructure from the ground up to support more complex experiments.
To tackle the second problem, I develop new methods for analyzing and interpreting high-dimensional models.

## An interactive experimental platform

To enable complex tasks in dynamic environments, I built a naturalistic neuroimaging platform around modern game engines.
Rather than presenting stimuli whose features and conditions are predetermined, the platform immerses participants in virtual worlds that respond to their actions.
I also build custom MRI peripherals that offer participants many more degrees of freedom for action than standard MRI peripherals such as button boxes and joysticks.
The software leverages the replication system in game engines to capture all experiment events and the state of the _entire_ world as it evolves, integrates with eyetracking and behavioral recording, and reconstructs the experiment offline in high fidelity to extract tens of thousands of features across multiple cognitive domains for analysis.
This paradigm forms the basis of my navigation experiments, and can be applied to many other games and game engines.

The core infrastructure is released as [It's Complicated](/software/its-complicated/), a library and guide for architecting interactive fMRI experiments in Unreal Engine.
[SharpEyes](/software/sharpeyes/) provides the companion eyetracking tools needed to build gaze-centered features from stimulus video.

The platform has also formed the basis of collaborations beyond my own experiments.
I worked with Won Mok Shim's group at Sungkyunkwan University to implement experiments based in Minecraft that probe planning and plan execution, foraging, and social interactions.
With Alane Suhr's group in Electrical Engineering and Computer Sciences at UC Berkeley, we used the recording infrastructure to link spoken dialog to player actions and world events, producing a corpus of collaborative dialog grounded in actions ([Tomlin et al., 2025](https://doi.org/10.48550/arXiv.2512.03381)).

## High-dimensional modeling and interpretation

Interactive experiments produce data that classical analyses were not designed for: thousands of continuously varying, correlated features and no repeated trials.
I fit high-dimensional voxelwise encoding models to these data, but the dimensionality of these models makes them difficult to interpret intuitively.
As part of my navigation experiment, I demonstrated the first use of banded ridge regression with large numbers of feature spaces that encompass tens of thousands of features, and developed methods for interpreting the resulting models, such as tuning bias profiles and a bootstrapped clustering method based on model connectivity that identifies functional regions ([Zhang, Meschke & Gallant, 2026](/publications/cortical-network-naturalistic-navigation/)).
Current work is bridging these encoding model results in naturalistic data with classical hypothesis-testing results from controlled experiments to further improve interpretability.
