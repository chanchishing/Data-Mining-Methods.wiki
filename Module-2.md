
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