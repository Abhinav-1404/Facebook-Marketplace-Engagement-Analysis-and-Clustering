Methodology:

Data Preparation: 
 Handled missing values by filling them with zeros and performed one-hot encoding on the status_type categorical feature to prepare the data for a machine learning model.
 
  Exploratory Data Analysis (EDA): 
	Analyzed the dataset to find the most common post types and visualized the correlation between different engagement metrics using a heatmap. I also created a line plot to visualize the average reactions a post received based on the time it was published.
	
  Clustering: 
	Applied K-Means clustering to group posts with similar engagement characteristics. The Elbow Method was used to determine the optimal number of clusters for the model.
	
  Tools: 
	Python, Pandas, Matplotlib, Seaborn, Scikit-learn.
	
  Key Findings: 
	The analysis revealed distinct engagement patterns across different post types and provided insights into the best times to post for maximum user interaction. The K-Means model successfully segmented posts into meaningful clusters, which can be used to inform content strategy.
