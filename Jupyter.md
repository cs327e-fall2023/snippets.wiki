Follow this guide to set up your Jupyter notebook environment for this class. 

1. Go to the [GCP console](https://console.cloud.google.com/). 
1. Type "Vertex AI" in the search bar and go to the Vertex AI page. 
1. Click on Workbench from the left-hand menu. 
1. You should see an Enable Notebooks API link at the top of the page. Click on it to Enable the Notebooks API.  
1. Once the API is enabled, click on the **+ New Notebook** button to create a new instance. 
1. Choose **Python 3**. 
1. On the new notebook screen, enter a name for your notebook (e.g. notebook). 
1. For the region, choose us-central1 (Iowa). 
1. For the zone, accept the default value.
1. Click the **Advanced Options** link to customize your notebook.  
1. In the environment section, choose Debian 10 and Python 3 with Intel MKL. 
1. Choose **n1-standard-8** for the machine type. 
1. Do not change the disk settings. They should both be Standard Persistent Disk and sized at 100G for the boot disk and 100G for the data disk. 
1. Don't make any other changes. 
1. Click the **Create button** at the bottom of the page to create your Jupyter instance. 
1. This completes your notebook setup. Please remember to stop your notebook when you done using it. If you forget to stop it, you will quickly run out of GCP credits! You can stop the notebook by selecting the notebook and clicking on Stop. Try to get in the habit of stopping your resources whenever you are not using them. 