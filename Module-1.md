## Frequent Pattern Analysis ##

- Frequent itemset
- Frequent sequence
- Frequent structure
- Association rules
- Correlation analysis

### Frequent Pattern Analysis Terminology ### 

- **Itemset**: Set of item that are in the same transaction (e.g. brought together)

- **Support** of a itemset: Probability of the itemset appears in all transaction

- **Support Count** of a itemset: No. of transaction that the itemset appears in all the  transaction

- **Min-support**: the support threshold that a itemset/pattern is considered frequent 

- **Closed pattern/itemset** $X$: An itemset/pattern $X$ is a closed pattern/itemset if there is no super-pattern/set $Y \supset X$ with the same support.  Note adding an item to an itemset can never increase its support. The support of a superset is always less than or equal to the support of its subset ($support(Y) \le support(X) \text{ for any } Y  \subset X$).  In other words, we cannot add item to a closed itemset without reduce its support.

- **Max-pattern**: a frequent itemset/pattern that cannot be extended further (by adding item into it) and still considered frequent

## Frequent Pattern Mining ##

- Brute force approach (The no. of possible itemset combination for 100 items is enormous, it is impossible to mine all possible pattern one by one)
 
  $${100 \choose 1} + {100 \choose 2} + \cdots + {100 \choose 2}= 2^{100} -1$$


- Apriori Algorithm

  Since the superset of an infrequent pattern cannot be frequent, the Apriori Algorithm make use of this fact to greatly reduce (prune) the no. of patterns to mine.

