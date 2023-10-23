#### Part 1: Register for Neo4j Aura 
1. From the GCP console, search 'Neo4j Aura'
1. From the Neo4j Aura page, click the Subscribe button. If you don't have billing permissions on your project, you will see an error. This step should be done by the person who set up the GCP project. 
1. Once you subscribe, you'll need to click on the Enable button to enable the Neo4j Aura API from GCP. 
1. On the API page, click on the Manage via Neo4j button and click Confirm to leave Google. 
1. On the Sign In page, log in with your GCP account. 

#### Part 2: Create Neo4j Instance
1. On the Instances page in Neo4j Aura, click the New Instance button. 
1. On the Create an Instance page, choose the smallest instance size (1 GB of memory, 1 CPU, 2 GB of storage for $0.09/hour), keep the instance name the same, select I understand, and click the Create button. 
1. On the next page, you should see your Instance01 being created. Wait a couple of minutes until this completes. 
1. When your instance is running, click on connect to it. 

#### Part 3: Create Sample Datasets
1. In Neo4j Aura, copy the connection URL for your instance. 
1. Open the Neo4j Browser at [https://browser.neo4j.io/](https://browser.neo4j.io/)
1. In the Connect to Neo4j page, paste the connection string and enter your Neo4j username and password. Click Connect. 
1. Once connected to the Neo4j Browser, enter :play movie-graph in the top field and click the arrow to run. 

#### Part 4: Install Neo4j Shell
1. Open JupyterLab on GCP
1. 


