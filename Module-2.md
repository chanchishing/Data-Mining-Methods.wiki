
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

A lower Gini Impurity indicates higher purity.  When splitting on an attribute, the Gini impurity of the split is calculated as the weighted average of the Gini impurities of the resulting child nodes. The attribute that results in the lowest weighted Gini impurity (or highest Gini Gain) is chosen.  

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

Substituting the naive assumption back into our simplified classification goal, we get:

$Class = argmax_{Class} [ \prod\limits_{i=0}^n P(X_i|\text{Class}) * P(\text{Class})]$

### 5. How it Works (Training and Prediction)

**Training Phase:**
1.  **Calculate Prior Probabilities ($P(\text{Class})$):** For each class, simply count how many times it appears in the training data and divide by the total number of training examples.
2.  **Calculate Likelihoods ($P(X_i|\text{Class})$):** For each feature and each class, calculate the probability of that feature's value occurring given that class.
    *   **Categorical Features:** This is done by counting frequencies. E.g., for `Gender` and `Class=Buy`, `P(Gender=Male|Class=Buy)` would be the count of 'Male' customers who 'Buy' divided by the total number of customers who 'Buy'.
    *   **Continuous Features:** Often, a probability distribution is assumed, most commonly a Gaussian (Normal) distribution. For each feature $X_i$ and each class, the mean and standard deviation of $X_i$ for that class are calculated. Then, the probability density function is used to get the likelihood for a new value.

**Prediction Phase:**
1.  For a new, unseen data point with features $\{X_1, ..., X_n\}$:
2.  For each possible class:
    *   Calculate $P(\text{Class}) * \prod_{i=1}^{n} P(X_i|\text{Class})$ using the probabilities learned during training.
3.  The class that yields the highest value from this calculation is the predicted class for the new data point.

### 6. Types of Naive Bayes Classifiers

Different types exist depending on the distribution assumption for the likelihoods $P(X_i|\text{Class})$:

*   **Gaussian Naive Bayes:** Assumes features follow a Gaussian (normal) distribution. Used for continuous data.
*   **Multinomial Naive Bayes:** Used for discrete counts (e.g., word counts in text classification). Popular for spam filtering.
*   **Bernoulli Naive Bayes:** Used for binary features (e.g., whether a word appears in a document or not).

### 7. Advantages of Naive Bayes

*   **Simple and Fast:** Easy to implement and computationally efficient for both training and prediction.
*   **Scalable:** Performs well with large datasets and high-dimensional features.
*   **Good for Text Classification:** Particularly effective in natural language processing tasks like spam detection and sentiment analysis due to the nature of word frequency data.
*   **Handles Missing Data:** Can naturally handle missing values by simply ignoring the corresponding terms in the product calculation.
*   **Performs well with small training data:** Can still yield good results even with a relatively small amount of training data compared to more complex models.

### 8. Disadvantages of Naive Bayes

*   **"Naive" Assumption:** The strong independence assumption often doesn't hold true in real-world data, which can sometimes limit its accuracy.
*   **Zero-Frequency Problem:** If a categorical feature value doesn't appear with a particular class in the training data, its likelihood will be zero. This can cause the entire posterior probability for that class to become zero. (This is usually addressed using **Laplace Smoothing** or Lidstone smoothing, where a small "add-one" count is added to all probabilities).
*   **Poor Probability Estimator:** While it's great for classification (predicting the most likely class), the actual probability values it outputs might not be accurate or well-calibrated.

---

In essence, Naive Bayes Classifier is a probabilistic approach to classification that leverages Bayes' theorem with a crucial (and sometimes unrealistic) independence assumption to make it computationally feasible and surprisingly effective for many real-world problems.