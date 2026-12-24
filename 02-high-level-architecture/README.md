# Phase 2 · High-level architecture

**How do the parts of a VLA system connect?** The model uses an observation and a language instruction to predict an action or a short sequence of actions. The robot’s controller turns that prediction into movement.

## System overview

```mermaid
flowchart TD
    I["Language instruction"] --> M
    O["Camera image and optional robot state"] --> M
    subgraph V["VLA model"]
        M["Encode and combine inputs"] --> P["Predict actions"]
    end
    P -->|Predicted action or sequence| C["Robot controller"]
    C -->|Movement| R["Robot and environment"]
    R -->|New observation from sensors| O
```

## The feedback loop

> Pick up the blue cup.

A red cup sits on the left and a blue cup on the right. The gripper starts between them. The model predicts a move to the right. If the gripper stops short, the next image shows the remaining gap. With the same instruction, the model can now predict a smaller move.

## Reading order

| Note | What you’ll learn |
| --- | --- |
| [01 · Components and connections](01-components-and-connections.md) | What each component receives, what it does, and what it passes on. |
| [02 · Trace one prediction](02-trace-one-prediction.md) | How the two-cup scene and instruction lead to one predicted action. |
| [03 · Reading OpenVLA](03-reading-openvla.md) | How to spot the same components in OpenVLA’s published architecture diagram. |
