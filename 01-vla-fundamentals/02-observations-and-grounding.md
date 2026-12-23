# 02 · Observations and grounding

[← What is a VLA?](01-what-is-a-vla.md) · [Phase 1](README.md) · [Next → Policies and actions](03-policies-and-actions.md)

> Put the red cube in the blue bowl.

The instruction names a target, a destination, and a relationship. **Grounding** means connecting those words to the particular scene and to behavior that would satisfy the request.

| Words | What the robot must distinguish |
| --- | --- |
| “the red cube” | Which object to move, even when the green cube is closer |
| “the blue bowl” | Where to take the selected cube |
| “in” | The cube resting inside the bowl, as opposed to beside it or held above it |

These are questions we can ask about the behavior. A VLA can learn to act without first producing a written answer or drawing a box around each object.

## What information is available?

A robot's **observation** is the information its sensors provide at a particular moment. The **world state** includes everything physically relevant, including facts the sensors may miss.

| Information | Example | What might still be unclear? |
| --- | --- | --- |
| Vision | A camera view shows the fingers around the cube. | Is the cube touching both fingers? |
| Proprioception | The robot measures its joint angles and gripper opening. | Is the cube about to slip? |
| Recent history, if available | Two frames show the gripper rising and the cube staying on the table. | Did the fingers miss or did the cube slip out? |

**Proprioception** is the robot's sense of its own body. Some VLAs use it directly. Others receive just an image and text. The instruction supplies the goal, while the sensors provide evidence about the current situation.

When different physical situations look identical to the robot, it has **partial observability**. A single view of the gripper blocking the cube could be consistent with either a successful grasp or an empty one. A second camera angle or a later frame may resolve the ambiguity.

## Change one thing at a time

Assume the gripper starts in the middle with room to move either way. Predict which side it should approach.

| Trial | Left object | Right object | Instruction | Expected target side |
| --- | --- | --- | --- | --- |
| A | Red cube | Green cube | Pick up the red cube. | Left |
| B | Red cube | Green cube | Pick up the green cube. | Right |
| C | Green cube | Red cube | Pick up the red cube. | Right |

Compare **A with B** to test whether the words affect behavior. Compare **A with C** to test whether the robot follows the target when it moves. A single successful trial in A fits several strategies, including “always go left.”

## Check yourself

A robot gets A and C right but fails B by picking up the red cube. Give one simple rule that explains all three results. How would you test it again?

<details>
<summary>Reveal answer</summary>

“Always pick red” fits every result. Try the layout from C and ask for green. The rule predicts a reach to the right, while the instruction calls for the left. Repeat across several layouts before drawing a strong conclusion.

</details>

## My notes

- A hidden fact that would change the next action —
- Two instructions I could test on exactly the same scene —

**Try the paper.** In [OpenVLA, Appendix B.1.1](https://arxiv.org/html/2406.09246v3), find the paired trials involving an eggplant and a red bottle. Identify what the researchers held fixed.
