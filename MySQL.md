Follow this guide to set up your MySQL and Jupyter environments for this class. 

1. Go to the [GCP console](https://console.cloud.google.com/). 
1. From the nav menu, click on **APIs & Services** and select Library. 
1. Type **Compute Engine API** in the search bar and click the Enable button to enable this API. 
1. Type **Cloud SQL Admin API** in the search bar and click the Enable button to enable this API.
1. From the nav menu, go to **IAM** and find your default Compute Engine service account. Click on the pencil icon next to it and **add** the Storage Admin role. **Do not remove the Editor role**. Save the changes.  
1. From the nav menu, click on **SQL** and then click on Create Instance. 
1. From the create an instance screen, click on **Choose MySQL**. 
1. Name your MySQL instance. For example, mysql. 
1. Set a root password. Make sure you remember your password!
1. For the database version, select MySQL **8.0**. 
1. For the Cloud SQL edition, choose Enterprise. 
1. For the preset, choose Sandbox (2 vCPU, 8 GB RAM, 10 GB disk). 
1. For region, choose us-central1 (Iowa) 
1. For zone availability, click Single zone. 
1. Click on customize your instance and expand the Connections section. 
1. Under Connections, **check Private IP** and **uncheck Public IP**. Choose the default network for the private connection. This will bring up a new window asking you to set up a private services access connection. Click on the SET UP CONNECTION button. This will bring up a side-window. Click on Enable Service Networking API and choose Use an automatically allocated IP range. Click on Continue and Create Connection. Wait a couple of minutes until the private connection gets created.  
1. In the Data Protection section, uncheck Enable point-in-time recovery to turn off binary logging.
1. Don't make any other changes. 
1. Click the Create Instance button to create your MySQL instance. 
1. While your MySQL instance is being created, go to the [Jupyter Setup Guide](https://github.com/cs327e-spring2023/snippets/wiki/Jupyter) to create your Jupyter notebook environment. 
1. Once your Jupyter environment is running, click on the OPEN JUPYTERLAB link. 
1. Inside Jupyter, open a terminal window and run the command `sudo apt-get install default-mysql-client`
1. In your home directory, create a `.my.cnf` file with the following content: 

`[mysql]`<br>
`user=root`<br>
`password={password}`<br>
`host={private IP address}`<br>

Replace `{password}` with your actual password and `{private IP address}` with the IP address of your MySQL instance. Do not change the first two lines of the file. **If you don't know how to use vim, refer to [this guide](https://github.com/cs327e-fall2023/snippets/wiki/.my.cnf).**

23. From terminal, run `chmod 600 ~/.my.cnf` to secure your file. 
24. From terminal, run `mysql` to bring up the mysql client. If you're able to connect to your MySQL instance, your environment is set up properly. You should see this output:<br>

```
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 58
Server version: 8.0.31-google (Google)

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]> 
```

If you don't see this output, double check your IP address and password. If you get stuck, come to Office Hours to troubleshoot. <br>

25. Once you have successfully tested your connectivity, your setup is complete. However, you still need to stop your MySQL and Jupyter instances. If you forget to do so, you will quickly run out of GCP credits! You can stop Jupyter by selecting the instance and clicking on the Stop button at the top. Similarly, click on the MySQL instance and at the top of the page, you will find a Stop button. Please get in the habit of stopping all of your resources (Jupyter Lab, MySQL, Postgres, etc.) when you're not using them so that your GCP credits can last through the end of the term.