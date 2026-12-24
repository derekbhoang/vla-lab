# 01 · Components and connections

[← Phase 2](README.md) · [Next → Trace one prediction](02-trace-one-prediction.md)

**Where do the words “blue cup” meet the image of the cups?** In the architecture below, the vision encoder processes the image and the language pathway processes the instruction. The **multimodal backbone** brings them together so the requested color can influence which way the gripper moves.

## Follow the arrows

The arrows show what each component passes on. Some models combine several jobs in one module. For example, [OpenVLA (Figure 2)](https://arxiv.org/pdf/2406.09246) uses its language model to predict action tokens.

```mermaid
flowchart TD
    I["Camera image"] --> V
    L["Language instruction"] --> T
    S["Robot state (optional)"] -.-> E
    subgraph M["VLA model"]
        V["Vision encoder"] -->|Visual features| P["Projector"]
        P -->|Visual embeddings| B["Multimodal backbone"]
        T["Tokenizer and embedding layer"] -->|Text embeddings| B
        E["State encoder"] -.->|State embedding| B
        B -->|Combined features| A["Action prediction"]
    end
    A -->|Action tokens or values| D["Action decoding and scaling"]
    D -->|Robot command| C["Robot controller"]
```

An **embedding** is a list of numbers that represents something the model processes, such as an image patch or a piece of text. The dashed path shows one way to include robot measurements.

## Inside the model

| Component | What it receives | What it does | What it passes on |
| --- | --- | --- | --- |
| Vision encoder | Camera image | Extracts patterns such as color, shape, and spatial layout. | Visual features for the projector |
| Projector | Visual features | Maps each feature vector into the format the backbone expects. | Visual embeddings for the backbone |
| Tokenizer and embedding layer | Instruction | Splits text into pieces called tokens and looks up a vector for each one. | Text embeddings for the backbone |
| State encoder, if used | Measurements such as joint angles or gripper width | Represents the robot’s current configuration as numbers the backbone can use. | State embedding for the backbone |
| Multimodal backbone | Embeddings from the input pathways | Relates the instruction to the scene and available robot state. | Combined features for action prediction |
| Action prediction | Combined features | Predicts one action or a short sequence of actions. | Action tokens or numerical values for decoding |

**Projection** makes visual features compatible with the backbone. **Fusion** happens when the backbone uses information from different inputs together. If you change “blue” to “red” while keeping the image fixed, the projected visual embeddings stay the same. The combined features can change.

## From prediction to movement

Suppose the blue cup sits to the right of the open gripper.

1. **Action decoding and scaling** convert action tokens into numerical values when needed and restore the units the controller expects. For the [Phase 1 toy arm](../01-vla-fundamentals/03-policies-and-actions.md), `[2, 0, 0, open]` requests a 2 cm move to the right with the fingers open.
2. **The controller** uses the command and measured robot state to drive the motors. It can use joint measurements even when the VLA receives only an image and text.
3. **The sensors** capture what actually happened. If the gripper moved only 1 cm, the next image can reveal the remaining gap. That new observation closes the feedback loop.

## Check yourself

The instruction stays “Pick up the blue cup,” but someone swaps the red and blue cups. Which inputs to the backbone change? Could the predicted movement reverse?

<details>
<summary>Reveal answer</summary>

The new image changes the visual embeddings. The text embeddings stay the same. If the arm and gripper stayed still, their state embedding also stays the same. The backbone can now relate “blue cup” to the left side of the scene, so the model could predict a move to the left.

</details>

## My notes

- In my own words, the projector and backbone have different jobs because —
- A measurement the controller could use to check a movement is —
