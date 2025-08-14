## Outlier Analysis

### **1. What is an Outlier (or Anomaly)?**

*   **Core Idea:** While most data mining techniques (like classification, clustering) focus on finding general, "normal" patterns that apply to the majority of the data, outlier analysis focuses on the opposite: finding data objects that are **different from the norm**.
*   These are also referred to as anomalies because they are abnormal.
*   The goal of outlier analysis (or anomaly detection) is to find and understand these exceptions.

### **2. The Importance of Outliers: Not Just Errors**

*   A common misconception is that outliers are just errors in the data that should be found and removed.
*   **Crucial Point:** In many real-world applications, outliers represent the **most significant and interesting discoveries**. The main goal of the analysis is often to find these rare events.
*   **Examples:** Outliers can represent significant events, suspicious activities, or fraudulent behavior that needs to be understood and acted upon.

### **3. Types of Outliers**

Take a remote sensing dataset (surface temperature over time) as an example, to illustrate three main types of outliers:

1.  **Global Outliers (or Point Outliers):**
    *   **Definition:** An object is a global outlier based on its value alone, without needing additional context. It deviates significantly from the entire dataset.
    *   **Example:** A single, extremely high temperature spike that is far above all other recorded values in the dataset. You can set a simple threshold (e.g., "anything above value X is an outlier").

2.  **Contextual Outliers:**
    *   **Definition:** An object is considered an outlier only within a **specific context**. The same value might be normal in a different context. Most real-world outliers are contextual.
    *   **Context:** This can be defined by various attributes depending on the application.
    *   **Example:** In the temperature data, a value might be within the overall global range but considered abnormally high for the winter season (the context). The context here is the time of year (season).

3.  **Collective Outliers:**
    *   **Definition:** A **collection or group of data objects** is considered an outlier, even if the individual points within the group are not significant outliers on their own.
    *   **Key Idea:** It is the collective behavior, sequence, or structure of the group that is abnormal.
    *   **Example:** A small "hump" or a significant "level shift" in the temperature data where a group of consecutive points collectively deviate from the established seasonal pattern. The anomaly is the group's behavior, not any single point within it.

### **4. Real-World Application Scenarios (examples)**

*   **Environmental Data:** Commute times (context: rush hour, weather), wind power generation (context: wind speed; outlier: potential turbine failure).
*   **Social Data:** Social network activity (context: user, topic, time). A collective outlier could be a strange network structure among a subset of users, potentially indicating fake accounts.
*   **Financial Market Data:** Stock prices (collective outliers: a subset of stocks changing together), credit card transactions (context: location, time, item type; outlier: potential fraud).


## Anomaly Detection - Challenges

### **1. Challenges in Anomaly Detection**

Finding anomalies is not a simple task due to several inherent challenges:

1.  **Vague Definition of Normal/Abnormal:**
    *   There is often no clear, universally applicable definition of what constitutes an "abnormal" data point.
    *   The boundary between normal and abnormal behavior is often blurry and highly dependent on the specific application domain.
    *   Noisy real-world data further complicates this distinction (e.g., a normal user making an unusual but legitimate purchase).

2.  **Efficiency and Scalability:**
    *   **Latency is critical:** For applications like fraud detection, anomalies must be identified in real-time or very quickly to be useful.
    *   **Scalability:** Modern systems generate huge amounts of data, and detection algorithms must be efficient enough to handle this volume.
    *   **Adaptability:** Normal patterns can change over time. The detection system must be able to adapt to these evolving patterns.

3.  **Interpretability and Explainability:**
    *   It is increasingly important not just to flag an outlier, but to explain *why* it was considered an outlier.
    *   "Black box" models that simply flag anomalies without providing reasons are often insufficient for real-world decision-making.

## Anomaly Detection - Method

### **1. Core Assumptions & Approaches to Anomaly Detection Method**

Methods for anomaly detection can be categorized based on two key questions: the availability of labels and the underlying assumption about what makes something an outlier.

**A) Based on Availability of Labels:**

