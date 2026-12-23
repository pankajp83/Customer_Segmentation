# Customer Segmentation using Machine Learning


## Run This App

https://customer-segmentation-machine-learning-webapp-vjvaefg8lhaf7zn2.streamlit.app/

This repository contains the code and resources for a customer segmentation project using KMeans clustering algorithms. The project includes:

* Data preprocessing
* KMeans clustering
* Evaluation and visualization
* Deployment of a web application using Streamlit

# Data Preprocessing
![project_!](docs/images/feature-distributions.png)

![Project_2](docs/images/balance-purchases.png)

![project_3](docs/images/correlations.png)

![project_4](docs/images/tenure.png)

![project_5](docs/images/credit-limit.png)


# Algorithms Analysis

<img width="832" alt="Screenshot 2024-09-22 at 12 47 01 PM" src="docs/images/model-comparison.png">

# Deployment on Web

<img width="854" alt="Screenshot 2024-09-22 at 12 48 43 PM" src="docs/images/app-input.png">

<img width="840" alt="Screenshot 2024-09-22 at 12 48 54 PM" src="docs/images/app-results.png">

<img width="855" alt="Screenshot 2024-09-22 at 12 49 04 PM" src="docs/images/app-histogram.png">

<img width="840" alt="Screenshot 2024-09-22 at 12 49 12 PM" src="docs/images/app-scatter.png">

# Prerequisites
* Python
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Streamlit
  

# Data Preprocessing
**The data preprocessing step involves:**

* Loading the customer dataset
* Cleaning the data
* Feature engineering
* Scaling the data
  
# KMeans Clustering

KMeans clustering algorithm is used to segment the customers into different groups based on their features. The algorithm is run with different values of k to select the optimal number of clusters.

# Evaluation and Visualization
**The evaluation step involves:
**
* Calculating the Within-Cluster Sum of Squares (WCSS) for each value of k
* Selecting the optimal number of clusters based on the WCSS plot

# References
* KMeans Clustering in Scikit-learn
* Streamlit Documentation
# License
The original README identifies the project license as MIT. Neither the source snapshot nor the linked upstream snapshot included a separate LICENSE file.

## Credits and sources

The app, notebooks, models and related files match [shubham5027/Customer-Segmentation-Machine-Learning-](https://github.com/shubham5027/Customer-Segmentation-Machine-Learning-/tree/eab582913f70b9583d3eb627b8ef9c29d6bb6f14). The input file `Customer Data.csv` is Arjun Bhasin’s [Credit Card Dataset for Clustering](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata), published under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The cluster assignments are in `cluster_customer_data.csv`.

[Source snapshot](https://github.com/Sayed-Mahdi/Customer_Segmentation/tree/f4a94d91c21501d8c155c7f42fa88d54c2450876) · The original Git history records commits by Shankar Gurjar.
