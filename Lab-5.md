**Lab 5 Task:**  
Implementing classification model (Decision Tree) by building on SparkMLLib and able to classify students correctly by training the model with student images and sample video using feature extraction. Reporting the F-measure, Precision , recall and Confusion Matrix.  

**Feature Extraction:**  
Extracting features from individual student images to use them for testing the model.  
Extracting features from classroom video to use them for training the model.  

**Training the Model:**  
We used decision tree for classification algorithm and feature vectors from the video are given as input for training the model.  

**Testing the Model:**  
The feature vectors from images are used for testing the model. 

**Results:**   
**Accuracy:** 0.50 (50 %)


**Confusion Matrix:**  	





 	1	    0


	0	    1

> True Positive = 1; False Positive = 0; True Negative = 0; False Negative = 1

**Precision:**  tp / (tp + fp) = 1


**Recall:**  tp / (tp + fn)  = 1 


**F-measure:**

(Precision * Recall) / (Precision + Recall) 
= (1*1)/ (1+1)
= 0.5

  
