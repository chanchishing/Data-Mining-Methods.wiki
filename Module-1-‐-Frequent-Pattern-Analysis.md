## Frequent Pattern Analysis ##

- Frequent itemset
- Frequent sequence
- Frequent structure
- Association rules
- Correlation analysis

- Patterns: itemsets, sequence, structure
- Rules: associations, correlations, gradients
- Dimensions: binary, categorical, quantitive
- Meta-rule guided mining: use expert domain knowledge to look for rules and patterns

### Frequent Pattern Analysis Terminology ### 

- **Itemset**: Set of item that are in the same transaction (e.g. brought together)

- **Support** of a itemset: Probability of the itemset appears in all transaction

- **Support Count** of a itemset: No. of transaction that the itemset appears in all the  transaction

- **Min-support**: the support threshold that a itemset/pattern is considered frequent 

- **Closed pattern/itemset** $X$: An itemset/pattern $X$ is a closed pattern/itemset if there is no super-pattern/set $Y \supset X$ with the same support.  Note adding an item to an itemset can never increase its support. The support of a superset is always less than or equal to the support of its subset ($support(Y) \le support(X) \text{ for any } Y  \subset X$).  In other words, we cannot add item to a closed itemset without reduce its support.

- **Max-pattern**: A frequent itemset is maximal, if none of its (immediate) supersets is frequent (or, it also means, a frequent itemset/pattern that cannot be extended further (by adding item into it) and still considered frequent)

*** 

**Example**

Min-support:3

A:3 AB:3 ABC:2

A&nbsp;&nbsp;&nbsp;&nbsp;Frequent-item
  
AB&nbsp;&nbsp;Frequent-item, Closed-item , Max-item

***

Min-support:2

A:3 AB:3 ABC:2

A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Frequent-item

AB&nbsp;&nbsp;&nbsp;&nbsp;Frequent-item, Closed-item

ABC&nbsp;&nbsp;Frequent-item, Closed-item, Max-item

***

Min-support:2

A:3 AB:3 ABC:2 ABCD:2

A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Frequent-item

AB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Frequent-item, Closed-item

ABC&nbsp;&nbsp;&nbsp;&nbsp;Frequent-item 

ABCD&nbsp;&nbsp;Frequent-item, Closed-item, Max-item

***

## Frequent Pattern Mining ##

- **Brute force approach** (The no. of possible itemset combination for 100 items is enormous, it is impossible to mine all possible pattern one by one)
 
  $${100 \choose 1} + {100 \choose 2} + \cdots + {100 \choose 100}= 2^{100} -1$$


- **Apriori Algorithm**

  Since the superset of an infrequent pattern cannot be frequent (due to support is always the same or decreasing if we add item to an itemsest), the Apriori Algorithm make use of this fact to greatly reduce (prune) the no. of patterns to mine.


  1. Level 1 (L1): Scan the database once to find all frequent unit-length itemset [1-itemsets] (e.g., {Milk}, {Bread}). Discard all infrequent items.

  2. Level 2 (L2): Generate candidate 2-itemsets only from the frequent items in L1. This is the first major pruning step. If {Diapers} was not in L1, you will never even consider creating a candidate like {Milk, Diapers}. Then, scan the database to find which of these candidates are actually frequent.
 
  3. Level 3 (L3): Generate candidate 3-itemsets by self-joining the frequent 2-itemsets in L2 (if they share the first 2 items) [assume item in itemset is sorted].  A 3-itemsets candidate is only kept if all of its 2-itemset subset combination are frequent, otherwise the candidate is pruned.  Scan the database again to find if the pruned candidates is frequent or not, frequent.

  4. ...and so on, until no more frequent itemsets can be found.


  - Apriori Algorithm Improvements

    - **Partitioning**: Prantition the transaction database into partitions, a frequent itemset must be frequent in at least one partition. Let's say if an itemset {Milk, Bread} appears in 5% of all transactions globally, it's impossible for it to appear in less than 5% of transactions in every single partition. It has to "pull its weight" somewhere.  In addition, partitioning, also open the possibility of parallel processing.

    - **Sampling**: assumption that a sample, if chosen randomly, will be reasonably representative of the entire dataset.  Run Apriori on the sampe use the results to make an educated guess about the frequent itemsets in the entire database.

    - **Transaction Reduction**: remove transaction that doesn't contain any frequent item discovered, as these transaction won't contain any frequent item with more number of items.

    - **Support Counting using Hash Tree**: After generating the candidate itemsets, create a hash tree with depth equal to the no. of items in the candidate itemset and holding all candidate itemset at the leave nodes of the hash tree  (i.e. the depth of the hash tree is equal to k, if we are counting support for candidates of a k-itemset.  

       For example: 

       - We are creating a hash tree with 3 branches to count support for candidates of 4-itemset, we will create a hash tree with 4 levels.)  

       - Assuming our hash function is the remainder of item id divided by 3.  

       - For all the candidates of the 4-itemset, we divide the first item's id of a candidate by 3 to determine which branch to put the candidate and repeat the process for the 2nd item of the candidate to determine the the 2nd branch level and then repeat the process for all the 4 items of the candidate for the position of 3rd and 4th level of the tree

       - After the hash tree is constructed, for each transaction we generate all the possible combination of 4-itemset from transaction and then for each combination we use the same tree construction hash function to transverse down the tree, if we can't reach a leaf node, it means the combiantion is not a candidate; and if we can reach a leaf node, it means the combination matches a candidate and we increase the support count of that combination.  

       - The hash tree act like an index to check if item combinations in transaction is a candidate or not, instead of going through the whole candidate list to do the checking.  It reduce the time needed for matching candidates when the number of candidate is large. (typically true at the early iterations of the Apriori Algorithm when the k of k-itemset is small.)  

    - **Vertical Data Format**: We typically store transaction in "Horizontal format", Transaction ID (TID) as key, whereas in "Vertical format" we store the item as key.  We can get the support count of two items if we count the no. of intersecting transaction of the two items 
