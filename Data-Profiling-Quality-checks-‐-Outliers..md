# Data Profiling/Quality checks
## Checking for outliers in data
<img width="455" alt="image" src="https://github.com/SeanMcCrossanTUD/TUD-Group-Project/assets/146136800/7e85519b-5d78-4aab-83bb-aefcfa1747e6">

***

One of the preliminary features for MVP 1 in our tool is the display of outliers within a numeric field in users' datasets.

***

### Why is this feature required?
Data science students working on theses with real-world data, represent one of our main user groups, often encounter datasets with outliers. Recognising these outliers is crucial for these users, enabling them to manage the data appropriately. *_Please note that this page exclusively addresses the identification and display of outliers, not the methods for handling them, which is a topic to be discussed separately._

Below are a few of the reasons why a DS masters student would want this feature:

1. **Improving model performance**
  * Outliers can significantly skew the results of statistical analysis, leading to inaccurate or misleading models.
  * In predictive modelling, outliers can lead to models that are less accurate.
  * Many algos in ML are sensitive to outliers and have to be normalised or removed. (Overfitting)

2. **Data Quality Assurance**
  * Identify errors, outliers can represent errors in data collection, and identifying them helps improve the quality of the dataset. For instance, if a dataset lists a person’s age as 213, this is a mistake and requires attention and correction from the DS student.

3. **Understanding the Data**
  * Outliers can represent important, novel, or interesting phenomena that are worth investigating further.
  * Outliers can provide valuable insights into the variability and structure of the data.
  * In fields like healthcare outliers can be very important in detecting risk. 

***

### How to detect outliers?
Probably the best and most common way for detecting outliers is to visualise them using box plots and we will talk about these in the next section. This section will outline the methods of programatically detecting outliers, highlighting the pros and cons of each method. The best method depends on the specific characteristics of the data and the user(s) analysis goals. 

1. **Z-Score**
The Z-score represents the number of standard deviations a data point is from the mean. A high absolute value of Z-score indicates that the data point is far from the mean, therefore potentially an outlier.
  * Pros: Works well for normally distributed data. One that DS students understand and have studied in their course. 
  * Cons: Does not perform as well for non normal distribution of data. May be a bit too complex for potentially non statistically savvy users. 

2. **IQR (Interquartile Range)**
IQR is the range between the first quartile and the third quartile of the data. Data points outside 1.5 times the IQR are often considered outliers.
  * Pros: Robust for non normally distributed data. Very simple method which all users would be able to understand. 
  * Cons: May not work well for multimodal distributions (distributions that have multiple peaks). 

3. **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**
DBSCAN clusters data into dense regions and identifies points not belonging to any cluster as outliers.
  * Pros: Very good for clusters; does not assume any distribution.
  * Cons: May be a bit too complex and might not fit with use cases for target audience (can revisit after user feedback)

4. **Isolation Forest**
Isolation Forest is an algorithm that isolates observations by randomly selecting a feature and then randomly selecting a split value between the maximum and minimum values of the selected feature. The number of splittings required to isolate a sample is equivalent to the path length from the root node to the terminating node.
  * Pros: Works well with high-dimensional datasets; less sensitive to the choice of parameters.
  * Cons: May take too much time computationally; overly complex; not as common and method would need to be explained to the user. 

***
### Presentation
This section will give suggestions based on research on how to present the outliers

1. **Tabular format**
  Present a table where each row corresponds to an outlier, showing the index, actual value, and outlier score (e.g. z score or for IQR whether it's in the upper or lower band).

<img width="510" alt="image" src="https://github.com/SeanMcCrossanTUD/TUD-Group-Project/assets/146136800/513aed0d-49ba-42c0-940f-30cfb6aee75e">


2. **Visuals**
  Scatter plots (z score) and box plots, see below examples:

<img width="495" alt="image" src="https://github.com/SeanMcCrossanTUD/TUD-Group-Project/assets/146136800/034e2126-5b0d-497e-8079-1443eb42a545">

<img width="562" alt="image" src="https://github.com/SeanMcCrossanTUD/TUD-Group-Project/assets/146136800/df547aef-5f6e-49a1-b501-f1f497de9ad8">

3. **Present a summary**
  Provide a count of the total number of outliers detected and the percentage of outliers relative to the total dataset.

***

### Conclusion and Planned Tasks for MVP 1
Research indicates the significance of outlier detection for data profiling tools, with various approaches available for their identification and presentation.

Considering our target users and the insights from our research, it is feasible to implement outlier detection methods utilizing Z-scores and IQR. These techniques are not only straightforward but also widely used. Furthermore, it is advisable to develop visual representations, tables, and summary tables as previously discussed, to effectively convey the identified outliers.

#### Future features (depending on customer feedback)
* Interactive UI: Interactive tables and charts where users can hover over points to see more details.
* Explanation: Include a brief explanation or tooltip about the Z-score and IQR methods, helping users understand the significance of the detected outliers.
* Filtering Options: Allow users to adjust the threshold for Z-score and the factor for IQR, dynamically updating the detected outliers.
* Functionality that can automatically detect the best method for detecting outliers (DBSCAN, Isolation Forest). 

***
### References
- https://medium.com/@yennhi95zz/the-importance-of-outlier-detection-in-machine-learning-methods-and-implementation-in-python-125e3d5ada7d
- https://towardsdatascience.com/how-dbscan-works-and-why-should-i-use-it-443b4a191c80
- https://medium.com/@corymaklin/isolation-forest-799fceacdda4
- https://blog.hubspot.com/website/data-profiling
- https://towardsdatascience.com/5-ways-to-detect-outliers-that-every-data-scientist-should-know-python-code-70a54335a623

#### Associated Jira and PRs:
- [MVP 1 Jira](https://fabulousfive.atlassian.net/jira/software/projects/FAB/boards/5?assignee=712020%3Ad98c38a5-2e70-4ce9-9ef7-357fbe4dc4b5&issueParent=10024%2C10025%2C10030%2C10038%2C10048%2C10057%2C10061%2C10012&selectedIssue=FAB-32)
