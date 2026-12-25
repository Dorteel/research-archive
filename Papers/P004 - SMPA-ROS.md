---
id: P004
type: systems paper
status: idea
venue: null
overleaf:
manuscript_repo:
---

# SMPA-ROS

## Suggested framing

When does a persistent world model help a robot revise its actions after a new observation?

SMPA-ROS runs a Sense → Model → Plan → Act cycle in ROS 2. The system gathers observations with provenance, updates a Markdown snapshot of the world, selects an enabled action and records its outcome. This sequence gives a researcher several places to look when a decision goes wrong.

A possible paper could follow a single mistaken belief across cycles. Did the robot miss the observation, preserve a stale belief or choose poorly given an accurate model?

## One possible starting point

Move a target from left to right. Compare decisions made with the previous snapshot against decisions made from current observations alone. Record the first cycle in which the model and the action each reflect the move.

## Connections

[[Beliefs and action]] · [[P001 - Platonic Reality#What is good?|What is good?]] · [Implementation and architecture](https://github.com/Dorteel/smpa-ros)