(intersect of the "vertical format").  

      The disadvantage of the "Vertical Data Format" is if there is large no. of popular items in the among transactions, the TID-lists of popular items can be enormous.  Storing these long lists for many items can consume a lot of memory. Furthermore, intersecting very long lists is computationally expensive and becomes the bottleneck.

 
    
        Horizontal Format
        |TID| item list|
        |---|------|
        |T1 | {A, B, C} |
        |T2 | {A, C} | 
        |T3 |{C} |   

        Vertical Format
        |item| Transaction Id (TID) list|
        |---|------|
        | A | {T1, T2} |
        | B | {T1} | 
        | C | {T1, T2, T3} |   

        $support({A, C}) = | A \cap C | = | \\{T1, T2\\} \cap \\{T1, T2, T3\\} | = | \\{T1, T2\\}| = 2$

        The general algorithm (often called Eclat) using the "vertical format" works as follows:

        Pass 1: Scan the database once to generate the TID-lists for all frequent 1-itemsets (L1).

        Pass k (for k ≥ 2): To generate the frequent k-itemsets (Lk):
        
          Take the frequent (k-1)-itemsets.

          Join them to form candidate k-itemsets.

          For each candidate, intersect the TID-lists of its components.

          The resulting TID-list's size is the candidate's support. If it meets min_sup, it's frequent, and you keep its new, combined TID-list for the next pass.


- **FP-Growth Algorithm**

  The main bottleneck of the Apriori Algorithm is in matching candidates itemsets with transaction, the FP-Growth Algorithm is an alternative of Apriori Algorithm to identify frequent items without the need of generating candidate sets using a tree data structure called the FP-tree (Frequent Pattern Tree).

  - FP-Tree Structure
    
    - A FP-tree starts with a null root node

    - Each node in the tree represents an item and has a counter, counting how many transactions share the tree branch pass through that node.  ***Important***: the count in a FP-tree is ***not the support count***.

    - A header table is maintained alongside the tree. This table contains each frequent item and a pointer to the first occurrence of that item in the tree. Nodes representing the same item are linked together as a singly linked list.

