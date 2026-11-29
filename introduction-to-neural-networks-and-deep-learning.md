# Introduction to Neural Networks and Deep Learning
*[[Based on MIT OpenCourseWare](references/raw-1-introduction-to-neural-networks-and-deep-learning-training-deep-nns)]*

## Introduction

Modern artificial intelligence has evolved through three distinct paradigms since its formal inception at Dartmouth in 1956: **symbolic rule-based systems**, **classical machine learning**, and **deep learning**. Traditional expert systems relied on hand-crafted heuristic rules extracted from human domain specialists. However, this approach failed to scale due to **Polanyi's Paradox**—the principle that human expertise relies on tacit knowledge that cannot be explicitly codified—and the inability of rigid rules to generalize across infinite real-world edge cases.

Classical machine learning shifted the paradigm from rule specification to statistical mapping ($f: X \to Y$) learned from input-output examples. While highly effective on structured, tabular data, classical ML hit a critical bottleneck when confronted with unstructured data (images, audio, video, and text). Raw unstructured data lacks intrinsic semantic correspondence to target concepts—an image is merely a grid of light intensity scalars ($0–255$) across RGB channels. Consequently, classical ML required labor-intensive, domain-specific **manual feature engineering** (representation extraction). 

**Deep learning** resolves this representational bottleneck. By cascading stacks of parameterized linear transformations and nonlinear activation functions, deep neural networks automatically learn hierarchical representations directly from raw inputs. Driven by the convergence of novel algorithmic architectures, web-scale datasets, and parallel GPU hardware, deep learning provides the foundational engine powering modern computer vision, multi-modal perception, and generative AI.

---

## Main Points

### 1. The Evolution of AI Paradigms