*   **Supervised Learning:** Assumes you have labeled data for both normal and abnormal cases. You can then train a standard classifier.
*   **Semi-Supervised Learning:** Assumes you have some labels, but not for all data (e.g., you might have many labeled examples of "normal" but very few for "abnormal").
*   **Unsupervised Learning:** Assumes you have no pre-defined labels. The algorithm must discover anomalies based purely on the data's intrinsic structure.

**B) Based on the Assumption of "Abnormal":**

*   **Statistical Models:** Assumes that normal and abnormal data are generated from different statistical distributions (e.g., different Gaussian models).
*   **Majority vs. Minority:** Assumes that normal objects belong to the majority class, while abnormal objects are rare and belong to the minority class.
*   **Proximity:** Assumes that normal objects are "close" to many other objects, while abnormal objects are "far away" from most others. This can be measured by distance or density.

### **2. Anomaly Detection Methods**

There are two major categories of methods based on the above assumptions:

**1. Classification-Based Methods (Supervised)**

*   **How it works:** Uses labeled data (normal vs. abnormal cases) to train a classifier. The model then predicts whether new, unseen data points are normal or abnormal.
*   **Key Consideration:** The model can handle multiple types of normal and abnormal classes (e.g., different kinds of fraud).
*   **Challenges:**
    *   **Class Imbalance:** In most real-world scenarios, normal cases vastly outnumber abnormal cases. This significant skew can bias standard classifiers. The chosen method must be able to handle imbalanced classes.
    *   **Detecting New Patterns:** Supervised models can only detect anomalies similar to what they have been trained on. They are often ineffective at identifying completely new types of anomalies or attacks that were not in the training data.

**2. Clustering-Based Methods (Unsupervised)**

*   **How it works:** Applies a clustering algorithm to the unlabeled data.
*   **Core Assumption:** Leverages the "majority vs. minority" idea.
    *   Objects belonging to large, dense clusters are considered **normal**.
    *   Objects belonging to very small clusters or that do not belong to any cluster at all are considered **abnormal (outliers)**.
*   **Advantages:**
    *   **Generalizable:** Does not require labeled data, making it flexible and applicable to many different domains.
    *   Naturally supports multiple normal/abnormal classes (represented by different clusters).
*   **Challenges:**
    *   The effectiveness depends entirely on the chosen clustering algorithm (e.g., its ability to handle different cluster shapes).
    *   The quality of the results relies heavily on the definition of the similarity/distance measure used by the clustering algorithm.


### 3. Proximity-Based Methods

The core assumption is that normal data points are close to many other points (in dense neighborhoods), while anomalies are far from others.

*   **A. Distance-Based Methods (Absolute Proximity)**
    *   **Concept:** Measures the absolute distance of a point to its neighbors (e.g., its K-Nearest Neighbors).
    *   **Mechanism:** An anomaly score is calculated based on distance. If the distance exceeds a certain threshold, the point is considered an anomaly.
    *   **Limitation:** This method can fail when the data contains clusters of varying densities. For example, a point might be closer in absolute distance to a dense cluster but still be an anomaly because it sits alone in a sparse region.

*   **B. Density-Based Methods (Relative Proximity)**
    *   **Concept:** Instead of absolute distance, this method evaluates the *local density* of a point relative to its neighbors.
    *   **Mechanism:** An object is considered normal if it resides in a region with a density similar to its neighbors (like the Epsilon-neighborhood concept in DBScan clustering). An object in a low-density area, even if close to a high-density cluster, is flagged as an anomaly.
    *   **Key takeaway:** The choice between distance and density depends on your specific data and problem.


### 4. Semi-Supervised Methods

This approach is used when you have a large unlabeled dataset but also a small number of labeled examples (e.g., a few known fraud cases and a few known normal cases).

*   **General Process:**
    1.  **Cluster First:** Perform unsupervised clustering (e.g., K-Means, DBScan) on the *entire* dataset (both labeled and unlabeled points).
    2.  **Label Clusters:** Use the small set of existing labels to infer labels for the clusters.
        *   If a cluster contains many points labeled "normal," the entire cluster can be labeled as "normal."
        *   Small clusters, points that don't belong to any cluster, or clusters containing known "abnormal" points are likely abnormal.
    3.  **Build a Classifier:** This process creates a large, newly-labeled dataset. Use this dataset to train a standard supervised classification model. This new model can then be used to detect future anomalies with higher accuracy.

