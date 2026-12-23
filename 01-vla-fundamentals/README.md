# Phase 1 · VLA fundamentals

**What does a vision-language-action model do?** It uses what a robot sees and what someone asks it to do to predict a robot action or a short sequence of actions. Some models also use measurements from the robot itself.

Imagine a robot arm above a table. A red cube sits on the left, a green cube on the right, and a blue bowl behind them. The gripper is open, halfway between the cubes.

> Put the red cube in the blue bowl.

**Which way should the gripper move first?** Now swap the cubes. The words stayed the same, but the useful movement changed. That's the question behind these notes.

## Reading order

| Note | Question to answer in your own words |
| --- | --- |
| [01 · What is a VLA?](01-what-is-a-vla.md) | What does an action prediction add to a description or a plan? |
| [02 · Observations and grounding](02-observations-and-grounding.md) | How does “the red cube” pick out something in this scene? |
| [03 · Policies and actions](03-policies-and-actions.md) | How can one instruction lead to many different commands? |
| [04 · Closed-loop control](04-closed-loop-control.md) | What changes if the gripper misses? |
| [05 · Learning and generalization](05-learning-and-generalization.md) | How can a policy imitate a demonstration and still fail on its own? |

Each note has a question with a hidden answer and space for your own example. Try answering before you expand the explanation.

## Check your understanding

Switch tasks. A robot sees two drawers, one above the other. Someone says, **“Open the bottom drawer.”** The gripper is already around the lower handle.

- [ ] Name one thing the camera shows and one fact it might hide.
- [ ] Describe a useful next command and the observation you would expect afterward.
- [ ] Explain what should change if the gripper slips off the handle.
- [ ] Give a test that distinguishes following “bottom” from always choosing the nearest handle.

<details>
<summary>Compare your reasoning</summary>

The camera can show the gripper around the lower handle while hiding whether the fingers have a firm grip. With a good grasp, a short outward pull should move the drawer front away from the cabinet. If the gripper moves but the drawer stays shut, check the grasp before pulling farther.

To test the word “bottom,” reset to the same starting pose near the lower drawer before each trial. Alternate “top” and “bottom.” Record which handle the robot approaches. A robot that always picks the nearest handle will fail the “top” trials.

</details>

## Moving to Phase 2

Sketch what goes **into** the policy, what comes **out**, and where the next observation comes from. Phase 2 opens up the policy and asks how its components connect. The details of image encoding, action formats, and training each have their own phase.
