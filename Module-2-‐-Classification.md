
## Decision Tree Induction ##

Decision Tree Induction in classification is a supervised learning algorithm used to build a model (a decision tree) that predicts the class or category of a target variable based on several input features.


### 1. What is a Decision Tree?

A decision tree is a flowchart-like structure where:
*   An internal node represents a "test" on an attribute (e.g., is outlook sunny?).
*   Each edge represents the outcome of the test.
*   A leaf node (or terminal node) represents a class label (the decision or prediction).
*   The root node is the topmost node, representing the entire dataset.

The goal is to create a tree that allows us to predict the class of a new data point by traversing the tree from the root node down to a leaf node, following the path dictated by the attribute values of the data point.

- Advantages of Decision Tree Induction

  - Interpretability and Explainability: Trees are easy to understand and visualize, often referred to as "white-box" models. The decision path can be traced and explained.

- Disadvantages of Decision Tree Induction

  - Greedy Approach: The greedy nature of the attribute selection (choosing the best split at each step) does not guarantee a globally optimal tree.

  - Bias towards Dominant Classes: If the dataset is imbalanced, the tree might be biased towards the majority class.


### 2. The Induction Process (How it Works)

Decision tree induction algorithms employ a greedy, top-down, recursive, divide-and-conquer strategy to build the tree.

Key steps:

#### a. Start with the Root Node
The process begins with the entire training dataset at the root node.

#### b. Attribute Selection Measure (Splitting Criterion)
At each node, the algorithm needs to decide which attribute to split on to best partition the data. The goal is to choose an attribute that creates the "purest" possible child nodes. Purity refers to how homogeneous the child nodes are with respect to the target class.  The most common measure is **Information Gain**.

**Information Gain:**

Information Gain is based on the concept of entropy, which measures the impurity or disorder of a set of examples. A perfectly homogeneous set (all belonging to the same class) has an entropy of 0. A set with equal numbers of examples for all classes has maximum entropy.

 - **Entropy:** For a given dataset $S$, if $p_i$ is the proportion of examples in $S$ that belong to class $i$, the entropy is calculated as:

   $H(S) = - \sum_{i=1}^{c} p_i \log_2(p_i)$

   where $c$ is the number of classes.

 - **Information Gain:** It measures the expected reduction in entropy caused by partitioning the data according to an attribute $A$.

   $\text{Gain}(S, A) = H(S) - \sum_{v \in \text{Values}(A)} \dfrac{|S_v|}{|S|} H(S_v)$

   where:
   *   $\text{Values}(A)$ is the set of all possible values for attribute \(A\).
   *   $S_v$ is the subset of $S$ for which attribute $A$ has value $v$.
   *   $|S_v|$ is the number of examples in $S_v$.
   *   $|S|$ is the total number of examples in $S$.

    The algorithm selects the attribute with the highest Information Gain among all the attributes in the data sampled as the splittig node.

#### c. Recursive Partitioning
Once the best attribute is selected for a node, the data is split into subsets based on the values of that attribute, and a new child node is created for each subset. This process is then recursively applied to each child node (subset), effectively building subtrees.

#### d. Stopping Conditions
The recursive partitioning stops when one or more of the following conditions are met:
- **Homogeneity**: All samples in a node belong to the same class (perfectly pure node). This node becomes a leaf node with that class label.
- **No Remaining Attributes**: There are no more attributes to split on, but the samples still belong to different classes. The node becomes a leaf node, and its class label is usually determined by the majority class of the samples in that node.


### 3. Overfitting and Pruning

Decision trees can be prone to overfitting, leading to poor generalization on unseen data. To combat this, **pruning** techniques are used:

- **Pre-pruning (Early Stopping)**: Stops the tree growth prematurely by setting conditions like maximum depth, minimum samples per leaf, or minimum improvement in impurity required for a split.
- **Post-pruning:** Builds the full tree first, and then removes branches or nodes that do not contribute significantly to predictive accuracy (often by using a validation set). Common methods include Reduced Error Pruning and Cost Complexity Pruning.


### 4.  Other Metrics of Choosing Attributes as the Splitting Node 

**Gini Impurity:**