Artificial intelligence has transitioned across three major phases, culminating in modern generative architectures:

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                                 AI TAXONOMY                                      │
│                                                                                  │
│   ┌──────────────────────────────────────────────────────────────────────────┐   │
│   │ Traditional AI (Symbolic / Expert Systems, 1950s–1980s)                  │   │
│   │ • Hand-crafted "if-then" rules from domain experts                       │   │
│   │ • Brittle; fails Polanyi's paradox; zero edge-case generalization        │   │
│   └──────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│   ┌──────────────────────────────────────────────────────────────────────────┐   │
│   │ Machine Learning (Statistical Learning, 1990s–Present)                   │   │
│   │ • Learns statistical mapping from input-output examples                  │   │
│   │ • Requires structured/tabular data; bottlenecked by manual engineering   │   │
│   │                                                                          │   │
│   │   ┌──────────────────────────────────────────────────────────────────┐   │   │
│   │   │ Deep Learning (Representation Learning, 2010s–Present)           │   │   │
│   │   │ • Stacks of layers automatically extract hierarchical features   │   │   │
│   │   │ • Ingests raw unstructured data (images, audio, text)            │   │   │
│   │   │                                                                  │   │   │
│   │   │   ┌──────────────────────────────────────────────────────────┐   │   │   │
│   │   │   │ Generative AI (Multimodal Synthesis, 2020s–Present)      │   │   │   │
│   │   │   │ • Subset of DL generating unstructured outputs           │   │   │   │
│   │   │   │ • Text-to-text, text-to-image, arbitrary any-to-any      │   │   │   │
│   │   │   └──────────────────────────────────────────────────────────┘   │   │   │
│   │   └──────────────────────────────────────────────────────────────────┘   │   │
│   └──────────────────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────────────┘
```

| Dimension | Traditional Rule-Based AI | Classical Machine Learning | Deep Learning | Generative AI |
| :--- | :--- | :--- | :--- | :--- |
| **Core Mechanism** | Hardcoded logical rules | Statistical optimization | Hierarchical neural networks | Autoregressive / diffusion models |
| **Input Data** | Structured symbols | Structured tabular rows/columns | Raw unstructured data | Arbitrary multimodal tokens |
| **Feature Extraction**| Manual domain rules | Manual feature engineering | Automatic latent representations | Learned latent embeddings |
| **Output Type** | Deterministic decisions | Low-dimensional scalars/labels | Predictions, classes, embeddings | Complex unstructured media |
| **Primary Failure** | Polanyi's paradox; edge cases | Scalability on unstructured data | Interpretability; compute cost | Hallucination; verification cost |

---

### 2. The Representational Bottleneck and the "Sensor + DL" Model

#### Polanyi's Paradox and Manual Representation
Philosopher Michael Polanyi observed that *"we know more than we can tell."* Humans recognize a face or distinguish a cat from a dog within 20 milliseconds, yet cannot formulate deterministic algorithmic rules explaining the underlying cognitive computation. 

In unstructured data, raw values carry zero semantic context:
* An image is represented as three 2D matrices (Red, Green, Blue) of integer light intensities from $0$ to $255$.
* A pixel value of $251$ blue light is mathematically identical whether it represents clear sky, ocean water, or blue industrial paint.

Before deep learning, researchers spent years engineering handcrafted representations (e.g., edge detectors, beak-to-wing ratios for bird classification, texture filters for radiology). This created a severe human bottleneck. Deep learning replaces manual feature pipelines with an end-to-end differentiable stack that automatically extracts optimal task-specific representations.

#### The Three Catalysts of Deep Learning
Deep learning succeeded because of the convergence of three foundational forces:
1. **Algorithmic Innovations:** Backpropagation refinements, non-saturating activations (ReLU), residual connections (ResNet), and transformer architectures.
2. **Data Availability:** Internet-scale unstructured datasets (ImageNet, web crawls).
3. **Hardware Acceleration:** Massively parallel Graphics Processing Units (GPUs) capable of billions of matrix multiplications per second.

#### The "Sensor + DL" Mental Model
Any real-world physical sensor is essentially a receptacle for unstructured streaming data:
* **Camera:** Unstructured 2D/3D photons $\to$ Computer vision (FaceID, polyp/dent detection, mammogram screening).
* **Microphone:** Unstructured audio waveforms $\to$ Automatic speech recognition.
* **RADAR / LiDAR:** Unstructured point clouds $\to$ Autonomous vehicle pathing.

Attaching a deep neural network directly behind a sensor converts raw unstructured physical signals into structured semantic intelligence (counting, classification, anomaly detection, predictive risk).

---

### 3. From Logistic Regression to Neural Networks

A neural network is a directed acyclic computational graph composed of stacked linear transformations interlaced with nonlinear activation functions.

#### Logistic Regression as a Baseline Single-Layer Network
Classical logistic regression maps an input feature vector $\mathbf{x} = [x_1, x_2, \dots, x_k]^T$ to a calibrated binary probability $P(y=1|\mathbf{x}) \in [0, 1]$:

$$z = \sum_{i=1}^k w_i x_i + b = \mathbf{w}^T \mathbf{x} + b$$

$$\hat{y} = \sigma(z) = \frac{1}{1 + e^{-z}}$$

* **Weights ($\mathbf{w}$):** Classical regression coefficients quantifying feature importance.
* **Bias ($b$):** Classical regression intercept establishing base activation threshold.
* **Sigmoid ($\sigma$):** Nonlinear squashing function mapping $(-\infty, \infty) \to (0, 1)$.

Graphically, logistic regression is simply a neural network with **zero hidden layers**—inputs flow directly into a summing junction and pass through a sigmoid activation.

```
Inputs             Linear Combination       Activation       Output
 (x₁) ──[ w₁ ]──┐
                ├──► ( ∑ + b ) ─────────► [ σ(z) ] ────► ŷ ∈ [0, 1]
 (x₂) ──[ w₂ ]──┘
