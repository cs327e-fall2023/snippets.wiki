Follow this guide to set up your MySQL and Jupyter environments for this class. 

1. Go to the [GCP console](https://console.cloud.google.com/). 
1. From the nav menu, click on **APIs & Services** and select Library. 
1. Type **Compute Engine API** in the search bar and click the Enable button to enable the API. 
1. Type **Cloud SQL Admin API** in the search bar and click the Enable button to enable the API.
1. From the nav menu, go to **IAM** and find your default Compute Engine service account. Click on the pencil icon next to it and **add** the Storage Admin role. **Do not remove the Editor role**. Save the changes.  
1. From the nav menu, click on **SQL** and then click on Create Instance. 
1. From the create an instance screen, click on **Choose MySQL**. 
1. Name your MySQL instance. For example, mysql. 
1. Set a root password. Make sure you remember it!
1. For database version, select MySQL **8.0**. 
1. For region, choose us-central1 (Iowa) 
1. For Zone Availability, click Single and keep the primary zone as Any. 
1. For machine type, accept the default values of high-memory 4 vCPU, 26 GB. 
1. For storage, choose 20 GB SSD and select the Enable automatic storage increases option. 
1. For connections, **check Private IP** and **uncheck Public IP**. Choose the default network for the private connection. This will bring up a window asking you to set up a private services access connection. Click on the SET UP CONNECTION button. This will bring up a side-window. Click on Enable API to enable the Service Networking API and choose Use an automatically allocated IP range. Click Create Connection. Wait patiently until the connection gets created.  
1. Expand backups and <strong>uncheck/disable</strong> point-in-time recovery. 
1. Don't make any other changes. 
1. Click the Create instance button to create your MySQL instance. 
1. While your MySQL instance is being created, go to the [Jupyter Setup Guide](https://github.com/cs327e-spring2022/snippets/wiki/Jupyter-Setup-Guide) to set up your Jupyter notebook environment. 
1. Once your Jupyter environment is running, click on the Jupyter Lab link for your notebook (you may need to refresh the page). 
1. Inside Jupyter, open a terminal window and run the command `sudo apt-get install default-mysql-client`
1. In your home directory, create a `.my.cnf` file with the following content: 

`[mysql]`<br>
`user=root`<br>
`password={password}`<br>
`host={private IP address}`<br>

Replace `{password}` with your actual password and `{private IP address}` with the IP address of your MySQL instance. <br>
**If you don't know how to use vim, refer to [this guide](https://github.com/cs327e-fall2021/snippets/wiki/Creating-.my.cnf-file).**

23. From terminal, run `chmod 600 ~/.my.cnf` to secure your file. 
24. From terminal, run `mysql` to bring up the mysql client. If you're able to connect to your instance, your environment is set up properly. You should see:<br>

`(base) jupyter@notebook:~$ mysql`<br>
`Welcome to the MariaDB monitor.  Commands end with ; or \g.`<br>
`Your MySQL connection id is 154`<br>
`Server version: 8.0.18-google (Google)`<br><br>

`Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.`<br>

`Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.`<br>

`MySQL [(none)]> `<br>

25. Once you have tested connectivity, stop both your MySQL instance and your Jupyter instance. If you forget to stop those resources, you will quickly burn through your GCP credits! Please get in the habit of stopping them when you're done working and restarting them when you're ready to resume. 