Gini Impurity measures the likelihood of making a classification error if we randomly picked an item from a set and then guessed its class randomly based on the proportions within that set. The goal of the decision tree is to create splits that reduce this chance of error as much as possible.

- **Gini Impurity**: 

  $Gini(S) = 1 - \sum_{i=1}^{c} (p_i)^2$

  For a given dataset $S$ and $p_i$ being the proportion of examples belonging to class $i$

  Note: 
  
  $p_i$ is the probability of randomly pick an instance from the set belonging to the class 

  $p_i$ will also be the probability of guessing for the class when guessing randomly based on the proportions of the class in the set

  $p_i \cdot p_i =p_i^2$ will then be the probability of the guess is correct.

A lower Gini Impurity (i.e. a larger $p_i$) indicates higher purity.  When splitting on an attribute, the Gini impurity of the split is calculated as the weighted average of the Gini impurities of the resulting child nodes. The attribute that results in the lowest weighted Gini impurity (or highest Gini Gain) is chosen.  

&nbsp;  
**Gain Ratio** - to address flaw of Information Gain

Information Gain has a bias towards attributes with a large number of distinct values (An extreme example would be the ID number attribute.  ID number have very high gain as each ID is unique, therefore its class is always pure.  But ID number is not useful for generalization). **Gain Ratio** addresses this by normalizing Information Gain using a "split information" term, which considers the number and size of branches.

$GainRatio(S, A) = \dfrac{InformationGain(S, A)}{SplitInfo(S, A)}$

$SplitInfo(S, A) = -\sum_{v \in Values(A)} \dfrac{|S_v|}{|S|} \log_2\left(\dfrac{|S_v|}{|S|}\right)$

If an attribute creates many small distinct branches (like ID number), $|S_v|$ will be small. Then $\dfrac{|S_v|}{|S|}$ for each $v$ will be small, and the "Split Information" will be high. As a result $GainRatio$ will be small, not favoring using the attribute as the splitting node.

If an attribute creates a few large, relatively even branches (e.g., Gender with 'Male'/'Female'), then "Split Information" will be lower.  This means the attribute is dividing the data into a manageable number of substantial subset, favoring choosing the attribute as the splitting node. 
  


## Navie Bayes Classifier ##

The Naive Bayes Classifier is based on Bayes' Theorem and operates under a "naive" assumption of conditional independence among features.

### 1. Bayes' Theorem

Bayes' Theorem:

$P(A|B) = \dfrac{P(B|A) * P(A)}{P(B)}$

Where:
- $P(A|B)$: **Posterior Probability** - The probability of event A happening given that event B has happened. 

- $P(B|A)$: **Likelihood** - The probability of event B happening given that event A has happened.

- $P(A)$: **Prior Probability** - The initial probability of event A happening, before considering any evidence.

- $P(B)$: **Evidence** - The probability of event B happening.

### 2. Applying to Classification

For classification, we want to find the class `C` that has the maximum posterior probability given a set of features $X = \{X_1, X_2, ..., X_n\}$.

So, we want to calculate:
$P(\text{Class}|X_1, X_2, ..., X_n) = \dfrac{P(X_1, X_2, ..., X_n|\text{Class}) * P(\text{Class})}{P(X_1, X_2, ..., X_n)}$