```

#### Inserting Hidden Layers for Latent Representations
By expressing logistic regression as a computational graph, it becomes apparent that intermediate operations can be inserted between inputs and outputs. 

Instead of mapping raw inputs directly to the output label, the network transforms raw $k$-dimensional inputs into intermediate latent feature spaces (**hidden layers**):
1. **Input Layer:** Passive ingestion nodes representing raw feature values.
2. **Hidden Layer(s):** Stacks of parameterized artificial neurons that compress, expand, and project inputs into learned latent representations.
3. **Dense (Fully Connected) Layer:** Every neuron in layer $l-1$ connects via an independent weight edge to every neuron in layer $l$.
4. **Output Layer:** Terminal transformation projecting final hidden representations into target task dimensions (e.g., continuous scalar, probability distribution).

---

### 4. Activation Functions and the Mathematical Necessity of Nonlinearity

#### The Collapse of Linear Cascades
A neuron consists of a linear dot product followed by an **activation function** $f(\cdot)$:

$$a = f\left(\mathbf{w}^T \mathbf{x} + b\right)$$

If $f(\cdot)$ is linear ($f(z) = c \cdot z$), any depth of stacked layers collapses mathematically into a single linear transformation:

$$\mathbf{h}_1 = \mathbf{W}_1 \mathbf{x} + \mathbf{b}_1$$

$$\mathbf{h}_2 = \mathbf{W}_2 \mathbf{h}_1 + \mathbf{b}_2 = \mathbf{W}_2 (\mathbf{W}_1 \mathbf{x} + \mathbf{b}_1) + \mathbf{b}_2 = (\mathbf{W}_2 \mathbf{W}_1)\mathbf{x} + (\mathbf{W}_2 \mathbf{b}_1 + \mathbf{b}_2) = \mathbf{W}' \mathbf{x} + \mathbf{b}'$$

Without nonlinear activations, a 100-layer deep neural network has no greater representational capacity than a basic linear regression model. Nonlinearity enables networks to construct curved, non-convex decision boundaries and approximate complex arbitrary functions.

#### Core Activation Functions

```
          Sigmoid                           ReLU
      ▲                                 ▲
  1.0 │          .---               4.0 │            /
      │        /                        │           /
  0.5 │       /                     2.0 │          /
      │      /                          │         /
  0.0 └───--'─────────►             0.0 └────────/────►
          0.0                               0.0
   σ(z) = 1 / (1 + e⁻ᶻ)               f(z) = max(0, z)
```

1. **Rectified Linear Unit (ReLU):**
   $$f(z) = \max(0, z)$$
   * **Behavior:** Outputs $0$ for negative inputs; passes positive inputs linearly.
   * **Properties:** Computationally cheap (single conditional check), avoids vanishing gradient saturation in the positive domain, and induces biological-like sparse activation. It is the universal standard for hidden layers.
2. **Sigmoid:**
   $$\sigma(z) = \frac{1}{1 + e^{-z}}$$
   * **Behavior:** Smooth S-curve mapping $(-\infty, \infty)$ to $(0, 1)$.
   * **Properties:** Saturates at extreme positive and negative values (vanishing gradients). Primarily reserved for binary classification output layers.
3. **Softmax (Multinomial Extension):**
   $$\text{Softmax}(z_i) = \frac{e^{z_i}}{\sum_{j=1}^C e^{z_j}}$$
   * **Behavior:** Normalizes a vector of $C$ unconstrained real numbers (logits) into a probability distribution where $\sum P_i = 1$. Used for multi-class classification outputs.

#### Activation Selection Heuristic
* **Hidden Layers:** Default to **ReLU** (or variants such as GELU/Leaky ReLU).
* **Output Layer:** Dictated strictly by the problem schema:
  * *Unbounded continuous value (Regression):* Linear activation ($f(z) = z$).
  * *Binary probability (Classification):* Sigmoid ($\sigma(z)$).
  * *Mutually exclusive multi-class probability (Categorical):* Softmax.

---

### 5. Parameter Mechanics and Calculation Heuristics

To verify neural network comprehension, engineers must calculate parameter counts directly from structural specifications.

```
INPUT LAYER               HIDDEN LAYER (ReLU)               OUTPUT LAYER (Sigmoid)
 (Dimension: 2)              (Dimension: 3)                     (Dimension: 1)

     x₁ ──────────┬──────────────► [ h₁ ] ──────────┐
                  │ \          /                    │
                  │   \      /                      │
                  │     \  /                        │
                  ▼       X                         ├──► [ ŷ ] ──► Probability
                  │     /  \                        │
                  │   /      \                      │
                  │ /          \                    │
     x₂ ──────────┴──────────────► [ h₂ ] ──────────┤
                  │                                 │
                  └──────────────► [ h₃ ] ──────────┘
                  
     Biases:                        b₁⁽¹⁾, b₂⁽¹⁾, b₃⁽¹⁾                 b⁽²⁾