```
             (null)
               +-----------+
               :           :
             (f:4)       (c:1)
           +---+---+       :
           :       :       :
         (c:3)   (b:1)   (b:1)
           :               :
           :               :
         (a:3)           (p:1)
       +---+---+
       :       :
     (m:2)   (b:1)
       :       :
       :       :
     (p:2)   (m:1)

    Assuming min-support is 3, we can read from the tree that f, c, a, b, p are all frequent 1-itemset (sum of each of the item node count is >=3)

    The sub-path (null) -> (f:4) -> (c:3) -> (a:3)- > ... means

      - (f:4): Four transactions began with the frequent item 'f',
      - ->(c:3): Three of those 4 transaction also contains 'c',
      - ->(a:3): All 3 of the {f,c} transactions also contain 'a', etc...
```

  - FP-Tree Creation
 
    Step 1: First Scan - Find and Sort Frequent Items (identify 1-itemset that meet the minimum support threshold (min_sup) and then sort them.

      - Scan the Database: Go through the entire transaction database once, calculate the support count (frequency) for each individual item (1-itemset).

      - Identify Frequent Items: Compare each 1-itemset's support count against the min_sup. Keep only the 1-itemset that meet or exceed min_sup.  Let's call this list of frequent 1-itemset L.

      - Sort L in descending order of support count. If two items have the same support, their order can be arbitrary (e.g., alphabetical).

    Step 2: Second Scan - Construct the FP-Tree (build the FP-tree transaction by transaction)

       - Initialize Tree and Header Table:

         Create the root of the tree, typically labeled 'null'.

         Create the Header Table using the sorted frequent items list L from Step 1. Each entry in the table will contain the item and its support count. The "Head of Node-Link" pointers are initially null.

       - Process Each Transaction: For each transaction in the database:

         Filter: Remove all infrequent items from the transaction (i.e., items not present in L).

         Sort: Sort the remaining frequent items in the transaction according to the order of L (descending frequency).

         Insert into Tree: Insert the sorted, filtered transaction into the FP-Tree using the `insert_tree()` described below.

           insert_tree()

           Start with the first item in the sorted transaction and the root node of the tree.

           Check if the current node has a child that matches the item.

           If YES (a path exists): Increment the count of that child node by 1 and move to that child node for processing the next item in the transaction.

           If NO (a new path is needed): Create a child node under the current node. Set the count of the child node to 1.  Update the Header Table: The item's "Head of Node-Link" should now point to this new node. If the link was already pointing to another node, you must traverse the node-link list and append this new node to the end.

           Move to this new node for processing the next item in the transaction.

           Repeat until all items in the transaction have been added to the tree.


  - Identify Frequent Pattern from FP-Tree
    
    Continue our example,

```
             (null)
               +-----------+
               :           :
             (f:4)       (c:1)                         Header Table
           +---+---+       :                           (sorted by descending order of frequency)             
           :       :       :                             item                    frequency
         (c:3)   (b:1)   (b:1)                           ----                    ---------                        
           :               :                               f                        4 
           :               :                               c                        4
         (a:3)           (p:1)                             a                        3
       +---+---+                                           b                        3
       :       :                                           m                        3
     (m:2)   (b:1)                                         p                        3
       :       :
       :       :
     (p:2)   (m:1)

```

    
   The first step is to find the **Conditional Pattern Base** of all the items in the Header Table starting from the bottom (lowest frequency) and moving to the top.  A conditional pattern base of an item is the set of all prefix paths in the FP-tree that end with the item. We find these paths by following the node links from the header table.

   'p' has the lowest frequency in the header table (3), so we start from 'p' first:

   - The header for 'p' points to two nodes in the tree: p:2 and p:1.

   - Path for p:2: Trace the path from this node back to the root: {f:4, c:3, a:3, m:2, p:2}. The prefix path is (f, c, a, m). This path has a count of 2, so count for the base is 2.

   - Path for p:1: Trace the path from this node back to the root: {c:1, b:1, p:1}. The prefix path is (c, b). This path has a count equal to 1, so the count for the base is is 1.

   - The Conditional Pattern Base for 'p' is: { (f, c, a, m) : 2, (c, b) : 1 }

   - The conditional Pattern Base for each item in the header table is as follow:

   | item | Conditional Pattern Base |
   |------|--------------------------|
   | p    | { (f, c, a, m) : 2, (c, b) : 1 } |
   | m    | { (f, c, a) : 2, (f,c,a,b) : 1 } |
   | b    | { (f, c, a) : 1, (f) : 1 , (c):1} |
   | a    | { (f, c) : 3} |
   | c    | { (f) : 3, ():1} |
   | f    | { () : 4} |

   The second step is create the **Conditional FP-tree** for all items in the header table, also starting for the bottom item of the header table (p).   By treating the conditional pattern base of p as a new smaller transaction database and prune it by removing infrequent items from it and do the same for other nodes: 

<table>
  <thead>
    <tr>
      <th>Item</th>
      <th>Conditional Pattern Base</th>
      <th>Frequent Item of<br> Conditional Pattern<br> base</th>
      <th>Infrequent Item of<br> Conditional Pattern<br> base</th>
      <th>Pruned Conditional Pattern Base</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>p</td>
      <td>{ (f, c, a, m) : 2, (c, b) : 1 }</td>
      <td>(c:3)</td>
      <td>(f:2), (a:2), (m:2), (b:1)</td>
      <td>{(c):2,(c):1}</td>
    </tr>
    <tr>
      <td>m</td>
      <td>{ (f, c, a) : 2, (f,c,a,b) : 1 }</td>
      <td>(f:3), (c:3), (a:3)</td>
      <td>(b:1)</td>
      <td>{(f,c,a):2,(f,c,a):1}</td>
    </tr>
    <tr>
      <td>b</td>
      <td>{ (f, c, a) : 1, (f) : 1 , (c):1}</td>
      <td></td>
      <td>(f:2), (c:2), (a:1)</td>
      <td></td>
    </tr>
    <tr>
      <td>a</td>
      <td>{ (f, c) : 3}</td>
      <td>(f:3), (c:3)</td>
      <td></td>
      <td>{ (f, c) : 3}</td>
    </tr>
    <tr>
      <td>c</td>
      <td>{ (f) : 3, ():1}</td>
      <td>(f:3)</td>
      <td></td>
      <td>{ (f) : 3}</td>
    </tr>
    <tr>
      <td>f</td>
      <td>{ () : 4}</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

   Then for each frequent node, create the FP-conditional tree using the respective Pruned Conditional Pattern Base of the node: 


```
p FP-conditional     m FP-conditional    b FP-conditional     a FP-conditional    c FP-conditional     f FP-conditional
  tree                 tree                tree                 tree                tree                 tree
 
(null)                (null)               (null)             (null)                (null)               (null)
   |                    |                                       |                     |
 (c:3)                (f:3)                                   (f:3)                 (f:3)
                        |                                       |
                      (c:3)                                   (c:3)
                        |
                      (a:3)
```      



Item (f:3), (c:3), (a:3), (b:3), (p:3), (m:3), are already identified as frequent item from the FP-tree 

The final step is to generate the frequent itemsets from each of your conditional FP-trees. For each tree, you find all combinations of items, append the item you were mining for and assign the minimum support count of the nodes that make up that pattern's prefix path within that conditional tree
From the p FP-conditional tree, c is the prefix of p and the minimum support containing c is 3, so (c,p:3) is a frequent pattern.


| conditional FP-tree     |  frequent item |
|-------------------------|----------------|
| p FP-conditional FP tree| (c,p:3)        |
| m FP-conditional FP tree| (a,m:3), (c,m:3), (f,m:3), (c,a,m:3), (f,a,m:3), (f,a,m:3), (f,c,m:3) , (f,c,a,m:3)  |
| b FP-conditional FP tree|                |
| a FP-conditional FP tree| (c,a:3), (f,a:3), (f,c,a:3) |
| c FP-conditional FP tree| (c,f:3) |
| f FP-conditional FP tree|                |



In the above example it happened that all the FP-conditional tree are either empty or single pathed. But what happens if a conditional FP-tree is not a simple base case? What if it has multiple, deep branches? This is where the true **recursive** power of FP-Growth comes into play.  To illustrate this, let's consider a new hypothetical conditional FP-tree for an item 'z', with min_sup=10.  This tree has branches. It is not a single path. 

```
            z FP-conditional
              tree 

               (null)
           +-----------+
           :           :
         (a:20)      (c:12)
           :           :
           :           :
         (b:15)      (b:10)

```

We go through the same procedure of identifying Conditional Pattern Base and then find the Frequent item of Conditional Pattern Base after that pruned the Conditional Pattern Base

<table>
  <thead>
    <tr>
      <th>Item</th>
      <th>Conditional Pattern Base</th>
      <th>Frequent Item<br>of Conditional Pattern<br>base</th>
      <th>Infrequent Item<br>of Conditional Pattern<br>base</th>
      <th>Pruned Conditional Pattern Base</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>c</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>a</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>b</td>
      <td>{ (a) : 15, (c) : 10 }</td>
      <td>(a:15), (c:10)</td>
      <td></td>
      <td>{ (a) : 15, (c) : 10 }</td>
    </tr>
  </tbody>
</table>

The b FP-conditional tree will become

```
            b FP-conditional
              tree 

               (null)
           +-----------+
           :           :
         (a:15)      (c:10)

```

Now both the branch are single branched, we could get the frequent item from of suffix b is (a,b):15 and (c,b):10. And as the b FP-conditional tree is from the z FP-conditional tree, we have (a,b,z):15 and (c,b,z):10 [note z is the suffix]


## Association Rule ##

- **Support of union itemsets**  (In probability term it is the event that X and Y (intersect) occurs together)

  If X is a frequent itemset and Y is also a frequent itemset, does X and Y occur together frequently (does the itemset $Z= X \cup Y$ is also a frequent itemset, what is the support of Z? ).  Note support is symmetric the support of $X \cup Y$ is the same as the support of $Y \cup X$

- **Confidence**  (The conditional probability that X occurs given Y has already occurred)

 
  $Condfidence=P(Y|X)=\frac{P(Y \cap X)}{P(X)}$

  Note Confidence is asymmetric, $P(Y|X)\ne P(X|Y)$

**Association Rule**: We can define respective threshold of Support and Confidence such that if $P(A \cap B)$ and $P(Y|X)$ is greater then certain values, then Y is associated with X, $X \Rightarrow Y$
   
  Association can sometimes misleading by extreme popularity of an item. (e.g. An extremely popular item will have high association will all items since everyone buy the popular item.)

## Correlation Rule ##

- Correlation does **NOT** imply causality

- **Correlation Coefficient** : for numerical attributes

  $r_{A,B}= \dfrac{\sum_{i=1}^N(a_i-\overline{A})(b_i-\overline{B})}{N\ \sigma_A\ \sigma_B}=\dfrac{\sum_{i=1}^N(a_i)(b_i)-N\ \overline{A}\ \overline{B}}{N\ \sigma_A\ \sigma_B}$


- **chi-square test** : for nominal attributes [More Details on test of Indepenence](https://github.com/chanchishing/Statistics-Class/wiki/Test-For-Homogeneity-and-Independence)

  $\chi^2_{df=(r-1)\ (c-1)}=\sum_{i=1}^c \sum_{i=1}^r \dfrac {(o_{ij}-e_{ij})^2} {e_{ij}}$
 
  where

  $e_{ij}=\dfrac{count(A=a_i)\ count(B=b_j)}{N}$

  $c$ and $r$ are no. of rows and columns count of confusion table


  The chi-square statistic is used to calculate a p-value. The p-value represents the probability of observing the data (or more extreme data) if the variables were truly independent. A small p-value (typically less than 0.05) suggests that the observed relationship is not likely due to random chance, and we reject the null hypothesis of independence (reject **not corelated**). chi-square statistics alone cannot tell the correlation is positively or negatively related.

- $lift(A,B)= \dfrac{P(A \cup B)}{P(A)\ P(B)}$ 
   
  where A and B are itemset (not event)

  |Lift|           |
  |----|-----------|
  | =1 |independent|
  | >1 |positive correlated|
  | <1 |negative correlated|

**Correlation Rule**: If A occurs, is B more (or less) likely to occur.  A third threshold, correlation, is added to the association rule.

### Null Transaction/Imbalance Ratio ###

In doing correlation analysis, depending on situation, we may need to take into account of **Null Transaction** and **Imbalance Ratio**.

**Null Transaction**: Null transaction are those transactions that don't contain the itemsets that we are interested.  If the Null Transaction is dominant in number, it will skew the lift and $\chi^2$ measures (null-variant measures).  There are null-invariant measures to measure correlation, we could use these null-invariant measures if null transaction is dominant.

**Imbalance Ratio**: If the support of two itemsets is very imbalance, the correlation measures will be sensitive to small change of the support counts, therefore it is also important to check the Imbalance Ratio of the two itemsets before drawing conclusion on correlations.  If the imbalance ratio is close to zero, then we have two itemsets with balanced support. 

$Imbalance Ratio(A,B)=\dfrac{\lvert support(A)-support(B) \rvert \} {support(A)+support(B)-suport(A \cup B)}$


## Anti-monotonic and Monotonic property/constraint ##

- A property is anti-monotonic if, whenever a set **fails to satisfy** the property, all its supersets will also fail to satisfy the property.
  (e.g. If an itemset is not frequent (its support is not above the threshold), then any superset of this itemset will also not be frequent.)  

- A property is monotonic if, whenever a set **satisfies** the property, all its supersets will also satisfy the property.
  (e.g. If an itemset contains X, then all its supersets will also contain X)