Since $P(X_1, X_2, ..., X_n)$ (the evidence) is constant for all classes, we can ignore it for classification purposes (we're only interested in comparing numerators to find the maximum). 

Our goal simplifies to:

$\text{Class} = \text{argmax}_{\text{Class}} [P(X_1, X_2, ..., X_n|\text{Class}) * P(\text{Class})]$

### 3. The "Naive" Assumption

Here's where the "Naive" part comes in. Calculating $P(X_1, X_2, ..., X_n|\text{Class})$ directly for many features can be computationally very expensive or even impossible due to data sparsity (you might not have enough examples for every combination of features).

Naive Bayes simplifies this by making a **Strong Assumption**: _all features are **conditionally independent** of each other given the class._

What does this mean? It means the presence or absence of a particular feature does not affect the presence or absence of any other feature, *given the class*.  If you fix or know the state of $C$ (Class), then $A$ and $B$ become independent of each other. The relationship between $A$ and $B$ is "explained away" or "blocked" by $C$.  Mathematically, it is assumed that:

$P(A, B | C) = P(A | C) \cdot P(B | C)$

Equivalently the assumption also means, $P(A | B, C) = P(A | C)$ (Knowing B gives no more info about A once C is known)

And, $P(B | A, C) = P(B | C)$ (Knowing A gives no more info about B once C is known)

So, according to the naive assumption:

$P(X_1, X_2, ..., X_n|\text{Class}) = P(X_1|\text{Class}) * P(X_2|\text{Class}) * ... * P(X_n|\text{Class})$

Or, more compactly:

$P(X_1, X_2, ..., X_n|\text{Class}) = \prod_{i=1}^{n} P(X_i|\text{Class})$

This assumption is often unrealistic in real-world scenarios (e.g., in weather prediction, "sunny" and "high temperature" are often correlated). However, despite this simplifying assumption, Naive Bayes often performs surprisingly well in practice. This is because it doesn't need to estimate the probabilities perfectly, but rather to rank them correctly for classification.

### 4. The Naive Bayes Classification Rule

Substituting the naive assumption back into our simplified classification goal, we get the below, the predicted class of a new data will be the class with the highest posterior probability.

$Class = argmax_{Class} [ \prod\limits_{i=0}^n P(X_i|\text{Class}) * P(\text{Class})]$


- **Zero-Frequency Problem:** If a categorical feature value doesn't appear with a particular class in the training data, it will make the whole producto of $\prod\limits_{i=0}^n P(X_i|\text{Class})$ be zero. In this situation, a small "pseudo-count" of $\alpha=1$ (known as **Laplace (add-1) Smoothing**) to all feature counts of the data/observation. This ensures that no probability ever becomes exactly zero. [**Laplace Smoothing**, $\alpha=1$, is a special case of **Lidstone Smoothing** where $\alpha$ is a small positive number, usually smaller than 1, as a regularization parameter to regulate overfitting.]

Lidstone Smoothing:

$P(X_i = v | \text{Class}_k) = \dfrac{\text{count}(X_i=v, \text{Class}_k) + \alpha}{N_k + (\alpha \cdot N_i) }$ 

Laplace (add-1) Smoothing ($\alpha=1$):

$P(X_i = v | \text{Class}_k) = \dfrac{\text{count}(X_i=v, \text{Class}_k) + 1}{N_k + (1 \cdot N_i) }$ 


Where
- $X_i=v$: The $i$-th feature takes on a specific value $v$.

- $\text{Class}_k$: The $k$-th class label.

- $N_k$: The total number of observation.

- $N_i$: The total number of possible distinct values that the feature $X_i$ can take.


## Bayesian Belief Network (Bayes Net) ##

Example:

```
         Rain----------->Sprinkler
          |                 |               
          |                 |               
          |                 | 
          └-->Grass Wet <---┘
```

$P(Rain)$ Conditional Probability Table (CPT)

<table>
  <thead>
    <tr>
      <th colspan="2" style="border: 1px solid black; padding: 8px; text-align: center;">Rain</th>
    </tr>
    <tr>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">T</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">F</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.3</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.7</td>
    </tr>
  </tbody>
</table>


$P(Sprinkler|Rain)$ Conditional Probability Table (CPT)
<table>
  <thead>
    <tr>
      <th rowspan="2" style="border: 1px solid black; padding: 8px; text-align: center;">Rain</th>
      <th colspan="2" style="border: 1px solid black; padding: 8px; text-align: center;">Sprinkler</th>
    </tr>
    <tr>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">T</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">F</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">T</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.1</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.9</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">F</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.5</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.5</td>
    </tr>
  </tbody>
</table>


$P(Grass|Sprinkler,Rain)$ Conditional Probability Table (CPT)
<table>
  <thead>
    <tr>
      <th colspan="2" style="border: 1px solid black; padding: 8px; text-align: center;"></th>
      <th colspan="2" style="border: 1px solid black; padding: 8px; text-align: center;">Grass Wet</th>
    </tr>
    <tr>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Rain</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">Sprinkler</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">T</th>
      <th style="border: 1px solid black; padding: 8px; text-align: center;">F</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">T</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">T</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.99</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.01</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">T</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">F</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.9</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.1</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">F</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">T</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.8</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.2</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">F</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">F</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">0.0</td>
      <td style="border: 1px solid black; padding: 8px; text-align: center;">1.0</td>
    </tr>
  </tbody>
</table>

The above Bayesian Belief Network (Bayes Net) and associated CPTs model the probabilistic relationships between three variables: **Rain**, **Sprinkler**, and **Grass Wet**. Each node represents a variable, and the arrows represent direct probabilistic dependencies. The  Conditional Probability Tables (CPTs) of each node quantify these relationships.

### 1. Nodes (Variables)

*   **Rain:** A binary variable indicating whether it is raining (T for True, F for False).
*   **Sprinkler:** A binary variable indicating whether the sprinkler is on (T for True, F for False).
*   **Grass Wet:** A binary variable indicating whether the grass is wet (T for True, F for False).

### 2. Edges (Dependencies)

The arrows indicate "causal" or influential relationships. A node's probability depends on its "parent" nodes.  The Nodes and the Edges in a Bayesian Belief Network formed a directed acyclic graph (DAG).

*   **Rain → Sprinkler:** The probability of the sprinkler being on depends on whether it's raining. This suggests that the decision to turn on the sprinkler is influenced by the weather.
*   **Rain → Grass Wet:** The probability of the grass being wet depends on whether it's raining. This is a direct physical effect.
*   **Sprinkler → Grass Wet:** The probability of the grass being wet also depends on whether the sprinkler is on. This is another direct physical effect.

Notice that "Grass Wet" has two parents ("Rain" and "Sprinkler"), meaning its state is influenced by both. "Rain" has no parents, indicating it's an independent or "root" cause in this specific model.

### 3. Conditional Probability Tables (CPTs)

These tables specify the probabilities of each variable, given the states of its parents.

*   **P(Rain): Prior Probability of Rain**
    *   *Interpretation:* This is the baseline probability of rain in this environment, without any other information.

*   **P(Sprinkler | Rain): Conditional Probability of Sprinkler given Rain**
    *   This table tells us the likelihood of the sprinkler being on or off, depending on whether it's raining.
        *   *Interpretation:* People are unlikely to use the sprinkler when it's raining.
        *   *Interpretation:* If it's not raining, the sprinkler is equally likely to be on or off.

*   **P(Grass Wet | Rain, Sprinkler): Conditional Probability of Grass Wet given Rain and Sprinkler**
    *   This table shows the likelihood of the grass being wet or dry, depending on the combined states of Rain and Sprinkler.
        *   *Interpretation:* This last row implies that rain and sprinkler are the *only* causes for the grass to be wet that this model considers. If both are absent, the grass must be dry.

### How to Use/Interpret the Network as a Whole

This Bayesian Belief Network allows you to:

1.  **Calculate Joint Probabilities:** You can compute the probability of any combination of events (e.g., P(Rain=T, Sprinkler=T, Grass Wet=T)) by multiplying the relevant CPT entries. The full joint probability distribution can be factored as:


    `P(Rain, Sprinkler, Grass Wet) = P(Rain) * P(Sprinkler | Rain) * P(Grass Wet | Rain, Sprinkler)`

    The above joint probability distribution for a Bayesian Belief Network (BBN) is based on the graph's structure, specifically its directed acyclic nature and the concept of conditional independence.

    The general formula for the joint probability distribution over all variables $X_1, X_2, \ldots, X_n$ in a Bayesian Network is:

    $P(X_1, X_2, \ldots, X_n) = \prod_{i=1}^{n} P(X_i | \text{Parents}(X_i))$ Where $\text{Parents}(X_i)$ denotes the set of parent nodes of $X_i$ in the network.

    This factorization is valid because of a fundamental property of Bayesian Networks, often called the local Markov property or Markov condition: Each variable (node) in a Bayesian Network is conditionally independent of its non-descendants given its parents.

    Let's break down how this simplifies the general chain rule of probability:

    The general chain rule of probability for any set of variables, regardless of dependencies, states that:

    $P(X_1, X_2, \ldots, X_n) = P(X_1) * P(X_2 | X_1) * P(X_3 | X_1, X_2) * \ldots * P(X_n | X_1, \ldots, X_{n-1})$



2.  **Perform Inference (Probabilistic Reasoning):** This is the main power of BBNs. Such as :
    *   **Predict:** Given causes, predict effects 
        (e.g., "If it rains, how likely is the grass wet? $P(\text{Grass Wet = True} | \text{Rain = True})$").

        Applying the conditional probability definition, 

        $P(\text{Grass Wet = T} | \text{Rain = T}) = \dfrac{P(\text{Grass Wet = T, Rain = T})}{P(\text{Rain = T})}$.

        We need to calculate two parts:
        1.  $P(\text{Rain = T})$
        2.  $P(\text{Grass Wet = T, Rain = T})$


        **Step 1: Find $P(\text{Rain = T})$**

        It can be read direclty from the CPT for `Rain`:

        $P(\text{Rain = T}) = 0.3$

        **Step 2: Calculate $P(\text{Grass Wet = T, Rain = T})$**

        To find this joint probability, we need to consider all possible states of the `Sprinkler` variable, since it's involved in the relationships with `Rain` and `Grass Wet`. We will sum over its states (True and False).

        $P(\text{Grass Wet = T, Rain = T}) = P(\text{Grass Wet = T, Rain = T, Sprinkler = T}) + P(\text{Grass Wet = T, Rain = T, Sprinkler = F})$

        Now, we use the joint probability factorization formula for the Bayesian Net:

        $P(R, S, G) = P(R) \cdot P(S | R) \cdot P(G | R, S)$

        **Calculate $P(\text{Grass Wet = T, Rain = T, Sprinkler = T})$**

        Using the factorization formula of our Bayes Net:
        $P(\text{G=T, R=T, S=T}) = P(\text{R=T}) \cdot P(\text{S=T} | \text{R=T}) \cdot P(\text{G=T} | \text{R=T, S=T})$

        Look up the values from the CPTs:

        $P(\text{G=T, R=T, S=T}) = 0.3 \cdot 0.1 \cdot 0.99 = 0.0297$

        **Calculate $P(\text{Grass Wet = T, Rain = T, Sprinkler = F})$**

        Using the factorization formula of our Bay net:
        $P(\text{G=T, R=T, S=F}) = P(\text{R=T}) \cdot P(\text{S=F} | \text{R=T}) \cdot P(\text{G=T} | \text{R=T, S=F})$

        Look up the values from the CPTs

        $P(\text{G=T, R=T, S=F}) = 0.3 \cdot 0.9 \cdot 0.9 = 0.243$

        **Sum to get $P(\text{Grass Wet = T, Rain = T})$:**

        $P(\text{Grass Wet = T, Rain = T}) = P(\text{Grass Wet = T, Rain = T, Sprinkler = T}) + P(\text{Grass Wet = T, Rain = T, Sprinkler = F})$

        $P(\text{Grass Wet = T, Rain = T}) = 0.0297 + 0.243 = 0.2727$


        **Step 3: Calculate the final conditional probability**

        $P(\text{Grass Wet = T} | \text{Rain = T}) = \dfrac{P(\text{Grass Wet = T, Rain = T})}{P(\text{Rain = T})}$

        $P(\text{Grass Wet = T} | \text{Rain = T}) = \dfrac{0.2727}{0.3}$

        $P(\text{Grass Wet = T} | \text{Rain = T}) = 0.909$

## Support Vector Machines (SVM) ##

SVM is a powerful and highly effective classification method that aims to find the optimal boundary between classes.

**1. The Core Idea: The Hyperplane**
The primary goal of an SVM is to find a **hyperplane** (a line in 2D, a plane in 3D, etc.) that best separates the data points of different classes in the feature space.  Once this hyperplane is found, a new data point is classified based on which side of the plane it falls on.

**2. Finding the Optimal Hyperplane: Maximum Margin**
For a given dataset, multiple hyperplanes might be able to separate the classes. SVM seeks the single best one by using the **maximum margin principle**.

*   **Margin:** The distance between the hyperplane and the nearest data points from either class. It acts as a "buffer zone."
*   **Why a Maximum Margin?** A larger margin creates a more robust and stable classifier, making it less susceptible to errors caused by noise or slight variations in the data.
*   The optimal hyperplane is the one that has the largest possible margin.

**3. The Role of Support Vectors**
*   **Definition:** The **support vectors** are the specific data points that lie exactly on the edges of the margin.
*   **Importance:** These points are critical because they alone "support" or define the position and orientation of the maximum margin hyperplane. If any other data point were removed, the hyperplane would not change. This is what gives the method its name: **Support Vector** Machine.

**4. Handling Non-Linear Data: The Kernel Trick**
A key challenge is that most real-world data is not **linearly separable** (i.e., you cannot draw a single straight line/plane to separate the classes).
*   **Conceptual Solution:** Project the data from its original, lower-dimensional space into a much higher-dimensional space where it *becomes* linearly separable.
*   **The Problem:** This transformation can be computationally very expensive.
*   **The "Kernel Trick":** SVM uses a clever mathematical shortcut. Instead of actually transforming the data, a **kernel function** can be applied to the data in its original space. This function calculates the dot products between data points *as if* they were in the higher-dimensional space. This provides the power of the high-dimensional transformation without the computational cost, making SVMs both powerful and efficient.



## Neural Networks ##

A Neural Network is a machine learning model inspired by the structure of the human brain. It is composed of interconnected layers of "neurons" or units.

*   **Structure:**
    *   **Input Layer:** Receives the initial data (observed values).
    *   **Hidden Layers:** One or more layers that perform transformations on the data. The number of layers and units per layer defines the network's architecture.
    *   **Output Layer:** Produces the final result, such as a classification label.

*   **Connections:** Units between layers are connected by weighted links. These weights are adjusted during training to improve the model's accuracy.

### **How Neural Networks Learn**

The learning process involves two main phases:

1.  **Feed-Forward:** Input data is passed forward through the network, from the input layer to the output layer. At each neuron, a weighted sum of inputs from the previous layer is calculated and passed through an **activation function**. This function determines the neuron's output, which is then fed to the next layer.

2.  **Backpropagation:** After the feed-forward pass, the network's output is compared to the correct label from the training data to calculate an error. This error is then propagated backward through the network, from output to input. As the error moves backward, the weights of the connections are adjusted to minimize the error. This iterative process "tunes" the network to make correct predictions.

### **The Rise of Deep Neural Networks (DNNs)**

DNNs are neural networks with many hidden layers (i.e., they are "deep"). Their recent explosion in popularity and success is attributed to three key factors:

1.  **Data:** The availability of massive datasets for training.
2.  **Computation:** Advances in computing power (e.g., GPUs) that can handle the complexity of deep models.
3.  **Models:** Algorithmic improvements and new, more effective network architectures.

### **Example: Convolutional Neural Networks (CNN)**

CNNs are a specialized type of DNN highly effective for image and computer vision tasks.

*   **Key Operations:**
    *   **Convolution:** Applying a filter (or window) across an image to extract specific features (e.g., edges, textures).
    *   **Pooling:** Down-sampling or aggregating feature information to reduce complexity and focus on the most important signals (e.g., **max pooling** takes the maximum value from a region).

*   **Typical Structure:** CNNs often alternate between convolution and pooling layers before feeding the result into a fully connected layer for final classification.

### **Active Areas of Research**

*   **Regularization:** Techniques to prevent overfitting and improve model generalization.
*   **Activation Functions:** Developing more effective functions for neuron activation.
*   **Attention Mechanisms:** Allowing the model to focus on the most relevant parts of the input data, mimicking human attention.


## Ensemble Methods ##

Ensemble methods are an approach that sits on top of individual classification models. Instead of relying on a single model, the core idea is to build multiple models and combine their predictions to make a more robust classification decision. This leverages the "joint wisdom" of multiple models, similar to how a patient might consult several doctors to get a more reliable diagnosis.

There are two main categories of ensembling discussed:

1.  **Bagging (Bootstrap Aggregating)**:
    *   **Core Principle**: This method treats all models as equally important, giving them equal weight in the final decision.
    *   **Process**: Multiple models are created by training each one on a different random sample (with replacement) of the original training data.
    *   **Decision Making**: The final classification is typically determined by a simple **majority vote**. For instance, if five models are built and four classify an object as "Class A," that becomes the final decision.

2.  **Boosting**:
    *   **Core Principle**: This method assigns different weights to the models based on their performance, rather than treating them equally.
    *   **Process**: Boosting builds models sequentially. It focuses on the data points that were misclassified by previous models by giving these "harder" cases a higher weight. This forces the next model in the sequence to pay more attention to correcting these specific errors.
    *   **Decision Making**: The final prediction is a weighted vote. Models with lower error rates are given more influence in the final decision, analogous to trusting the opinion of a more experienced medical specialist more than others.


## Model Evaluation ##

Model evaluation is crucial for comparing the performance of different classification methods and selecting the most appropriate one for a given scenario. The fundamental principle is the **hold-out method**, where a portion of the dataset is kept separate for testing the model, ensuring the evaluation is done on data the model has not seen during training.

### **Data Splitting Techniques**

To create separate training and testing sets, several techniques are used:

1.  **Simple Split (Hold-out):** The dataset is divided into a fixed ratio, such as 80% for training and 20% for testing.
2.  **k-Fold Cross-Validation:** The dataset is partitioned into *k* equal-sized subsets (folds). The process is run *k* times, with each run using one fold for testing and the remaining *k-1* folds for training. This provides a more robust evaluation by using the entire dataset for both training and testing across the different runs.
3.  **Bootstrapping:** This involves sampling the dataset *n* times (where *n* is the number of objects) *with replacement*. This process typically results in a training set containing about 63.2% of the original objects, with the remaining unselected objects forming the test set.

### **Evaluation Metrics and the Confusion Matrix**

Once a model is trained, its performance on the test set is typically measured using a **confusion matrix**. For a binary classification problem (e.g., "yes" or "no"), the matrix compares the actual class labels to the model's predicted labels, resulting in four outcomes:

<table class="confusion-matrix">
  <tr>
    <td rowspan="2" colspan="2" class="empty-cell"></td>
    <th colspan="2" scope="colgroup" class="main-header">Predicted Class</th>
  </tr>
  <tr>
    <th scope="col">Yes</th>
    <th scope="col">No</th>
  </tr>
  <tr>
    <th rowspan="2" scope="rowgroup" class="main-header" style="vertical-align: middle;">Actual Class</th>
    <th scope="row">Yes</th>
    <td>TP<br>&nbsp;</td>
    <td>FN<br>Type II Error</td>
  </tr>
  <tr>
    <th scope="row">No</th>
    <td>FP<br>Type I Error</td>
    <td>TN<br>&nbsp;</td>
  </tr>
</table>

*   **True Positive (TP):** Correctly predicted as "yes."
*   **True Negative (TN):** Correctly predicted as "no."
*   **False Positive (FP):** Incorrectly predicted as "yes" (a "false alarm", Type I error).
*   **False Negative (FN):** Incorrectly predicted as "no" (a "miss", Type II error).

From this matrix, several key performance metrics are calculated:

*   **Recall (Sensitivity, True Positive Rate):** The proportion of actual positives that were correctly identified: $Recall=\dfrac{TP} {Actual\ Positive}=\dfrac{TP} {TP+FN}$.

*   **Specificity:** The proportion of actual negatives that were correctly identified: $Specificity=\dfrac{TN} {Actual\ Negative}=\dfrac{TN} {TN+FP} $.

*   **Accuracy:** The overall proportion of correct predictions: $Accuracy=\dfrac{(TP + TN)} {All\ Cases}$.

*   **Precision:** The proportion of predicted positives that were actually correct: $Precision=\dfrac{TP} {TP + FP}$.

*   **F1-Score:** The Harmonic means of **Recall** and **Precision**, which penalize both low Recall and low Precision, a high F1-Score ensue both good Recall and Precision: $\text{F1-Score}= 2 \cdot \dfrac{\text{Recall} \cdot \text{Precision}} {\text{Recall} + \text{Precision}}$.

### **Multi-class Classification Evaluation**
In Multi-class Classification, a 1-vs-all approach can be adopted to construct the Confusion Matrix and calculate the evaluation metrics.  In constructing the 1-vs-all Confusion Matrix, correct prediction of class is counted as **Positive** and all incorrectly prediction of class is counted as **Negative**.

In calculating the **overall** metrics of the model we can use either Macro Averaging and Micro Averaging. 

Using Precision as an example for a $K$-class classification:

$$
\text{Macro Precision}= \dfrac{1}{K} \sum_{i=1}^K \text{Precision}_i
$$

$$
\text{Micro Precision}= \dfrac{\sum_{i=1}^K \text{TP}_i} {\sum_{i=1}^K (\text{TP}_i +\text{FP}_i)} 
$$

*   **Macro Averaging** : number of class is used as denominator to calculate the overall average, all classes are equally important.  It is good for evaluation metrics if we want good performance on the metrics that is averaged across all classes (including rare-classes).

*   **Micro Averaging** : each individual prediction is used to calculate the average, mis-classification on rare-class will have little impact on the average if the performance on the dominant class is good.  It is a good metrics if we are interested in the overall performance of the averaged metrics and do no mind the performance of rare-classes is not good.

### **Context is Crucial: Beyond Simple Accuracy**

There is no single metric is universally best. The choice of which metric to prioritize depends heavily on the specific application:

*   **Cost of Errors:** In many real-world scenarios, the consequences of a false positive and a false negative are vastly different. In **fraud detection**, a false negative (missing a fraudulent transaction) is often far more costly than a false positive (flagging a legitimate transaction, which is an inconvenience). A model with higher sensitivity might be preferred even if its precision is lower.

*   **Multi-Class Classification:** In scenarios with more than two classes, such as **activity recognition**, an exact match isn't the only measure of success. Misclassifying a user's activity as a very similar one might be a minor error, while misclassifying it as a completely different type of activity could be a major one. This suggests that errors can be weighted differently based on their severity.

## Model Selection 

### ROC Curve (Receiver Operating Characteristic Curve)

  The ROC curve is a visual tool used to compare models, especially in binary classification tasks.  It provides an **easy visual way to compare models** and select the one with better performance, especially in terms of balancing true positives and false positives.

- **Axes:**
  - **X-axis:** False Positive Rate (FPR)  
    - $False\ Positive\ Rate=\dfrac{FP}{Actual Negative}=\dfrac{FP}{TN+FP}=1-\text{Specificity}$

  - **Y-axis:** True Positive Rate (TPR)  
    - $True\ Positive\ Rate=\dfrac{TP}{Actual Postitive}=\{Precision}$

- **Interpretation:**
  - A good model should have a **low false positive rate** (move towards the left on the X-axis) and a **high true positive rate** (move upwards on the Y-axis).
  - The **ideal ROC curve** goes straight up the Y-axis (TPR = 1, FPR = 0) and then across the top, representing perfect classification (no false positives, all true positives).
  - **Random Classifier:**  
    - Represented by the diagonal line from (0,0) to (1,1).  
    - If a model’s ROC curve is close to this line, it is no better than random guessing.

- **Comparing Models:**
  - Multiple models can be plotted on the same ROC graph.
  - The model with the curve closest to the top-left corner is considered better.


### T-Test on Mean Error

- **Purpose:**  
  - The t-test is a statistical method used to determine if the difference in mean error between two models is **statistically significant** or just due to chance.

  - After running **k-fold cross-validation** on two models, you have k error values for each model.  We want to know if one model is **significantly different/better** than the other, not just by random variation in splitting the folds.

- **Process:**
  1. **Compute Mean Error:**  
     - Calculate the average error and sample variance of error across all k folds for each model.
  2. **Compute t-value:**  
     - The t-value is calculated as the difference in mean errors divided by the square root of the variance (using pairwise comparison across the k folds).
  3. **Degrees of Freedom (v):**  
     - For k-fold cross-validation, degrees of freedom = k - 1 (e.g., for 10-fold, df = 9).
  4. **Significance Level (α):**  
     - Choose a significance level (e.g., 0.05, 0.01).
     - For model comparison, typically a **two-sided test** is used (since we are testing difference).
  5. **Critical Value:**  
     - Use a t-table to find the critical t-value for your degrees of freedom and significance level
  6. **Decision:**  
     - If your computed t-value is **greater than the critical value**, you **reject the null hypothesis** (i.e., the two models’ errors are not from the same distribution).
     - This means the difference in performance is **statistically significant**.

- **Key Points:**
  - The **null hypothesis** is that the error of both models’ is the same (no significant difference).
  - **Rejecting the null hypothesis** means the error of the two model is statistically significantly different.
  - The t-test helps ensure that observed differences are not just due to random chance in the data splits.

