# Training Deep Neural Networks
*[[Based on MIT OpenCourseWare](references/raw-2-training-deep-nns)]*

## Introduction

Designing a deep neural network specifies only the structural skeleton—the computational graph, layer topologies, and activation functions. The actual predictive intelligence of the model is determined through **training**: the mathematical process of discovering the optimal configuration of parameters (weights and biases) that minimizes prediction discrepancy across empirical data. In deep learning, parameters are effectively a highly compressed representation of the training data.

While classical statistical algorithms often rely on closed-form solutions (such as ordinary least squares) or standard convex solvers, deep neural networks produce non-convex optimization problems across millions or billions of parameters. Despite this staggering scale, modern deep learning—from simple tabular classifiers to multi-billion parameter foundation models like GPT-4—relies on an elegant, unified operational framework: formulating a differentiable **loss function**, computing exact analytical parameter gradients via **backpropagation**, and iteratively updating weights using **stochastic gradient descent (minibatch SGD)** on parallel GPU hardware.

---

## Main Points

### 1. Tabular Model Specification & the Keras Functional API

When implementing neural networks on structured tabular data, network design begins by separating fixed problem constraints from user-configurable architectural hyperparameters.

```
┌────────────────────────────────────────────────────────────────────────┐
│                      NETWORK ARCHITECTURAL TAXONOMY                     │
├───────────────────────────────────┬────────────────────────────────────┤
│   Fixed Problem Formulation       │    Engineered Hyperparameters      │
├───────────────────────────────────┼────────────────────────────────────┤
│ • Input dimensionality ($N$)      │ • Number of hidden layers (depth)  │
│ • Output dimensionality ($C$)     │ • Neurons per hidden layer (width) │
│ • Target output format (labels)   │ • Hidden activations (ReLU)        │
│ • Task loss metric (BCE vs. MSE)  │ • Weight initialization schemes    │
│ • Observation batch size          │ • Learning rate and optimizer      │
└───────────────────────────────────┴────────────────────────────────────┘
```

#### Case Study: Heart Disease Risk Prediction
Using clinical data from the Cleveland Clinic, the task is predicting whether an asymptomatic patient will receive a heart disease diagnosis within twelve months ($y \in \{0, 1\}$):
* **Raw Inputs:** 13 clinical biomarkers and demographic attributes (age, sex, resting blood pressure, cholesterol, resting ECG).
* **One-Hot Encoding:** Categorical features with discrete levels are one-hot encoded into binary vectors, expanding the 13 raw variables into an input dimensionality of $N = 29$.
* **Architecture:** A feedforward multi-layer perceptron (MLP) featuring a 29-dimensional input layer, a single hidden layer with 16 ReLU neurons, and a 1-dimensional Sigmoid output layer.
* **Selection Heuristics:** The hidden width of 16 was selected via progressive powers of 2 ($4 \to 8 \to 16$). Exceeding 16 neurons increased model capacity beyond the data's informational threshold, causing performance degradation due to **overfitting**.

```
INPUT LAYER (29)            HIDDEN LAYER (16 ReLU)            OUTPUT LAYER (1 Sigmoid)

  [ x₁  ] ─────────┬──────────────► [ h₁  ] ──────────┐
  [ x₂  ] ─────────┼──────────────► [ h₂  ] ──────────┤
     :             │ \          /      :              ├────► [ ŷ ] ──► P(Heart Disease)
  [ x₂₈ ] ─────────┼───\──────/────────:              │
  [ x₂₉ ] ─────────┴─────\──/─────► [ h₁₆ ] ──────────┘
                         X
  Biases:                 b₁⁽¹⁾ ... b₁₆⁽¹⁾                     b⁽²⁾
```

#### Parameter Verification & the Dense Layer Explosion
In fully connected (dense) layers, parameter counts scale quadratically with adjacent layer widths:

$$\text{Parameters} = (\text{Input Dimensions} \times \text{Output Units}) + \text{Biases}$$

* **Layer 1 ($\text{Input} \to \text{Hidden}$):** $(29 \times 16) + 16 = 464 + 16 = 480$ parameters.
* **Layer 2 ($\text{Hidden} \to \text{Output}$):** $(16 \times 1) + 1 = 16 + 1 = 17$ parameters.
* **Total Model Trainable Parameters:** $480 + 17 = 497$.

This demonstrates the fundamental scaling property of dense architectures: every transition between adjacent layer widths $A$ and $B$ introduces $O(A \times B)$ weight edges.

