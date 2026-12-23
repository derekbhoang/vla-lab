# 04 · Closed-loop control

[← Policies and actions](03-policies-and-actions.md) · [Phase 1](README.md) · [Next → Learning and generalization](05-learning-and-generalization.md)

> The gripper closes and rises. The red cube is still on the table.

The most useful observation in this task may be the one **after** the robot acts. If the next decision uses that observation, the robot has a chance to recover.

## Follow the feedback loop

```mermaid
flowchart TD
    I["Instruction"] --> P["VLA policy"]
    O["Camera and robot observations"] --> P
    P -->|Predicted action| C["Robot controller"]
    C -->|Movement| W["Robot and surroundings"]
    W -->|New measurements| O
```

At the policy level, **open-loop** execution follows previously chosen commands without using fresh observations to revise them. **Closed-loop** execution uses feedback to decide what comes next. A controller can still be using its own motor feedback while the policy runs a short sequence open-loop.

## Trace one attempt

An **episode** is one attempt at a task. Running a policy through an episode produces a **rollout**, the sequence of observations and actions that actually occurred. Each row here summarizes a stage that could take many decisions.

| What the robot observes | What the policy could request | What to look for next |
| --- | --- | --- |
| The red cube is left of the open gripper. | Approach the red cube. | Are the fingers aligned with the cube? |
| The fingers are on either side of the cube. | Close the gripper. | Does the opening look consistent with holding the cube? |
| The fingers appear to hold the cube. | Lift slightly. | Does the cube rise with the gripper? |
| The cube rises with the gripper. | Carry it above the blue bowl. | Is it still held and clear of the rim? |
| The cube is above the bowl opening. | Open the fingers. | Does the cube settle inside the bowl? |

For this exercise, **success** means the released red cube rests inside the blue bowl. Reaching the bowl with an empty gripper fails that test.

## Rewind to the lift

Imagine two otherwise identical attempts. The policy has just requested a lift with the fingers closed.

| New evidence | Sensible next decision |
| --- | --- |
| The cube rises with the gripper. | Continue toward the bowl. |
| The gripper rises alone. The cube is visible on the table. | Reopen, locate the cube again, and realign for another attempt. |
| The arm blocks the camera and the grasp is uncertain. | Use another view or a gripper measurement if available. |

Feedback makes a correction possible. The policy still needs to recognize the situation and know a useful response. Its learned parameters can stay fixed throughout the attempt.

## Check yourself

A policy predicts eight commands, executes three, takes a new image, and then predicts another eight. When can the new image first affect the policy's commands? What happens to the remaining five in this example?

<details>
<summary>Reveal answer</summary>

The new image can affect the fourth executed command. The policy ran the first three open-loop, then used feedback to replace the unused five with a new prediction. A longer interval between observations gives a slip more time to go unnoticed.

</details>

## My notes

- One observation that would make me change the next command —
- How I would tell the difference between an attempted grasp and a successful one —

**See the timing in practice.** In the [π₀ experiments, Appendix D](https://arxiv.org/pdf/2410.24164#page=16), the policy predicted 50 actions at a time. On the 20 Hz robots, the system executed 16 of them in 0.8 seconds before requesting another prediction.
