Follow this procedure to set up your MongoDB environment for this class. 

## Register for Atlas
1. Go to the GCP console and open MongoDB Atlas from the Partner Solutions section. 
1. On the MongoDB Atlas (Pay as You Go) page, click on the Subscribe button. _Note: If you get an error, that means that you don't have access to the billing account and your parter will need to do this step. 
1. Create an account on mongodb.com. Note: each partner needs to do this step. 
1. Once you have a registered for an your account, you should be redirected to Atlas or go to https://cloud.mongodb.com if you are not redirected. 
1. On the Welcome to Atlas page, choose these options:
   - What is your primary goal? **Learn MongoDB.**
   - How long have you been developing software with MongoDB? **New to MongoDB.**
   - What programming language are you primarily building on MongoDB with? **Python.**
   - What kind(s) of data will your project use? Other. 
   - Will your application include any of the following architectural models? **None.** 
   - Click finish.   
1. From the Atlas overview page, click the create button to create a new deployment. 

## Create Cluster
1. Click Shared to create a free shared cluster and choose Google Cloud as the provider. 
1. Choose Iowa as the region and keep the other default values. 
1. Click Create Cluster. Wait for a few seconds for the cluster to get created. 
1. Once created, you will see it show up in the Overview page. 
1. In the database deployment section of the Overview page, click on the Load Sample Data button. Wait about 5 minutes. 
1. Once all the sample data has been loaded, the database deployment will show the message "Sample dataset successfully loaded". 
1. Click on the Browse Collections button and make sure you have 9 collections listed (sample_airbnb - sample_weatherdata). 

## Whitelist IP
1. Back in the GCP console, start up your JupyterLab environment. 
1. Open the Compute Engine page and find the external IP address assigned to your JupyterLab. Copy the address. 
1. Open Atlas and click on the Network Access link from the left-hand navigation. 
1. Click the Add IP address button. 
1. In the Access List Entry field, enter your IP address. 
1. In the Comment field, enter a descriptive name e.g. jupyter2. 
1. Click the Confirm button. 

## Install MongoDB shell (mongosh)
1. Go to JupyterLab and open a terminal
1. From the terminal, run these commands to install the MongoDB shell known as mongosh
1. 
 


 