#### Minimal Implementation via Keras Functional API
The Keras Functional API maps this graphical network directly into clean, modular code:

```python
import keras
from keras import layers

# 1. Define explicit input tensor shape
inputs = keras.Input(shape=(29,), name="patient_features")

# 2. Fully connected hidden layer with ReLU activation
hidden = layers.Dense(16, activation="relu", name="hidden_layer")(inputs)

# 3. Output layer emitting calibrated probability via Sigmoid
outputs = layers.Dense(1, activation="sigmoid", name="output_probability")(hidden)

# 4. Bind into an executable computational graph
model = keras.Model(inputs=inputs, outputs=outputs, name="heart_disease_classifier")
```

The functional paradigm separates layer definitions from tensor execution, allowing arbitrary topologies—including skip connections, multi-input multi-output architectures, and dynamic loops—to be defined programmatically.

---

### 2. Loss Functions as Discrepancy Metrics

The objective of training is to adjust parameters so that network predictions approximate ground truth targets. This requires a mathematically rigorous quantification of error, formalised as a **loss function** (or discrepancy metric).

#### Beyond Linear Residuals
In continuous regression tasks, error is intuitively measured via the **Mean Squared Error (MSE)**:

$$L_{\text{MSE}} = \frac{1}{n} \sum_{i=1}^n \left( y^{(i)} - \hat{y}^{(i)} \right)^2$$

However, when predictions represent probabilities ($\hat{y} \in [0, 1]$) and targets represent binary classes ($y \in \{0, 1\}$), linear residuals fail to appropriately penalize catastrophic errors.

#### Derivation of Binary Cross-Entropy (BCE) Loss
To guide optimization effectively, a loss function for binary classification must enforce an asymmetric, asymptotic penalty:
1. **Case $y = 1$ (True Positive Target):**
   * If $\hat{y} \to 1$: Loss should approach $0$.
   * If $\hat{y} \to 0$: The model is confidently wrong. The loss must approach $+\infty$.
   * Satisfied by: $\text{Loss} = -\log(\hat{y})$.
2. **Case $y = 0$ (True Negative Target):**
   * If $\hat{y} \to 0$: Loss should approach $0$.
   * If $\hat{y} \to 1$: The model is confidently wrong. The loss must approach $+\infty$.
   * Satisfied by: $\text{Loss} = -\log(1 - \hat{y})$.

```
       Loss Curve for True y = 1               Loss Curve for True y = 0
    ▲                                       ▲
    │ \                                     │                                 /
Loss│  \                                 Loss│                                /
    │   \                                   │                               /
    │    \                                  │                             /
    │     '--..___                          │                       ___..--'
  0 └──────────────'────►                 0 └──────────────────────'─────────►
    0.0               1.0                   0.0                            1.0
       Prediction (ŷ)                          Prediction (ŷ)
       Loss = -log(ŷ)                          Loss = -log(1 - ŷ)
```

#### Unified Differentiable Formulation
Rather than relying on non-differentiable piecewise conditional logic (`if y=1 then ... else ...`), both cases collapse into a single algebraic expression:

$$\ell(\hat{y}, y) = - \left[ y \log(\hat{y}) + (1 - y) \log(1 - \hat{y}) \right]$$

Averaging across a training dataset of $n$ observations yields the **Binary Cross-Entropy (BCE)** loss function:

$$L_{\text{BCE}}(\mathbf{w}) = -\frac{1}{n} \sum_{i=1}^n \left[ y^{(i)} \log\left(\hat{y}^{(i)}\right) + (1 - y^{(i)}) \log\left(1 - \hat{y}^{(i)}\right) \right]$$

* When $y^{(i)} = 1$, the second term $(1 - y^{(i)})$ evaluates to $0$, isolating $-\log(\hat{y}^{(i)})$.
* When $y^{(i)} = 0$, the first term $y^{(i)}$ evaluates to $0$, isolating $-\log(1 - \hat{y}^{(i)})$.
* This continuous, smooth formulation provides well-behaved non-zero gradients across the entire probabilistic domain, penalizing incorrect high-confidence predictions exponentially.

---

### 3. Gradient Descent Foundations & The Vector Update Rule

Once the network architecture and loss metric are established, finding the optimal parameter set $\mathbf{w}^* = \arg\min_{\mathbf{w}} L(\mathbf{w})$ is formulated as an optimization problem.

