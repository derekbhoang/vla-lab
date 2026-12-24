# 02 · Trace one prediction

[← Components and connections](01-components-and-connections.md) · [Phase 2](README.md) · [Next → Reading OpenVLA](03-reading-openvla.md)

**Why move right when the instruction never says “right”?** The words tell the model which cup to pick up. The image shows where that cup is relative to the gripper. Let’s follow both inputs through one decision.

## Freeze the scene

> Pick up the blue cup.

The open gripper sits between two cups. It’s already at the right height and depth for a grasp, so it only needs to move sideways to line up with a cup.

| Red cup | Open gripper | Blue cup |
| :---: | :---: | :---: |
| x = 3 cm | x = 5 cm | x = 7 cm |

We’ll use the [Phase 1 toy arm](../01-vla-fundamentals/03-policies-and-actions.md), where positive x points right. The coordinates let us check the prediction. The model receives only the camera image and the instruction.

## Follow one decision

At step $t$, the policy $\hat{a}_t = \pi_\theta(o_t, \ell)$ takes the image $o_t$ and instruction $\ell$ and predicts one action $\hat{a}_t$.

| Step | What happens in this scene | Output |
| --- | --- | --- |
| 1 · Encode the image | The **vision encoder** turns pixels into features that capture the cups’ colors and their positions relative to the open gripper. | Visual features |
| 2 · Project the visual features | The **projector** maps each feature vector from step 1 into the format and size the backbone expects. | Visual embeddings |
| 3 · Encode the instruction | The **tokenizer** splits “Pick up the blue cup” into tokens. The **embedding layer** looks up a vector for each token. | Text embeddings |
| 4 · Combine the inputs | The **multimodal backbone** uses the embeddings from steps 2 and 3 to relate “blue cup” to the cup on the gripper’s right. | Combined features |
| 5 · Predict an action | The model uses the combined features to predict a move to the right with the fingers open. Closing now would grasp empty space. | Action values |

Steps 1 and 2 process the image. Step 3 processes the instruction independently. The two paths meet at **step 4**, where the word “blue” first helps the model select a cup.

## Read the output

Suppose the model predicts `[0.5, 0, 0, 1]`. For this example, we multiply each movement value by 4 cm, and the gripper code `1` means open.

| Field | Model output | After decoding and scaling |
| --- | --- | --- |
| Change in x | `0.5` | 0.5 × 4 cm = 2 cm right |
| Change in y and z | `0, 0` | Stay at the same depth and height |
| Gripper setting | `1` | Keep the fingers open |

The controller receives **`[2, 0, 0, open]`**. That matches the gap of 7 − 5 = 2 cm to the right. The controller drives the motors to move the open gripper into position. Closing and lifting would take further decisions.

## Check what actually moved

Suppose the gripper moves only **1 cm**. It reaches x = 6 cm, leaving a 1 cm gap to the blue cup.

The next camera image becomes $o_{t+1}$. The instruction stays the same. With the smaller gap now visible, the policy could request `[1, 0, 0, open]`. That correction is a **new prediction**. Repeating the original 2 cm move from x = 6 cm would overshoot the cup.

## Check yourself

Return to the original scene at x = 5 cm. Keep the image fixed and change the instruction to “Pick up the red cup.” What stays the same at steps 1 and 2? At which step can the new instruction first affect cup selection? What command would line up the gripper, and what would its first value be before scaling?

<details>
<summary>Reveal answer</summary>

The encoder extracts the same visual features, so the projector produces the same visual embeddings. The text embeddings change at step 3. At step 4, the backbone can now match “red cup” to the cup on the left. The required change is 3 − 5 = −2 cm. The command is `[-2, 0, 0, open]`, and the first value before scaling would be −2 ÷ 4 = `-0.5`.

</details>

## My notes

- The projector needs the vision encoder’s output because —
- The word “blue” affects the direction of movement because —
- To tell whether the gripper reached the cup, I would check —
