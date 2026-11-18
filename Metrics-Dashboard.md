Any admin is able to access the metrics dashboard. This is a page with all the metrics recorded through CloudWatch, ranging from the latest hour to all-time metrics. This allows us to observe the performance of our app and discover any trends. These metrics use the CloudWatch api to query for changes in the S3 bucket, and then we display them in a graph with the following metrics listed: Requests, 4xxErrors, 5xxErrors, BytesDownloaded, BytesUploaded, Latency, & Error Rate.

 
<img width="1025" height="871" alt="image" src="https://github.com/user-attachments/assets/3922dc86-1601-4d2c-8328-354e55577416" />


The app will have a check for whether the user is an admin and will block access to the metrics dashboard if not. This is hardcoded because we have a limited number of admins and can just use their emails as the key.

<img width="1159" height="362" alt="image" src="https://github.com/user-attachments/assets/9da1fc6c-5bf3-44ce-baa2-7df24fb3f020" />