#### Univariate Intuition
Consider minimizing an arbitrary 1D function $g(w)$. Setting the derivative to zero ($\frac{dg}{dw} = 0$) analytically is impossible for deeply nested non-linear functions. Instead, the derivative provides a local linear approximation:
* If $\frac{dg}{dw} > 0$: Increasing $w$ increases $g(w) \implies$ **Decrease $w$**.
* If $\frac{dg}{dw} < 0$: Increasing $w$ decreases $g(w) \implies$ **Increase $w$**.
* If $\frac{dg}{dw} \approx 0$: The point is stationary $\implies$ **Halt iteration**.

```
┌─────────────────────────┬──────────────────────┬─────────────────────────┐
│ Calculated Derivative   │ Function Trend       │ Required Parameter Step │
├─────────────────────────┼──────────────────────┼─────────────────────────┤
│ $\frac{dg}{dw} > 0$     │ Locally increasing   │ Reduce $w$ (step left)  │
│ $\frac{dg}{dw} < 0$     │ Locally decreasing   │ Increase $w$ (step right)│
│ $\frac{dg}{dw} \approx 0$│ Stationary point    │ Terminate / update rule │
└─────────────────────────┴──────────────────────┴─────────────────────────┘
```

#### The Cauchy Update Rule (1847)
These three discrete conditional branches collapse into Augustin-Louis Cauchy's classical gradient descent update equation:

$$w^{(t+1)} = w^{(t)} - \alpha \frac{dg}{dw}$$

Where $\alpha > 0$ is the **learning rate** (step size hyperparameter):
* **Learning Rate Dynamics:** The gradient indicates direction, but is valid only in the immediate infinitesimal neighborhood of $w^{(t)}$. Setting $\alpha$ too high causes divergence, overshooting the minimum into chaotic oscillations. Setting $\alpha$ too low leads to prohibitively slow convergence and high compute costs.

#### Generalization to Multi-Dimensional Vector Spaces
In modern deep neural networks, parameters form a vector $\mathbf{w} \in \mathbb{R}^p$, where $p$ ranges from hundreds to hundreds of billions ($1.75 \times 10^{11}$ parameters in GPT-3).

The gradient vector $\nabla_{\mathbf{w}} L$ aggregates all partial derivatives:

$$\nabla_{\mathbf{w}} L = \left[ \frac{\partial L}{\partial w_1}, \frac{\partial L}{\partial w_2}, \dots, \frac{\partial L}{\partial w_p} \right]^T$$

The multivariable vector update rule applies identically across all dimensions:

$$\mathbf{w}^{(t+1)} = \mathbf{w}^{(t)} - \alpha \nabla_{\mathbf{w}} L\left(\mathbf{w}^{(t)}\right)$$

---

### 4. High-Dimensional Optimization Landscapes: Minima, Saddles, and Overfitting

In classical non-convex optimization, practitioners fear becoming trapped in poor **local minima** where the gradient vanishes before reaching the global minimum. In deep learning, empirical reality diverges sharply from this intuition.

```
       Local Minimum (1D)                       Saddle Point (High-D)
             ▲                                            ▲
             │                                            │
        Loss │   /\    /                             Loss │        .-'""'-.
             │  /  \  /                                   │       /        \
             │ /    \/  <-- Local Min                     │      |    •     |  <-- Saddle
             │/                                           │       \  / \   /
           0 └──────────────►                           0 └───────'-'───'-'────►
                    w                                                w
```

#### Why Local Minima Do Not Impede Deep Learning
1. **Vanishing Probability of High-Dimensional Local Minima:**
   For a stationary point ($\nabla L = \mathbf{0}$) to be a true local minimum, the loss surface must curve upward in *every single direction* (all eigenvalues of the Hessian matrix must be positive). In a model with $10^9$ parameters, the statistical likelihood of all billion dimensions simultaneously exhibiting positive curvature by chance is negligible ($\sim 2^{-10^9}$).
2. **Dominance of Saddle Points:**
   High-dimensional critical points are almost exclusively **saddle points**—regions where the surface slopes upward along certain axes but downward along others. Optimization algorithms can escape saddle points along the downward-sloping manifolds.
3. **The Global Minimum Fallacy & Overfitting:**
   Attaining the global minimum on the training set is not only unnecessary, but actively harmful. Because real-world datasets contain noise and sampling artifacts, a model trained to zero empirical loss on training data memorizes training idiosyncrasies and fails to generalize to unseen test distributions. Halting optimization at a decent sub-optimal plateau provides natural regularization.

---

### 5. Backpropagation (Backprop) & GPU Synergy