### 5. Handling Specific Anomaly Types (Contextual , Collective Anomaly)

Standard methods are good for *global anomalies*, but specialized techniques are needed for other types.

*   **A. Contextual Anomaly Detection**
    *   **Concept:** A data point is only considered an anomaly within a specific context.
    *   **Example:** A power generation level might be normal on a cloudy day but anomalous on a sunny day.
    *   **Process:**
        1.  **Identify Context:** Separate attributes into **contextual attributes** (e.g., weather, time of day) and **behavioral attributes** (e.g., power output). This can be done using domain knowledge, frequent pattern analysis, or subspace analysis.
        2.  **Transform to Global Problem:** Filter the dataset to a specific context (e.g., "all sunny days"). Then, apply standard (global) anomaly detection methods on this filtered subset to find anomalies relevant to that context.

*   **B. Collective Anomaly Detection**
    *   **Concept:** A group of related data points is anomalous together, even though individual points might seem normal.
    *   **Example:** A small fluctuation in requests from one machine is normal, but similar fluctuations from hundreds of machines at once could signal a Distributed Denial-of-Service (DDoS) attack.
    *   **Process (using "Super Objects"):**
        1.  **Identify Structure:** Find relationships that group objects together (e.g., by time, location, or type).
        2.  **Create "Super Objects":** Combine these related individual data points into a single "super object."
        3.  **Transform to Global Problem:** Treat each "super object" as a single data point. Apply standard (global) anomaly detection methods to find which *groups* (super objects) are abnormal.


## Mining Sequence and Time Series Data

### **1. Sequence Data**

*   **Definition:** A sequence is an **ordered list of items or events**. Unlike an itemset (e.g., a single shopping basket), the order in a sequence matters.
*   **Examples:**
    *   **Biology:** DNA, RNA, and protein sequences.
    *   **Customer Behavior:** A sequence of transactions made by a customer over time.
    *   **Finance:** The sequence of a stock's price over multiple days.
    *   **GIS:** The trajectory of a migrating bird or a moving vehicle.

### **3. Key Mining Tasks for Sequence Data**

1.  **Finding Frequent Subsequences (Sequential Pattern Mining):**
    *   **Goal:** To discover subsequences that appear frequently in the dataset.
    *   **Analogy:** Similar to finding frequent itemsets, but here the order is preserved.
    *   **Application:** Can be used for prediction and recommendation. If customers who buy "Product A" often buy "Product B" *afterward*, you can recommend Product B to new customers who just bought A.

2.  **Pairwise Sequence Alignment:**
    *   **Goal:** To find the best way to line up two (often long) sequences to highlight their similarities.
    *   **Key Idea:** The alignment may not be a perfect one-to-one match. The algorithm must handle mismatches and gaps, often by applying a penalty for them. The "best" alignment is the one that maximizes the overall similarity score.
    *   **Application:** Crucial in bioinformatics for comparing DNA or protein sequences to find functional similarities.
    *   **Example Method (BLAST):** A famous and efficient alignment algorithm that works by breaking one sequence into small "words" or snippets, building a dictionary of these and their neighbors, and then using this dictionary to quickly find matches in the second sequence.

3.  **Sequence Modeling and Prediction:**
    *   **Goal:** To understand the underlying structure of a sequence in order to predict future events.
    *   **Example Method (Markov Chain Model):** A graph-based model where nodes represent states (or items in the sequence) and directed edges represent the **transition probability** of moving from one state to the next. The probability of an entire sequence can be calculated by combining the probabilities of its individual transitions.


### **4. Time Series Data**

*   **Definition:** A specific type of sequence data where each data point is associated with a **timestamp**. The data is often collected at equal intervals, but not always.
*   **Goal of Analysis:** To understand how data **changes over time**.

#### Decomposing a Time Series Signal ####

A complex time series signal can often be understood by breaking it down into several core components. The observed signal is the combined effect of these components.

