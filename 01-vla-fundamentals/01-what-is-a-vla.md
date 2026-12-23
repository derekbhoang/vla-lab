# 01 · What is a VLA?

[Phase 1](README.md) · [Next → Observations and grounding](02-observations-and-grounding.md)

A **vision-language-action model (VLA)** is a learned model that uses visual observations and a language instruction to predict actions for an agent, such as a robot. In these notes the agent is a robot arm, and its **gripper** is the tool that holds objects.

> Put the red cube in the blue bowl.

A person can say this once. The robot has to make many decisions. At the start it may need to move left toward the cube. Once the cube is in its grasp, continuing left would take it away from the bowl.

## Three ways to answer the same request

| Role | Example output | What you can do with it |
| --- | --- | --- |
| A large language model (LLM) drafting a plan from text | “Pick up the red cube, carry it over the bowl, then release it.” | Read the intended steps. |
| A vision-language model (VLM) answering a question about the image | “The red cube is to the left of the gripper.” | Locate the target in the picture. |
| A VLA acting as the robot's policy | `[-2, 0, 0, open]` | Pass a small movement request to a compatible controller. |

For this example, the four fields mean movement in centimetres along three axes and a desired gripper setting. Negative movement on the first axis means left. We invented this format for the exercise. Real robots use different conventions.

The rows describe **roles**. A single model may support several of them. The useful question is what the receiving system can do with the output. For example, a model can output a sequence of symbols called **tokens**. If the robot system knows which movement each symbol encodes, it can turn those tokens into a command.

## Where the model's job ends

A **policy** chooses an action given the available information. A **controller** turns the requested action into signals that drive the robot. The **environment** includes the objects and surfaces the robot interacts with.

Suppose the policy requests that the fingers close. The controller may close them perfectly while the cube slips out. Three claims now have different answers.

| Question | Answer in this example |
| --- | --- |
| Did the policy request a grasp? | Yes. |
| Did the fingers close? | Yes. |
| Is the robot holding the cube? | No. |

A good way to read a robotics demo is to ask which of those claims the video or measurement actually establishes.

## Check yourself

A model outputs “pick up the red cube.” Another program finds the cube, chooses a grasp, and generates all the arm movements. Which part chose the grasp?

<details>
<summary>Reveal answer</summary>

The other program chose it. The model supplied a high-level goal. To decide whether an output counts as an executable action in a particular system, check which commands its interface accepts. A robot with a built-in pick skill can accept a higher-level command than our example arm.

</details>

## My notes

- My one-sentence definition of a VLA —
- A command the robot could execute correctly while still failing the task —

**See it in a real model.** [RT-2 · Approach overview](https://robotics-transformer2.github.io/) shows how the authors represent robot actions as tokens and combine robot demonstrations with vision-language training.