Evaluating the gradient vector $\nabla_{\mathbf{w}} L$ directly using naive symbolic differentiation or finite differences requires $O(p)$ forward passes per step. For models with millions of parameters, this is computationally impossible. **Backpropagation (backprop)** solves this by using reverse-mode automatic differentiation over a computational graph.

#### The Reverse-Mode Computational Graph
Backprop organizes calculations by chaining partial derivatives backward from output to input using the multivariable calculus **chain rule**:

```
FORWARD PASS (Activations flow left-to-right)
[ Inputs x ] ──► [ Hidden Layer z⁽¹⁾, a⁽¹⁾ ] ──► [ Output Layer z⁽²⁾, ŷ ] ──► [ Loss L ]

BACKWARD PASS (Gradients flow right-to-left via Chain Rule)
[ ∂L/∂W⁽¹⁾ ] ◄── [ ∂L/∂z⁽¹⁾ ] ◄────────────── [ ∂L/∂z⁽²⁾ ] ◄────────────── [ ∂L/∂ŷ ]
```

1. **Calculate Output Error:** Evaluate the gradient of the loss with respect to the output layer pre-activation:
   $$\delta^{(2)} = \frac{\partial L}{\partial z^{(2)}} = \hat{y} - y$$
2. **Propagate Backward to Hidden Layers:** Project the error backward through the layer weights, multiplied elementwise by the activation derivative:
   $$\delta^{(1)} = \frac{\partial L}{\partial z^{(1)}} = \left(\mathbf{W}^{(2)T} \delta^{(2)}\right) \odot f'\left(z^{(1)}\right)$$
3. **Compute Parameter Gradients:** Compute gradients with respect to weights and biases directly from outer products:
   $$\frac{\partial L}{\partial \mathbf{W}^{(l)}} = \delta^{(l)} \left(\mathbf{a}^{(l-1)}\right)^T, \quad \frac{\partial L}{\partial \mathbf{b}^{(l)}} = \delta^{(l)}$$

#### Computational Advantages
* **Zero Redundant Calculations:** Intermediate backward error vectors ($\delta^{(l)}$) are computed once and stored, allowing all parameter gradients in layer $l$ and upstream gradients for layer $l-1$ to be computed simultaneously.
* **Formulation as Pure Linear Algebra:** The backward pass consists exclusively of dense **matrix multiplications** and vector additions.

#### The GPU Catalyst (AlexNet, 2012)
Graphics Processing Units (GPUs) were engineered to perform massively parallel matrix multiplication for rendering 3D video game geometry. In 2012, Alex Krizhevsky, Ilya Sutskever, and Geoffrey Hinton mapped backpropagation onto NVIDIA GPUs to train **AlexNet**, shattering previous benchmarks in the ImageNet computer vision competition. This breakthrough demonstrated that neural network depth could scale arbitrarily when paired with parallel matrix hardware.

---

### 6. Weight Initialization & Gradient Flow Dynamics

Because backprop computes gradients recursively by multiplying weight matrices across successive layers, training stability depends strictly on how weights are initialized.

#### The Pathology of Naive Initialization
* **Symmetric / Zero Initialization:** If all weights are initialized to identical values (e.g., all zeros), every neuron within a layer computes identical activations and receives identical backpropagation gradients. Neurons never differentiate, collapsing model capacity to that of a single neuron.
* **Arbitrary Large Weights:** Repeated multiplication by large matrices causes activations and gradients to grow exponentially with network depth, resulting in **exploding gradients** (arithmetic overflow).
* **Arbitrary Small Weights:** Repeated multiplication by small fractions causes activations and gradients to diminish exponentially toward zero, resulting in **vanishing gradients** (earlier layers cease learning).

#### Principled Variance Scaling
Modern frameworks use variance-scaled random initialization (e.g., **He / Kaiming initialization** for ReLU, and **Xavier / Glorot initialization** for Sigmoid/Tanh):

$$\mathbf{W} \sim \mathcal{N}\left(0, \, \frac{2}{N_{\text{in}}}\right)$$

Scaling weight variance inversely with the fan-in ($N_{\text{in}}$, the number of input connections to the node) guarantees that signal variance remains constant during both forward activation flow and backward gradient propagation.

#### ReLU as a Gradient Flow Preserver
The derivative of the Sigmoid activation saturates heavily:

$$\sigma'(z) = \sigma(z)(1 - \sigma(z)) \le 0.25$$

Cascading through 10 Sigmoid layers attenuates gradients by at least $(0.25)^{10} \approx 9.5 \times 10^{-7}$, extinguishing parameter updates in early layers.

In contrast, the **Rectified Linear Unit (ReLU)** derivative is binary:

