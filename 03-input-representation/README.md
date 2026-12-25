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

## What changes when the instruction changes?

Keep the scene fixed and say “Pick up the **red** cup.” The token IDs change, but the image tensor stays the same. Later, during multimodal fusion, the model connects the word “red” to visual features of the cup on the left.

## Reading order

| Note | What you’ll learn |
| --- | --- |
| [01 · Tensors and shapes](01-tensors-and-shapes.ipynb) | How to read tensor shapes, data types, and batch dimensions, starting with scalars, vectors, and matrices. |
| [02 · Image representation](02-image-representation.ipynb) | How to resize, arrange, and normalize RGB pixels in an image tensor. |
| [03 · Language representation](03-language-representation.ipynb) | How a vocabulary maps tokens to IDs and what special tokens, padding, and attention masks do. |
| [04 · Robot state representation](04-robot-state-representation.ipynb) | How to represent joint positions, gripper state, and end-effector pose using consistent frames, units, and normalization. |
| [05 · Trace one model input](05-trace-one-input.ipynb) | How to prepare and check the complete set of inputs for one prediction in the two-cup scene. |
