# Phase 3 · Input representation

**How are real-world inputs represented numerically?** A VLA model receives each type of input, or **modality**, as one or more tensors. A tensor is an array of numbers with a specific shape and data type.

## The input pipeline

> Pick up the blue cup.

In the [two-cup scene from Phase 2](../02-high-level-architecture/02-trace-one-prediction.md), the camera shows a red cup on the left, an open gripper in the middle, and a blue cup on the right.

| Modality | How we prepare it | What the model receives |
| --- | --- | --- |
| Image | Resize the image, arrange the RGB channels, and normalize the pixel values. | A tensor of pixel values |
| Language | Split the instruction into tokens, look up their IDs, and add padding if needed. | A sequence of token IDs and an attention mask when needed |
| Robot state (optional) | Express sensor readings in the expected units and coordinate frame, then order and scale the values. | A vector of measurements such as joint angles and gripper opening |

The Phase 2 example uses only the image and instruction. The gripper is visible in the image, but the model receives no separate measurement of its opening.

## Preprocessing shapes for one observation

These diagrams follow frame 43 and the instruction **“Place the blue mug on the plate.”** Each arrow shows an operation, and the boxes on either side show its input and output. For a Python list, `(n,)` means a list of `n` elements. [Trace the worked example](05-trace-one-input.ipynb)

### Image

```mermaid
---
config:
  flowchart:
    rankSpacing: 30
    padding: 10
---
flowchart TD
    File(["Camera frame on disk<br/>PNG file"]) -->|Decode PNG| Frame["RGB frame<br/>256 × 256 pixels, 3 channels"]
    Frame -.->|View as a NumPy array| Raw["Raw array for inspection<br/>(256, 256, 3) · HWC · uint8"]
    Frame -->|Bilinear resize| Resized["Resized RGB frame<br/>224 × 224 pixels, 3 channels"]
    Resized -->|Convert to a NumPy array| Pixels["Resized array<br/>(224, 224, 3) · HWC<br/>uint8 · 0 to 255"]
    Pixels -->|Cast to float32 and divide by 255| Scaled["Scaled array<br/>(224, 224, 3) · HWC<br/>float32 · 0 to 1"]
    Scaled -->|Subtract 0.5, then divide by 0.5| Normalized["Normalized array<br/>(224, 224, 3) · HWC<br/>float32 · −1 to 1"]
    Normalized -->|Move RGB channels to the front| CHW["Channels-first array<br/>(3, 224, 224) · CHW · float32"]
    CHW -->|Add the batch axis| ImageBatch["pixel_values<br/>(1, 3, 224, 224) · BCHW · float32"]
    classDef output stroke:#4f80b4,stroke-width:3px
    class ImageBatch output
```

`H` is height (rows), `W` is width (columns), `C` is RGB channels, and `B` is batch. The dashed branch is where the notebook inspects the original pixel values.

### Language

```mermaid
---
config:
  flowchart:
    rankSpacing: 30
    padding: 10
---
flowchart TD
    Record(["Observation JSON"]) -->|Read the instruction field| Text["Instruction text<br/>One string"]
    Text -->|Lowercase and split words and punctuation| Tokens["Tokens<br/>(8,)"]
    Tokens -->|Add start and end tokens| Delimited["Tokens with boundaries<br/>(10,)"]
    Delimited -->|Look up vocabulary IDs| IDs["Token IDs<br/>(10,)"]
    IDs -->|Right-pad with two padding IDs| Padded["Padded IDs<br/>(12,)"]
    IDs -->|Mark tokens with 1 and padding with 0| Mask["Attention mask<br/>(12,) · ten 1s, two 0s"]
    Padded -->|Pack as int64 and add the batch axis| InputIDs["input_ids<br/>(1, 12) · int64"]
    Mask -->|Pack as int64 and add the batch axis| InputMask["attention_mask<br/>(1, 12) · int64"]
    classDef output stroke:#4f80b4,stroke-width:3px
    class InputIDs,InputMask output
```

Both output tensors use **batch, token position** order. The mask has a `1` at each word, punctuation mark, and boundary token. The two padding positions at the end have `0`.

### Robot state

```mermaid
---
config:
  flowchart:
    rankSpacing: 30
    padding: 10
---
flowchart TD
    Record(["Observation JSON"]) -->|Read the robot_state field| Angles["Recorded joint angles<br/>(6,) · radians"]
    Angles -->|Convert to a float32 NumPy array| Vector["Joint angle vector<br/>(6,) · float32 · radians"]
    Vector -->|Add the batch axis| State["robot_state<br/>(1, 6) · float32 · radians"]
    classDef output stroke:#4f80b4,stroke-width:3px
    class State output
```

The output uses **batch, joint index** order. The six angles are already in radians and go into the batch in their recorded order.

Batch index `0` selects the same observation across all four output tensors.

## What changes when the instruction changes?

Keep the scene fixed and say “Pick up the **red** cup.” The token IDs change, but the image tensor stays the same. Later, during multimodal fusion, the model connects the word “red” to visual features of the cup on the left.

## Reading order

| Note | What you’ll learn |
| --- | --- |
| [01 · Tensors and shapes](01-tensors-and-shapes.ipynb) | How to read tensor shapes, data types, and batch dimensions, starting with scalars, vectors, and matrices. |
| [02 · Image representation](02-image-representation.ipynb) | How to resize, arrange, and normalize RGB pixels in an image tensor. |
| [03 · Language representation](03-language-representation.ipynb) | How a vocabulary maps tokens to IDs and what special tokens, padding, and attention masks do. |
| [04 · Robot state representation](04-robot-state-representation.ipynb) | How to represent joint positions, gripper state, and end-effector pose using consistent frames, units, and normalization. |
| [05 · Trace one model input](05-trace-one-input.ipynb) | How to prepare and check the complete set of inputs for the recorded mug-placement example. |