$$f'(z) = \begin{cases} 1 & \text{if } z > 0 \\ 0 & \text{if } z < 0 \end{cases}$$

For any active neuron ($z > 0$), the local gradient is identically $1$. Backpropagation passes the gradient backward through active paths without attenuation, enabling stable training across arbitrarily deep architectures.

---

### 7. Stochastic Gradient Descent (SGD) and Minibatching

Full-batch gradient descent requires computing $\nabla L$ by evaluating the entire dataset of $N$ observations before making a single parameter update:

$$\nabla_{\mathbf{w}} L = \frac{1}{N} \sum_{i=1}^N \nabla_{\mathbf{w}} \ell\left(f\left(\mathbf{x}^{(i)}; \mathbf{w}\right), y^{(i)}\right)$$

When $N$ scales into millions or billions of rows, full-batch gradient computation creates memory bottlenecks (inability to fit full datasets into GPU VRAM) and extremely slow update frequencies.

#### Minibatch SGD Mechanics
Stochastic Gradient Descent approximates the true dataset gradient by sampling a small, random **minibatch** of observations $\mathcal{B} \subset \{1, \dots, N\}$ of size $B$ (typically $B \in \{32, 64, 128, 256\}$):

$$\mathbf{g}_{\mathcal{B}} = \frac{1}{B} \sum_{i \in \mathcal{B}} \nabla_{\mathbf{w}} \ell\left(f\left(\mathbf{x}^{(i)}; \mathbf{w}\right), y^{(i)}\right)$$

The parameters are updated immediately using this sample gradient:

$$\mathbf{w}^{(t+1)} = \mathbf{w}^{(t)} - \alpha \mathbf{g}_{\mathcal{B}}$$

```
┌────────────────────────────────────────────────────────────────────────┐
│                        THE END-TO-END TRAINING LOOP                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   Full Dataset (N samples)                                             │
│       │                                                                │
│       ▼                                                                │
│   Sample Minibatch (B=32) ──► Forward Pass ──► Compute Minibatch Loss  │
│                                                   (e.g., BCE)          │
│                                                        │               │
│                                                        ▼               │
│   Updated Weights w^(t+1) ◄── Optimizer Step ◄── Backward Pass         │
│   (Ready for next batch)       (w - α·∇L)      (Backprop on GPU)       │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

#### Why Stochastic Approximation Outperforms Full-Batch Exactness
1. **Compute and Memory Scalability:**
   Memory footprint depends strictly on minibatch size $B$, not total dataset size $N$. A training run can stream over billions of data points with constant memory overhead.
2. **High Update Frequency:**
   Instead of waiting for an entire epoch to complete one step, the model updates parameters hundreds or thousands of times per epoch, accelerating early convergence.
3. **Escaping Spurious Minima and Saddles via Stochastic Noise:**
   Because each minibatch is a random subset of data, $\mathbf{g}_{\mathcal{B}}$ is a noisy estimate of the global gradient. The instantaneous loss surface shifts slightly with each batch. This stochastic fluctuation acts as an implicit regularizer, allowing parameters to "bounce out" of shallow local minima and flat saddle plateaus that would trap exact deterministic gradient descent.

#### Advanced Optimizers
While classical SGD uses a constant scalar learning rate, modern architectures standardly utilize adaptive optimizers such as **Adam (Adaptive Moment Estimation)**. Adam maintains exponential moving averages of both the gradients (first moment / momentum) and squared gradients (second moment / uncentered variance), automatically tuning per-parameter learning rates to dampen oscillations across steep ravines while accelerating progress along flat plateaus.

---

## Conclusion

Neural network training is the disciplined orchestration of linear algebra, multivariable calculus, and hardware acceleration:

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             THE TRAINING FORMULA                                 │
│                                                                                  │
│   1. Discrepancy Formulation  ──► Binary Cross-Entropy (BCE) / MSE               │
│   2. Exact Gradient Flow      ──► Backpropagation (Multivariable Chain Rule)     │
│   3. Hardware Acceleration    ──► GPUs (Dense Parallel Matrix Multiplications)   │
│   4. Scalable Optimization    ──► Minibatch Stochastic Gradient Descent (Adam)   │
│   5. Signal Stability         ──► Principled Initialization (He) + ReLU Nodes    │
└──────────────────────────────────────────────────────────────────────────────────┘
```

By substituting hand-engineered features with stacked differentiable operations, and replacing brittle heuristics with continuous loss minimization, deep neural networks convert raw data directly into high-accuracy predictive intelligence.
