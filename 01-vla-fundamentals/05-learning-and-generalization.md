# 05 · Learning and generalization

[← Closed-loop control](04-closed-loop-control.md) · [Phase 1](README.md)

> **Task** — Put the red cube in the blue bowl.

You show a robot how to do this several times. Then you move the cube to a new spot.

**Can the robot still do the task?** Using what it learned to succeed in a new situation is called **generalization**.

## 1. Show the robot what to do

You use a joystick to guide the robot’s hand, called the **gripper**. As you do the task, the computer records the camera images and your commands. This recording is a **demonstration**.

Here are four moments from the recording. Cover the right column and guess the next move.

| What the camera shows | What you tell the robot to do next |
| --- | --- |
| The red cube is 2 cm to the left of the open gripper. | Move 2 cm left. |
| The cube is between the open fingers. | Close the fingers. |
| The gripper is holding the cube. | Lift it. |
| The gripper is holding the cube just above the blue bowl. | Open the fingers. |

The instruction stays the same. **The next move changes because the scene changes.**

## 2. Let the model practice

Take the first row. How does the model learn from it?

1. **Guess.** The model gets the picture and the instruction. It predicts “move 1 cm left.”
2. **Compare.** Your recorded command was “move 2 cm left.” The guess was 1 cm short.
3. **Adjust.** The training program adjusts the model slightly to help it make a better guess next time.

The program repeats these steps with many examples. This is **training**. Learning by copying the moves in demonstrations is called **behavior cloning**.

## 3. Let the robot try on its own

This time, the cube is **to the right** of the gripper. Which way should the gripper move?

**Right.** Repeating the first move from the recording would take it farther away.

The model now uses a live picture and your instruction to choose a move. Nobody gives it the answer. Using a trained model this way is called **inference**.

A new picture can help the robot correct its aim. The model can change its next move without any extra training.

## 4. What if the robot misses?

Imagine every demonstration shows the cube neatly between the fingers before they close. On its own, the robot bumps the cube and pushes it aside. The fingers close on empty space.

The robot may have had plenty of practice picking up a cube and **no practice recovering from a miss**.

To teach recovery, record examples where you open the fingers, move the gripper back over the cube, and try again. Train the model on those examples, then test whether the robot can recover on its own.

## 5. Check what the robot learned

Change one thing at a time. Keep the rest of the task the same.

| Try this | What to look for |
| --- | --- |
| Swap the positions of a red cube and a green cube. | Does the robot still reach for red? |
| Say “place” instead of “put.” | Does it still put the cube in the bowl? |
| Use a slippery red cube. | Can it hold on until it reaches the bowl? |

Suppose the robot tries the task **10 times**. It reaches the red cube 9 times, lifts it 7 times, and gets it into the bowl 4 times.

The task is complete only when the red cube ends up in the blue bowl. That gives the robot a **success rate of 4 out of 10, or 40%**.

Watch the three attempts where the robot lifted the cube but missed the goal. Did the cube slip, or did the robot let go too early?

## Check yourself

The robot moves too far left. It sees a new picture and moves a little to the right. Did the model just learn something new?

<details>
<summary>Show answer</summary>

In this example, no. It’s using what it already learned. The picture changed, so the model chose a different move. That’s inference. In our training example, the program also changes the model itself after comparing its guess with your command.

</details>

## My notes

- One move I would show the robot after a mistake is …
- One thing I would change to test the robot is …
- I would count the attempt as a success if …

<details>
<summary>Optional terms and further reading</summary>

- A **trajectory** is the full sequence of what the robot observed and did during one attempt.
- **Imitation learning** means learning from someone else’s examples. Behavior cloning is one way to do this.
- An **action chunk** is a group of moves the model predicts together. During training, it can practice predicting several recorded moves at once.
- **Distribution shift** means the situations the robot faces during use differ from those it saw during training. In Step 4, the robot practiced with the cube between its fingers but now faces a cube it has pushed aside.

Pictures and words can help a model learn what “red cube” means. Robot demonstrations can help it learn how to move the gripper to pick one up.

- [RT-2](https://robotics-transformer2.github.io/) explores how learning from images and words can help robots act.
- [OpenVLA, Sections 3.2 and 5.1](https://arxiv.org/html/2406.09246v3) describes training and robot tests.
- [Ross, Gordon, and Bagnell (2011)](https://proceedings.mlr.press/v15/ross11a.html) explain how a robot’s own mistakes can lead it into unfamiliar situations.

</details>

[Return to the Phase 1 exercise](README.md#check-your-understanding)