1.  **Overall Trend:** The long-term, high-level direction of the data (e.g., is it generally increasing, decreasing, or flat over time?).
2.  **Cyclical (or Seasonal) Pattern:** A repeating pattern that occurs at regular intervals. The cycles can be daily, weekly, seasonal (annual), etc., depending on the application.
3.  **Random Noise:** The irregular, random fluctuations that are inherent in almost any real-world data and don't fit the trend or cyclical patterns.
4.  **Anomalies (Outliers):** Significant data points that stand out even after accounting for the trend, cyclical patterns, and random noise. These often represent important, unusual events.

By decomposing a time series in this way, analysts can better understand the underlying forces driving the data and detect meaningful patterns or events.


## Mining on Graph Data and Online Social Network (OSN) Data

### **1. Introduction to Graph Data**

*   **Core Structure:** A graph consists of **vertices** (nodes or entities) and **edges** (links) that capture the **relationships** between those entities.
*   **Power and Generality:** This is a very powerful and general abstraction that can model many different real-world scenarios.
*   **Examples:**
    *   **Movie Networks:** Entities can be movies, actors, directors, genres, etc. Edges can represent an actor starring in a movie, a director making a movie, or two movies sharing the same genre.
    *   **Physical Networks:** Road networks, communication networks, power grids.
    *   **Biological Networks:** Bird migration paths, protein-protein interaction networks.

*   **Properties of Edges (Links):**
    *   **Undirected:** Represents a symmetric relationship (e.g., a friendship between A and B).
    *   **Directed:** Represents an asymmetric relationship (e.g., user A initiated a conversation with user B).
    *   **Weighted:** Represents the strength or frequency of a relationship (e.g., how often two friends communicate).

### **2. Key Graph Mining Tasks**

There are several key patterns you can mine for in a Graph:

*   **Finding Frequent Subgraphs:** Identifying small graph structures or patterns that appear frequently within a larger graph. This is analogous to frequent itemset or subsequence mining.
    *   **Application:** In a protein network, a frequent subgraph might correspond to a common functional module.
*   **Anomaly Detection:** Finding subgraphs or nodes that have a structure that is significantly different from the norm. This can be used to identify suspicious activity.
*   **Graph Modeling:** Understanding the high-level properties of a graph.
    *   **Examples:** How connected are the nodes on average? What is the distribution of connections (do a few nodes have many connections while most have few)?
*   **Link Prediction:** Predicting which new edges are likely to form in the future.
    *   **Application:** Recommending new friends on a social network ("people you may know").


### **3. Focus: Online Social Networks (OSNs)**

*   **Definition:** A special, rich type of graph where nodes are users (or groups) and content. Edges represent interactions between users or between users and content (e.g., friendships, "likes," retweets).

### **4. Mining Tasks Specific to Online Social Networks**

1.  **Modeling OSN Structure:**
    *   **"Six Degrees of Separation":** Studying how closely connected users are in a large network.
    *   **Community Detection:** Identifying groups of users who are more densely connected to each other than to the rest of the network, often due to shared interests, location, etc.

2.  **User Profiling and Understanding:**
    *   **Topical Modeling & Sentiment Analysis:** Analyzing the text of user posts to understand *what* people are talking about and *how they feel* about it (positive, negative, angry, etc.).

3.  **Information Diffusion:**
    *   **Goal:** To understand how information, news, or rumors propagate through the network.
    *   **Mechanism:** Information typically spreads through follower/friendship links.
    *   **Application:** Can be used to optimize recommendation strategies or predict the reach of a piece of content.

4.  **Cyber-Safety and Security:**
    *   **Problem:** OSNs can contain malicious accounts (e.g., bots, spammers) and harmful behaviors (e.g., harassment, misinformation).
    *   **Role of Data Mining:** Use data mining techniques (often anomaly detection) to automatically detect these malicious accounts and behaviors.
    *   **Challenges:** Detection must be both **efficient** (fast) and **scalable** to handle the massive size and real-time nature of online social networks.


## Mining Web Data & Data Fusion

### **1. Introduction to Web Data**

