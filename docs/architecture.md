# Architecture

How the three pipeline stages fit together and why each one exists.

## Contents

1. [Overview](#overview)
2. [Generator: why synthetic data](#generator-why-synthetic-data)
3. [Features: why distances, not coordinates](#features-why-distances-not-coordinates)
4. [Training: why a tiny MLP suffices](#training-why-a-tiny-mlp-suffices)

## Overview

The classifier answers one question: given a set of 3D vertices, is it a
pyramid or not? A pyramid is defined as 4 base vertices plus 1 apex, 5 points
in total (`pyramid_generator.py:15`). The pipeline keeps raw geometry,
rotation-invariant features, and learning strictly separated so each stage can
be reasoned about in isolation.

```mermaid
flowchart TD
    Gen[Generate samples] --> Trans[Transform to distances]
    Trans --> Norm[Normalize to 0-1]
    Norm --> Train[Train MLP]
    Train --> Pred[Predict label]
    Train -- Val loss diverges --> Err[Stop and inspect data]
```

Each node traces to code: `Generate samples` is `generate_dataset` (`pyramid_generator.py:157-166`); `Transform to distances` is the 10 sorted pairwise distances with `-1.0` sentinel (`dynamic_input.py:36-87`); `Normalize to 0-1` is min-max scaling with the label untouched (`dynamic_input.py:98-159`); `Train MLP` is `train_model` (`nn.py:155-186`); `Predict label` is `forward` plus the `0.5` threshold in `predict` (`nn.py:65-74`); `Stop and inspect data` is the failure branch taken when validation loss stops tracking training loss — the cause is almost always in the data (bad mix of near-miss negatives, broken normalization params), not in the network hyperparameters. The per-epoch loop detail lives with [`train_model`](reference/api.md#train_model-nnpy155-186); the Streamlit dashboard's separate head-slice loop is noted in [usage](usage.md#train-the-model).

## Generator: why synthetic data

Real labelled 3D scans do not exist for this toy problem, so
`PyramidGenerator` (`pyramid_generator.py:18-65`) synthesizes both classes.
Each pyramid starts as a blueprint (rectangular base, apex above), is randomly
scaled and rotated with a uniform random rotation matrix (Rodrigues formula,
`pyramid_generator.py:27-39`), then translated into the visible range
(`pyramid_generator.py:41-47`). The result is packed into a fixed-length
vector with the rest padded as `NaN` (`pyramid_generator.py:49-64`), so every
sample has identical shape regardless of vertex count.

Negatives are deliberately hard: slanted bases, flat apexes, stacked prisms,
and random clouds (`pyramid_generator.py:112-151`). This is why the classifier
learns pyramid structure instead of a trivial cue like "has 5 points".

## Features: why distances, not coordinates

Raw X/Y/Z coordinates change under rotation, so feeding them directly would
force the network to relearn every orientation. `DynamicInputHandler`
(`dynamic_input.py:36-58`) instead takes the first 5 points and computes all
C(5,2) = 10 pairwise distances. Missing points contribute a `-1.0` sentinel,
and the 10 distances are sorted so vertex order no longer matters. Four
explainable extras — height, apex balance, base area, and center-x offset —
computed in `pyramid_generator.py:66-74` are appended after the geometry block, then
everything is min-max scaled to `[0, 1]` (`dynamic_input.py:98-159`). The
label column passes through untouched.

The consequence: the network never sees a coordinate, only shape. A rotated
pyramid and its blueprint produce nearly identical feature vectors.

## Training: why a tiny MLP suffices

After the transform above, pyramid-vs-noise is nearly linearly separable in
distance space, so a two-layer MLP is enough. `NeuralNet` (`nn.py:41-64`)
uses He initialization for both weight matrices, ReLU in the hidden layer,
and a numerically stable sigmoid output (`nn.py:65-70`). Training
(`nn.py:157-186`) shuffles with the config seed, splits off a validation
fraction, and runs full-batch gradient descent on MSE loss (`nn.py:81-109`,
one `train_step` per epoch). Both train and validation loss are recorded each
epoch, which is what feeds the `Val loss diverges` branch in the diagram.

Weights plus normalization params are saved as JSON, so training can pause
and resume across sessions in either interface.
