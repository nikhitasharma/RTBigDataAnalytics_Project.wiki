Lab6 Task:
Implement  a  client  application  for  your  video  data,  where  the  features,  key  frame  and metadata is extracted and sent over to Storm using Kafka.  The Storm performs different analytics such as number of key frame, number of sift features for particular video on the data received from the Kafka Spout.  Make sure to have multiple bolts to perform different analytics.

Approach:

We implemented the application on both image and video data 
Both formats of the data are sent to the consumer from the producer. At storm we are performing the features and key frames extraction. 

The bolt performs the key features extraction and key frame generation on the image and video data received from the spout.
The generated key features from the image data is used as training data set based on 
 in or
file is used as for the training purpose 
Based on the 