*   **What is Web Data?** It's not just the text on a webpage. Web data is a rich combination of multiple data types.
*   **Key Components:**
    *   **Content:** Text, images, audio, video.
    *   **Structure:** The crucial element of **hyperlinks**, which connect pages and create a massive graph structure.
*   The power of web data mining comes from leveraging these different types of information together.

### **2. The Power of Combining Data Types: An Image Clustering Example**

Imagine you want to cluster images found on the web. You can use different layers of information to improve the quality of your clusters:

1.  **Level 1: Image Content Only:**
    *   Cluster images based on their pixel data (visual similarity).
    *   **Result:** You find images that look visually similar. This is useful for "find more images like this one" tasks.

2.  **Level 2: Adding Surrounding Text:**
    *   Combine the image content with the text descriptions found on the same webpage.
    *   **Result:** You get a more **semantic** understanding. The text provides context for what the image is about, helping to group images by topic, not just appearance.

3.  **Level 3: Adding Hyperlinked Pages:**
    *   Incorporate information from pages that link to (or are linked from) the image's page. Linked pages are usually topically related.
    *   **Result:** This further enriches the context, allowing you to discover groups of related topics and hidden relationships.

### **3. Applications of Web Data Mining**

*   **Search Engines:** The most obvious application. They use complex mining strategies that consider content, links, and other signals to return relevant search results.
*   **Recommender Systems:** These systems are crucial when users *don't* know what they are looking for. They mine patterns of similarity and relationships to proactively recommend new content (e.g., news articles, products) that a user might be interested in.
*   **Knowledge Graphs:** A major research frontier. The goal is to integrate vast amounts of information from the web (and other sources) into a large, structured graph that represents real-world entities and their relationships. This underlying knowledge base can power many advanced applications.


### **4. Data Fusion (or Multimodal Data Fusion)**

*   **Core Idea:** The concept of combining different data types is not limited to the web. Data fusion is a general and powerful data mining approach applicable to many domains.
*   **Goal:** To merge and analyze diverse data sources to gain insights that would be impossible to get from any single source alone.

*   **Examples:**
    *   **Event Recommendation:** Fusing data about user groups (e.g., a "sports" group), the events they organize, and individual user attendance records to predict who will attend future events or how to organize more successful events.
    *   **Air Pollution Prediction (PM2.5):** Fusing data from multiple, very different sources:
        *   Air quality monitoring station readings (time series data).
        *   Population density maps.
        *   Road traffic networks.
        *   Meteorological data (temperature, wind speed/direction).

### **5. Challenges and Approaches in Data Fusion**

*   **Key Questions:**
    *   How do you represent the different types of data?
    *   How do you combine or group the information?
*   **Approaches to Grouping:**
    *   **Early Fusion:** Concatenate all features from all data sources into one giant vector and then perform mining.
    *   **Late Fusion:** Build a separate model for each data type individually and then combine their predictions at the end.
    *   **Intermediate Fusion:** Group certain types of data together for modeling, creating a hybrid approach.
*   This is an active and important area of ongoing research.



## Research Frontiers and KDD

### **1. The Importance of Staying Current**

*   **Data Mining is an Active Field:** The methods covered in the course are fundamental, but the field is constantly evolving. New techniques and new research directions are always emerging.
*   **Goal:** It's important to know what is happening at the research frontier to understand where the field is going and to be able to explore exciting new directions.

### **2. A Key Resource: KDD**

*   **What it is:** The **ACM Special Interest Group on Knowledge Discovery and Data Mining (KDD)** is the premier professional organization for researchers and practitioners in data mining, data science, and analytics.
*   **Website:** `kdd.org`
*   **Value:** It is the main community and a central hub for state-of-the-art research in the field.

### **3. The Annual KDD Conference**

