## Partitioning Methods for Clustering

### **1. High-Level Concept: Partitioning**

-   **Goal:** To divide *n* objects into a pre-defined number of **K** clusters.
-   **Key Assumption:** The number of clusters, **K**, is provided beforehand.
-   **Brute-Force Approach:**
    -   Try every possible combination of assigning *n* objects to *K* clusters.
    -   Evaluate each combination to find the optimal one.
    -   **Problem:** Computationally infeasible for even medium-sized datasets due to the massive number of combinations.

### **2. Key Partitioning Methods**

-   **K-Means Clustering:**
    -   Uses the **centroid** to represent a cluster.
    -   A centroid is the **mean (average)** of all objects within the cluster. It may not be an actual object from the dataset.
-   **K-Medoids Clustering:**
    -   Uses a **medoid** to represent a cluster.
    -   A medoid is the **most centrally located actual object** within the cluster.


### **3. The K-Means Algorithm**

K-Means is a simple, iterative process.

-    **The Algorithm Steps:**
    1.  **Initialization:** Choose **K** initial centroids. This can be done randomly or by using domain knowledge.
    2.  **Assignment Step:** For each of the *n* objects, calculate its distance to all *K* centroids and assign the object to the cluster of the **nearest centroid**.
    3.  **Update Step:** After all objects are assigned, recalculate the centroid for each of the *K* clusters by taking the mean of all the objects currently in that cluster.
    4.  **Repeat:** Go back to Step 2 (Assignment) and repeat the process until the centroids become **stable** (i.e., they no longer change, or change very little, between iterations).

-   **Computational Complexity:** **$O(nKt)$**
    -   **$n$:** number of objects
    -   **$K$:** number of clusters
    -   **$t$:** number of iterations


### **4. Important Considerations & Limitations of K-Means**

-   **Cons & Things to Watch Out For:**
    1.  **Must Specify K:** You need to know the number of clusters in advance.
        -   *Workaround:* Try different values for K and use an evaluation metric (e.g., silhouette coefficient) to determine the best K.
    2.  **Requires a Definable Centroid (Mean):**
        -   Works well for numerical data where "average" is clear.
        -   Problematic for **categorical data** (e.g., how do you average "product types" or "college majors"?).
    3.  **Sensitivity to Initial Centroids:**
        -   The final clustering result can be heavily influenced by the initial random choice of centroids.
        -   A poor initialization can lead to converging on a poor, "local" optimum.
        -   *Workaround:* Run the algorithm multiple times with different random initializations and see if the results are consistent.
    4.  **Finds Convex-Shaped Clusters:**
        -   Because objects are assigned to the *closest* centroid, K-Means tends to produce spherical or convex clusters.
        -   It struggles with clusters that have **non-convex shapes** (e.g., a "doughnut" shape, where one cluster surrounds another).
    5.  **Sensitive to Outliers and Noise:**
        -   Since centroids are calculated as a mean, a single outlier can significantly **pull the centroid** towards it.
        -   This can distort the representation of the cluster and affect subsequent assignments.


Of course. Here is a summary of the K-Medoids method as described in the lecture transcript, formatted as notes.


### **5. K-Medoids Clustering**

-    K-Medoids is a partitioning method very similar to K-Means, but it is designed to overcome the K-Means algorithm's sensitivity to **outliers and noise**.

-   **Centroid (K-Means):** The **mean (average)** of all objects in a cluster. It is a calculated point that may not be an actual object in the dataset. It can be heavily skewed by outliers.

-   **Medoid (K-Medoids):** An **actual object** from the dataset chosen to represent the cluster. The medoid is the object that is most centrally located, meaning it has the minimum combined distance to all other objects within the same cluster.

-   The K-Medoids process is very similar to K-Means: an iterative cycle of assigning objects and updating cluster representatives.

-   **Key Difference (Update Step):** Instead of recalculating a mean (centroid), the algorithm must search through all objects in a cluster to find the one that qualifies as the new **medoid**.

-   **Robust to Outliers:** Because the medoid must be an actual data point, it is less affected or "pulled" by extreme outlier values compared to the mean. This results in a more stable and representative cluster center when noise is present.


#### **6. Key Disadvantages of K-Medoids**

-   **Computationally Expensive:** The process of finding the medoid is much slower than calculating a simple average. For each cluster update, the algorithm must compute the sum of distances for every potential medoid candidate within that cluster.
-   **Poor Scalability:** Due to its high computational cost, the standard K-Medoids algorithm does not scale well to large datasets.

-   To improve K-Medoids' efficiency, heuristic approaches can be used:
    -   **Randomized Sampling:** Instead of checking every object in a cluster to find the new medoid, the search can be limited to a smaller, random sample of objects, significantly speeding up the process while still providing good results.