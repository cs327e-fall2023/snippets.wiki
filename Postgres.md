Follow this guide to set up your Postgres database environment for this class.

1. Go to the [GCP console](https://console.cloud.google.com/). 
1. From the nav menu, click on **SQL** and then click on Create Instance. 
1. From the create an instance screen, click on **Choose PostgreSQL**. 
1. Name your Postgres instance. For example, postgres. 
1. Set a root password and make sure you remember it!
1. For the database version, choose PostgreSQL 15. 
1. For the Cloud SQL edition, choose Enterprise. 
1. For the preset, choose Sandbox. 
1. For the region, choose us-central1 (Iowa).
1. For the zonal availability, select Single zone. 
1. Click on Customize your instance
1. Expand the Connections section and **uncheck Public IP** and **check Private IP**. For the network, choose default. 
1. Don't make any other changes. 
1. Click the Create Instance button at the bottom of the page to create your Postgres instance. 
1. While your instance is coming up, go to Vertex AI and start up your Jupyter Lab instance. 
1. Inside Jupyter Lab, open a terminal window and run the following commands:
1. `sudo apt update`
1. `sudo apt -y install gnupg2`
1. `wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`
1. `echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" |sudo tee /etc/apt/sources.list.d/pgdg.list`
1. `sudo apt update`
1. `sudo apt -y install postgresql-client-15`
1. Create a `.bash_profile` file in your home directory ([similar to creating the cnf file](https://github.com/cs327e-fall2021/snippets/wiki/Creating-.my.cnf-file)) with the following lines:

`export PGDATABASE=postgres`<br>
`export PGHOST={private IP}`<br>
`export PGPORT=5432`<br>
`export PGUSER=postgres`<br>
`export PGPASSWORD={password}`<br>

16. Run `source .bash_profile` to set the environment variables or just open a new terminal window.
17. Run `psql` to bring up the postgres client. If your output looks like this, your Postgres setup is complete. 

```
(base) jupyter@jupyterlab:~$ psql
psql (15.4 (Debian 15.4-1.pgdg110+1), server 15.2)
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off)
Type "help" for help.`

postgres=>
```

18. If your output looks similar to this one, your setup is complete. If you got an error, double check your IP address and password. Once you are done, please remember to stop your Postgres instance. 