*   The annual KDD conference, organized by KDD, is the most important venue for discovering the latest advancements in data mining. It offers several valuable components for learning:

    -  **Keynote Talks:**
        *   These talks provide high-level overviews of a particular topic, often highlighting an important and active line of research at the frontier of the field.

    -  **Research Track Papers:**
        *   These are the core technical papers presenting novel ideas, new algorithms, and solutions to specific, challenging problems. Listening to the presentations and interacting with authors provides deep insights.

    -  **Applied Data Science Track:**
        *   This track is particularly valuable from a practical standpoint. It features talks from experienced engineers and practitioners from various industries who share insights on real-world challenges and solutions.

    -  **Tutorials (Highly Recommended):**
        *   **Lecture-Style Tutorials:** Excellent summaries of the state-of-the-art in a specific sub-field. They are one of the best ways to quickly get up to speed on a new topic.
        *   **Hands-On Tutorials:** Walk-throughs of technical details and tools, useful for applying new methods to your own work.

    -  **Workshops:**
        *   These are smaller, focused sessions dedicated to very specific topics. They are a great way to connect with other people working on similar niche problems.

    -  **The KDD Cup:**
        *   A real-world data mining competition focused on solving a challenging problem. Participating or following the competition is a great way to see how different teams tackle the same complex problem.


##Research Frontiers in Data Mining

By observing the topics at top conferences like KDD, we can identify several key dimensions that define the current and future directions of data mining research.

### **1. Frontiers in Data Types**

Research continues to focus on developing better methods for handling complex and evolving data types.

*   **Text, Web, & Social Media Data:** A perennial focus due to the vast amount of available data and its real-world value.
*   **Time Series & Data Streams:** Mining data that arrives continuously and in a time-ordered fashion is crucial for real-time monitoring and analysis.
*   **Graph Data:** A powerful abstraction for complex relationships, graph mining remains a very active area with great potential.
*   **Other Complex Data:** Images, audio, video, and geospatial data each present unique challenges and opportunities.
*   **Multi-modal Data Fusion:** Combining these diverse data types is a key frontier, as it often leads to richer insights than analyzing any single type alone.

### **2. Frontiers in Methods**

Researchers are constantly pushing the boundaries to create better methods for existing problems and new methods for new challenges.

*   **Unsupervised & Semi-Supervised Learning:** These are gaining popularity because labeled data is often scarce or expensive to obtain in the real world. Semi-supervised learning, which uses a small amount of labeled data, is particularly practical.
*   **Transfer & Multi-task Learning:**
    *   **Transfer Learning:** Reusing knowledge or models learned from one domain to solve problems in a different but related domain (e.g., using a general image model to help with medical image analysis).
    *   **Multi-task Learning:** Designing models that learn to solve multiple related tasks simultaneously, as this can often improve performance on all tasks.
*   **Deep Learning:** Deep neural networks and reinforcement learning continue to receive a lot of attention due to their powerful performance across many applications.
*   **Recommender Systems:** Research continues to evolve, tackling more complex scenarios with multiple objectives and stakeholders.

### **3. Frontiers in Application Domains**

Data mining methods are being applied to an ever-expanding list of domains, each with its own specific challenges.

*   **Healthcare & Medical Data:** A major area of focus with significant potential for impact.
*   **Business Intelligence:** A primary driver of applied research due to its direct commercial value.
*   **Earth & Environmental Science:** Using data mining to better understand and navigate our physical world.
*   **Scientific Discovery:** A broad area where the massive increase in data generation creates a strong need for automated data mining techniques.
*   **Industrial AI:** Applying AI and data mining to manufacturing, logistics, etc., with a strong emphasis on **explainability** and **robustness** for decision support.

### **4. Frontiers Beyond Accuracy**

A critical shift in the field is the growing focus on goals that go beyond simply maximizing predictive accuracy.

*   **Efficiency & Scalability:** A constant focus on making solutions faster and capable of handling massive datasets.
*   **Interpretability & Explainability:** A major focus on building models that are not "black boxes." We need to understand *why* a model makes a certain decision.
*   **Automation (AutoML):** Developing automated processes to explore the design space of models and find the most suitable solution for a given problem, reducing manual effort.
*   **Fairness, Equity, & Justice:** A crucial and growing area of research focused on ensuring that data and models are not biased and that their real-world impact is fair and just. This involves being responsible for the societal consequences of our work.
*   **Social Impact & Social Good:** A general call to action for data mining professionals to think about the real-world impact of their work and strive to contribute positively to society.