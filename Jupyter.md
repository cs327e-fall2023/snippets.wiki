Follow this guide to set up your Jupyter notebook environment for this class. 

1. Go to the [GCP console](https://console.cloud.google.com/). 
1. Type "Vertex AI" in the search bar and go to the Vertex AI page. 
1. Click on Workbench from the left-hand menu. 
1. You should see an Enable Notebooks API link at the top of the page. Click on it to enable this API.  
1. Once the API is enabled, click on the **+ New Notebook** button at the top of the page. 
1. On the new notebook screen, enter a name for your notebook VM (e.g. notebook). 
1. For the region, choose us-central1 (Iowa) and for the zone, accept the default value.
1. For the OS, choose Debian 11. 
1. For the environment, choose **Python 3 (with Intel MKL)**. 
1. Keep the defaults for network (default), machine type (n1-standard-4), and disk (100 GB).  
1. Do not change any other settings.
1. Click the **Create button** at the bottom of the page to create your instance. 
1. Once your instance comes up, you can click on the Jupyter Lab link to start using it. 
1. Your Jupyter Lab setup is complete, but you need to stop your instance before you leave this page. If you forget to stop it, you will quickly run out of GCP credits! You can stop the notebook by selecting the notebook and clicking on the Stop button at the top. Please get in the habit of stopping all of your resources (Jupyter Lab, MySQL, Postgres, etc.) when you are not using them so that your GCP credits will last through the end of the term. 