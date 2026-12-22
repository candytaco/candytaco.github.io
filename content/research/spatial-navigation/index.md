---
title: "Spatial Navigation"
date: 2026-09-15
summary: "Mapping the human cortical network that mediates naturalistic navigation in dynamic environments, and asking how it learns, how it varies across people, and how it changes with aging"
weight: 1
---

Spatial navigation is among the most fundamental of everyday behaviors, and one of the most demanding.
To move through the world we must know where we are, decide where we are going, and continuously work out how to get there while the world changes around us.
My research program aims to explain how the human brain accomplishes this.

## Driving in the scanner

Most of what is known about the neural basis of human navigation comes from experiments in which participants view static images or passively watch movement through simple environments.
Real navigation is neither static nor passive.
To study it as it occurs, I built the most complex and naturalistic fMRI experiment to date: participants drive through a large virtual city with dynamic traffic while their brain activity is recorded with functional MRI.
I built every component of this experiment: the virtual city in Unreal Engine, custom MRI-compatible driving peripherals, and the software that records all participant behavior and world events and reconstructs them offline to extract tens of thousands of navigation-related features.

## A map of the cortical navigation network

Using these data, I fit high-dimensional voxelwise encoding models spanning 38 feature spaces and 28,134 features with banded ridge regression, and developed new methods for interpreting the resulting models.
This approach identified eleven functionally distinct cortical regions that support active navigation: five in prefrontal cortex, three in parietal cortex, and three previously known visual regions.
Several of the parietal and prefrontal regions had not previously been characterized.
Each region represents a unique combination of navigation-related information, and the regions are organized along broad cortical gradients that distribute representations across regions rather than in discrete modules.
This work provides the first quantitative map of the cortical network that mediates naturalistic navigation ([Zhang, Meschke & Gallant, 2026](/publications/cortical-network-naturalistic-navigation/), *Nature Neuroscience*).
The data are [publicly available](https://doi.org/10.12751/g-node.t12nqr) on GIN.

Because these regions are tuned for complex, high-dimensional combinations of features, their functional properties are hard to describe in words.
Together with Cheol Jun Cho, I used a variational autoencoder to reconstruct the dynamic visual experience predicted to maximally drive each region.
These preferred visual experiences show that the navigation regions are most engaged during dynamic interactions with the world, suggesting that closed-loop action is crucial for fully characterizing them, and they generate concrete, data-driven hypotheses for future experiments ([Zhang\*, Cho\* & Gallant, 2026](/publications/preferred-visual-experiences-navigation/)).

Together, these studies reveal that the functional substrates of human navigation are distributed, flexible, and active.

## Where this work is going

The map establishes the anatomy of the system.
The next step of my research program asks how this network produces behavior, how it changes as the world changes, and how it differs across people.

- **Navigation among other agents.**
  When navigating through the world, we constantly observe and track other agents in our vicinity, and incorporate their possible actions into our plans.
  How does the human brain represent other agents?
  I am currently recording brain activity from participants navigating in dense multi-agent scenarios to address question.
  This direction also continues in my work on [human-AI interactions](/research/human-ai-interactions/).
- **Navigation in novel and changing environments.**
  Humans are experts at navigating novel environments and responding to changes in them, yet these situations remain challenging for autonomous systems.
  How does the human brain learn new environments and responds to novel scenarios?
  I will be recording brain activity to participants learning a new environment, and navigating changing environments.
- **Individual differences and aging.**
  Navigational ability varies widely across healthy adults, behavioral changes in spatial cognition accompany healthy aging, and deficits in spatial cognition often precede clinical diagnosis of neurodegenerative diseases such as Alzheimer's disease.
  The current map was recovered from expert navigators.
  How do the functional map related to individual behavioral differences?
  I will be mapping this network in participants with different navigation skills and who use different strategies to navigate.
