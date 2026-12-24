# 03 · Reading OpenVLA

[← Trace one prediction](02-trace-one-prediction.md) · [Phase 2](README.md)

**Where does OpenVLA decide how to move?** Follow the arrows into and out of **Llama 2 7B**. The backbone combines vision and language, then predicts the action tokens. The **Action De-Tokenizer** turns those predictions into numbers the robot can use.

## Find the five steps in Figure 2

![OpenVLA architecture. The image passes through DINOv2, SigLIP and a projector. The instruction passes through a tokenizer. Both paths feed Llama 2, whose action tokens are decoded into one seven-dimensional action.](https://arxiv.org/html/2406.09246v3/openvla_model.png)

*Figure 2 from Kim et al., [OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/pdf/2406.09246#page=4) (2024).*

The paper numbers three main **components**. The [previous lesson](02-trace-one-prediction.md) follows five **steps**. Start at the two inputs on the left and trace each path upward.

| Step | Where to look | What happens |
| --- | --- | --- |
| 1 · Encode the image | ① DINOv2 and SigLIP | Both encoders process the same image in parallel. OpenVLA joins their feature vectors for each image patch. |
| 2 · Project the visual features | ② MLP Projector | A small neural network maps each joined vector to a visual embedding with the input size Llama 2 expects. |
| 3 · Encode the instruction | Llama Tokenizer | The instruction “Put eggplant in bowl” fills the task prompt. The tokenizer assigns an ID to each piece of the prompt. Llama’s embedding layer turns those IDs into vectors. |
| 4 · Combine the inputs | ③ Llama 2 7B | The backbone processes the visual and text embeddings together. It can now relate “eggplant” and “bowl” to their locations in the image. |
| 5 · Predict an action | Purple blocks above Llama 2 | The same backbone predicts action tokens one at a time, each representing one part of the command. |

Notice where the arrows meet. DINOv2 and SigLIP both see the image. Their features join **before projection**. The instruction follows a separate path until **vision and language meet in Llama 2**.

## Read the seven numbers

The figure groups **one action** into three parts. The purple blocks are illustrative. For the action shown, the model predicts seven tokens, one per value.

| Figure label | Values | What they control |
| --- | --- | --- |
| Δx | 3 | Movement along x, y and z |
| Δθ | 3 | Changes in roll, pitch and yaw |
| ΔGrip | 1 | Gripper opening or closing |

As described in [Section 3.2](https://arxiv.org/html/2406.09246v3#S3.SS2), OpenVLA divides the range of each action dimension into 256 intervals called **bins**. A predicted token identifies a bin. The action de-tokenizer converts it to a number, and the [OpenVLA software](https://huggingface.co/openvla/openvla-7b) restores the scale using statistics for the robot’s dataset.

Recall the toy arm’s command `[2, 0, 0, open]`. In the same coordinate frame and units, the seven-field equivalent would be `[2, 0, 0, 0, 0, 0, open]`. The three extra zeros keep the gripper’s orientation unchanged. This example spells out the command after decoding.

## Close the loop

The figure ends at the robot. The controller executes the command, and the camera captures the result. If the gripper stops short of the blue cup, the next image shows the remaining gap. Trace that image back through ① to start the next prediction.

## Check yourself

A reader points to the three purple blocks and says, “OpenVLA predicts three moves, and the de-tokenizer decides which one to execute.” How would you use the figure to correct both claims?

<details>
<summary>Reveal answer</summary>

Follow the arrows from Llama 2 through the de-tokenizer to the single bracket on the right. Llama 2 predicts the tokens for **one action**. The de-tokenizer converts them into values for translation, rotation and grip. All three groups belong to the same command.

</details>

## My notes

- I can tell the projector only receives visual information because —
- If I drew the feedback loop on Figure 2, I would connect —
