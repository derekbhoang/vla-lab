# 03 · Policies and actions

[← Observations and grounding](02-observations-and-grounding.md) · [Phase 1](README.md) · [Next → Closed-loop control](04-closed-loop-control.md)

**Why can the same words produce “close” at one moment and “open” at another?** The policy uses both the instruction and the current observation. Closing makes sense around the cube on the table. Opening makes sense once the robot holds it over the bowl.

## Read a policy equation

A simplified policy that predicts one action at a time can be written as

$$
\hat{a}_t = \pi_\theta(o_t, \ell)
$$

Read this as “use the learned policy to predict an action from the observation and instruction.”

| Symbol | Meaning | In our example |
| --- | --- | --- |
| $t$ | Decision step | The moment just before a grasp |
| $o_t$ | Current observation | The open fingers straddle the cube. |
| $\ell$ | Language instruction | “Put the red cube in the blue bowl.” |
| $\pi_\theta$ | Policy with learned parameters $\theta$ | The trained model making the decision |
| $\hat{a}_t$ | Predicted action | Request that the gripper close. |

The hat marks a prediction. Some policies use a history of observations or predict a distribution over several plausible actions. For example, two paths around an obstacle might both work.

## What does a command mean?

The **action space** specifies the commands available to the policy. For our toy arm, the **end effector** is the gripper at the end of the arm. Its command has four fields.

`[change in x, change in y, change in z, desired gripper setting]`

Movements are in centimetres relative to the current position, using fixed table axes. Positive x points right, positive y points toward the back of the table, and positive z points up.

| Command | Interpretation |
| --- | --- |
| `[-2, 0, 0, open]` | Move 2 cm left with the fingers open. |
| `[0, 0, 0, closed]` | Close the fingers without requesting arm movement. |
| `[0, 0, 3, closed]` | Raise the gripper 3 cm while keeping the fingers closed. |

The last command can raise an empty gripper. A request to move says nothing certain about what moved with it.

**Embodiment** refers to the robot's physical form and capabilities. A suction tool has no fingers to close. Its action space might include turning suction on or off. Even for two similar arms, a number only has meaning once you know the units, coordinate frame, and whether it specifies a change or a target.

## One action or several?

A policy can predict a single command or an **action chunk**, a sequence of commands for upcoming steps. Predicting four commands together and executing only the first two before looking again is a valid way to use a chunk.

Two real examples show why the four fields above are just a teaching aid.

- [Original OpenVLA model card](https://huggingface.co/openvla/openvla-7b) describes seven values covering translation, rotation, and gripper control. They need scaling for the target setup.
- [Original π₀ paper, Section IV and Appendix D](https://arxiv.org/pdf/2410.24164) describes using images, language, and joint angles to predict a chunk of continuous actions. The authors execute part of each chunk before predicting again.

## Check yourself

The gripper starts at x = 5 cm. It receives `[-2, 0, 0, open]` twice. Assuming perfect execution, where does it finish? What if the first field meant an absolute target?

<details>
<summary>Reveal answer</summary>

With relative changes, x goes from 5 to 3 to 1 cm. With an absolute target, both commands request x = −2 cm. The same numbers produce different movements under different conventions.

</details>

## My notes

- In my own words, the policy equation says —
- A different robot and one command it could accept —