```

#### Parameter Counting Formula
For any fully connected transition from an input layer with $N$ nodes to a subsequent layer with $M$ nodes:

$$\text{Parameters} = \underbrace{(N \times M)}_{\text{Weights } (\mathbf{W})} + \underbrace{M}_{\text{Biases } (\mathbf{b})}$$

#### Concrete Parameter Walkthrough
Consider the 2-input, single hidden layer (3 neurons), 1 binary output network from the lecture:
* **Layer 1 (Input $\to$ Hidden):**
  * $N = 2$ inputs ($x_1$: GPA, $x_2$: Experience)
  * $M = 3$ hidden neurons ($h_1, h_2, h_3$)
  * Weights: $2 \times 3 = 6$
  * Biases: $3$
  * Subtotal: $6 + 3 = 9$ parameters
* **Layer 2 (Hidden $\to$ Output):**
  * $N = 3$ hidden activations ($a_1, a_2, a_3$)
  * $M = 1$ output neuron ($y$)
  * Weights: $3 \times 1 = 3$
  * Biases: $1$
  * Subtotal: $3 + 1 = 4$ parameters
* **Total Trainable Parameters:** $9 + 4 = 13$

#### Feedforward Mathematical Flow
For a specific input vector $\mathbf{x} = [x_1, x_2]^T$:
1. **Hidden layer pre-activations ($z_j^{(1)}$):**
   $$z_j^{(1)} = w_{j1}^{(1)} x_1 + w_{j2}^{(1)} x_2 + b_j^{(1)}, \quad \text{for } j \in \{1, 2, 3\}$$
2. **Hidden layer activations ($a_j^{(1)}$):**
   $$a_j^{(1)} = \max\left(0, z_j^{(1)}\right)$$
3. **Output pre-activation ($z^{(2)}$):**
   $$z^{(2)} = w_1^{(2)} a_1^{(1)} + w_2^{(2)} a_2^{(1)} + w_3^{(2)} a_3^{(1)} + b^{(2)}$$
4. **Final prediction ($\hat{y}$):**
   $$\hat{y} = \sigma\left(z^{(2)}\right) = \frac{1}{1 + \exp\left(-\left(\sum_{j=1}^3 w_j^{(2)} \max\left(0, \mathbf{w}_j^{(1)T}\mathbf{x} + b_j^{(1)}\right) + b^{(2)}\right)\right)}$$

Even in a network with only 13 parameters, the explicit algebraic formulation reveals composite piecewise-linear non-convex transformations far richer than linear regression.

---

### 6. Architectural Degrees of Freedom

When designing a deep neural network, structural attributes divide into fixed constraints vs. engineering hyperparameters:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        ARCHITECTURAL CHOICES                           │
├───────────────────────────────────┬────────────────────────────────────┤
│   Fixed by Problem Formulation    │      Engineered Hyperparameters    │
├───────────────────────────────────┼────────────────────────────────────┤
│ • Input dimensions ($k$)          │ • Network Depth (number of layers) │
│ • Output dimensions ($C$)         │ • Network Width (neurons per layer)│
│ • Output activation (task schema) │ • Hidden layer activations (ReLU)  │
│ • Loss function (task type)       │ • Regularization (Dropout rate)    │
│ • Training data labels (ground    │ • Optimization algorithm (Adam,    │
│   truth supervision)              │   learning rate schedule)          │
└───────────────────────────────────┴────────────────────────────────────┘
```

#### Taxonomy of Neural Architectures
* **Feedforward Neural Networks (MLP):** Sequential left-to-right information flow without cycle dependencies; canonical baseline for tabular data and general representation layers.
* **Convolutional Neural Networks (CNNs / ResNet):** Enforce spatial locality and translation invariance via weight sharing; superseded human performance on ImageNet classification.
* **Recurrent Neural Networks (RNNs / LSTMs):** Sequential processing with internal memory states; largely superseded by Transformers due to parallelization constraints.
* **Transformers:** Self-attention based architectures modeling all-to-all token relationships; current standard across both natural language processing and multimodal foundation models.

---

## Conclusion

Deep learning transforms computational intelligence by automating representation extraction. Where classical machine learning is constrained by structured tables and human feature engineering, deep neural networks ingest raw, high-dimensional unstructured data directly. By interleaving linear matrix operations with simple nonlinear activation functions (ReLU), networks build expressive, layered feature hierarchies. 

For engineers and system architects, neural networks shift the design effort from writing brittle procedural heuristics to configuring architectural topology—depth, width, activations, and loss functions—allowing automated gradient-based optimization to solve complex perceptual and generative tasks.
