# API reference

Core Python API: NumPy model (`nn.py`), data generation (`pyramid_generator.py`), input handling (`dynamic_input.py`).

## NeuralNet (`nn.py:41-156`)

Two-layer MLP: input → hidden (ReLU) → output (sigmoid).

```python
from nn import NeuralNet, TrainConfig, train_model

net = NeuralNet(input_size=14, hidden_size=16, seed=42)
proba = net.forward(X)        # [N, 1] probabilities
labels = net.predict(X)       # 0/1 as float32
loss = net.loss(X, y)         # MSE
loss = net.train_step(X, y, lr=0.1)  # one gradient-descent step
```

| Member | Signature | Notes |
| --- | --- | --- |
| `__init__` | `(input_size, hidden_size, seed=42, W1=None, b1=None, W2=None, b2=None)` | He initialization for `W1`/`W2`, zeros for biases (float32). |
| `forward` | `(X) -> np.ndarray` | ReLU hidden, sigmoid output. |
| `train_step` | `(X, y, lr) -> float` | Full-batch gradient step, returns MSE loss. |
| `loss` | `(X, y) -> float` | MSE loss. |
| `predict` | `(X) -> np.ndarray` | `forward(X) >= 0.5`. |

## train_model (`nn.py:155-186`)

```python
result = train_model(net, X, y, TrainConfig(epochs=1000, learning_rate=0.1, val_split=0.2, seed=42))
print(result.final_train_loss, result.final_val_loss)
```

`train_model(net, X, y, config) -> TrainResult` shuffles with `config.seed`, splits off `val_split` for validation, runs `epochs` steps. Returns `TrainResult(train_losses, val_losses, final_train_loss, final_val_loss)`. Defaults: `epochs=1000`, `learning_rate=0.1`, `val_split=0.2`, `seed=42` (`nn.py:16-20`).

```mermaid
flowchart TD
    Step[train_step per epoch] --> Rec[Record train and val loss]
    Rec --> More{More epochs?}
    More -->|Yes| Step
    More -->|No| Result[Return TrainResult]
```

Each step calls `train_step` (`nn.py:81-109`, full-batch MSE gradient descent) and records both losses; after the last epoch the histories are returned as `TrainResult` (`nn.py:23-28`). Note: the Streamlit dashboard does not call this function — it runs its own head-slice 80/20 loop with live progress updates (`app.py:483-499`).

## PyramidGenerator (`pyramid_generator.py:18-193`)

Generates 5-point pyramids (class 1) and non-pyramids (class 0) as fixed-length vectors plus 4 extra features.

```python
from pyramid_generator import PyramidGenerator

gen = PyramidGenerator(seed=42)
data, meta = gen.generate_dataset(n_pyramids=100, n_non_pyramids=100)
one = gen.generate_single_pyramid(max_vertices=12, coords_per_vertex=3)
neg = gen.generate_single_non_pyramid(max_vertices=12, coords_per_vertex=3)
```

| Member | Notes |
| --- | --- |
| `__init__(seed=None)` | Own `np.random.default_rng(seed)`. |
| `_rotation_matrix()` | Random axis + angle, Rodrigues formula, uniform over SO(3). |
| `_rotate_and_translate(points, rotate=True)` | Random scale 0.75–1.25, random rotation, translation into [0.3, 0.7]. |
| `_pack_into_vector(points, max_vertices, coords_per_vertex, height, balance, base_area, center_x)` | Coordinates padded with NaN + 4 extra features. |
| `_extra_features(base, apex)` | `(height, balance, base_area, center_x)`. |
| `generate_dataset(max_vertices=12, coords_per_vertex=3, n_pyramids=100, n_non_pyramids=100, shuffle=True)` | Returns `(data, meta)`; last column is the label. |
| `generate_single_pyramid(max_vertices, coords_per_vertex)` | One class-1 sample. |
| `generate_single_non_pyramid(max_vertices, coords_per_vertex)` | One class-0 sample (`slanted` \| `flat` \| `many_points` \| `random`). |

## DynamicInputHandler (`dynamic_input.py:20-172`)

Converts variable-size geometry into rotation-invariant distance features and min-max normalizes them.

```python
from dynamic_input import DynamicInputHandler

handler = DynamicInputHandler(max_vertices=12, coordinates_per_vertex=3)
normalized, info = handler.filter_and_prepare(data, fit=True)
normalized2, _ = handler.filter_and_prepare(new_data, fit=False)
```

| Member | Notes |
| --- | --- |
| `__init__(max_vertices=12, coordinates_per_vertex=3)` | Stores `normalization_params` dict. |
| `filter_and_prepare(data, fit=True)` | All-in-one: validate → transform → normalize. Returns `(normalized_data, {"original_shape", "final_shape", "normalization_params"})`. |
| `normalize_data(data, fit=True, params=None)` | Min-max scales features to [0.0, 1.0]; last column (label) untouched. With `fit=False` uses stored or passed params. |

Internally the first 5 points become 10 sorted pairwise distances (NaN → `-1.0` sentinel); extra features after index `max_vertices * coordinates_per_vertex` are appended.
