This guide has 12 parts. It walks you through how to set up Trino and Mongo on a Google Cloud VM. 

[Trino](https://trino.io/docs/current/index.html) is a query federation service that allows us to query across diverse database sources, including MySQL, Postgres, MongoDB, and BigQuery. 

### Part 1: Create a VM for running Trino
1. Go to the GCP console and find the Compute Engine page
1. Click on Create Instance
1. On the next page, choose these options:
   * Name: trino
   * Region: us-central1 
   * Machine configuration: E2
   * Machine type: e2-highmem-2 (16G of RAM, 2 vCPUs)
   * Host maintenance: Migrate VM instance (Recommended)
   * OS Version: CentOS
   * OS Version: CentOS 7
   * Boot Disk Size: 20GB
   * Identity and API Access: Compute Engine default account
   * Access Scopes: Set access for each API 
   * BigQuery: Enabled
   * Firewall: Allow HTTP and HTTPS traffic
1. Click Create

### Part 2: Connect to Trino VM
1. Once your Trino VM has been created, click on the down arrow next to the SSH option
1. Choose View gcloud command and then Run in Cloud Shell. This opens up a Cloud Shell terminal at the bottom of your screen 
1. Click the Maximize or Open in New Window option on the right side of the Cloud Shell terminal. 
1. You should see the command `gcloud compute ssh --zone "us-central1-a" "trino" --project "cs327e-fa2023"` (but with your project instead of cs327e-fa2023) 
1. Hit Return to ssh into your Trino VM. You may be prompted to grant Cloud Shell access to your Trino VM. Click Authorize.  

### Part 3: Configure VM for Trino
1. Once connected to your Trino VM over ssh, run the command: `sudo vim /etc/security/limits.conf`
1. Add the following lines to `limits.conf`:
   ```
   trino soft nofile 131072
   trino hard nofile 131072
   trino soft nproc 128000
   trino hard nproc 128000
   ```
1. Run the command: `DISTRIBUTION_NAME=centos`
1. Run the command:    
```
sudo cat <<EOF > adoptium.repo
[Adoptium]
name=Adoptium
baseurl=https://packages.adoptium.net/artifactory/rpm/${DISTRIBUTION_NAME:-$(. /etc/os-release; echo $ID)}/\$releasever/\$basearch
enabled=1
gpgcheck=1
gpgkey=https://packages.adoptium.net/artifactory/api/gpg/key/public
EOF
```
1. Run the command: `sudo mv adoptium.repo /etc/yum.repos.d/`
1. Run the command: `sudo yum install temurin-21-jdk`
1. When prompted, type y to install the jdk
1. Run the command: `java -version`
1. You should see: 
```
openjdk version "21.0.1" 2023-10-17 LTS
OpenJDK Runtime Environment Temurin-21.0.1+12 (build 21.0.1+12-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.1+12 (build 21.0.1+12-LTS, mixed mode, sharing)
```
### Part 4: Install Trino
1. Run the following commands on your trino VM:
1. `sudo yum install wget`
1. `wget https://repo1.maven.org/maven2/io/trino/trino-server-rpm/432/trino-server-rpm-432.rpm`
1. `sudo rpm -i trino-server-rpm-432.rpm --nodeps`
1. `sudo mkdir /etc/trino/catalog`
1.  Run the following command:
```
cat <<EOF > $HOME/tpch.properties
connector.name=tpch
EOF
```
1. `sudo mv $HOME/tpch.properties /etc/trino/catalog/tpch.properties`
1. `sudo service trino restart`
1. `sudo service trino status`
1. You should see something similar to:
```
$ sudo service trino status
Getting status for trino 
Running as 2924
```
1. `tail -500 /var/log/trino/server.log`
1. You should see: `======== SERVER STARTED ========` on the last line of `server.log`. If you see an error, please stop and debug before continuing.
 
### Part 5: Configure database connectors (MySQL, Postgres, Mongo, BigQuery)
1. Start up your MySQL instance and copy its internal IP address
1. Go back to your ssh session, and replace the IP address and password in the command below before running it. 
```
cat <<EOF > $HOME/mysql.properties
connector.name=mysql
connection-url=jdbc:mysql://10.25.208.3:3306
connection-user=root
connection-password=your_password
case-insensitive-name-matching=true
EOF
```
3. Start up your Postgres instance and copy its internal IP address   
4. Go back to your ssh session, and replace the IP address and password in the command below before running it.
```
cat <<EOF > $HOME/postgres.properties
connector.name=postgresql
connection-url=jdbc:postgresql://10.25.208.10:5432/postgres
connection-user=postgres
connection-password=your_password
EOF
```
5. Do not change the command below before running it:
```
cat <<EOF > $HOME/mongo.properties
connector.name=mongodb
mongodb.connection-url=mongodb://127.0.0.1:27017/?directConnection=true
mongodb.case-insensitive-name-matching=true
EOF
```
6. Change the project-id in the command below before running it:
```
cat <<EOF > $HOME/bigquery.properties
connector.name=bigquery
bigquery.project-id=cs327e-fa2023
bigquery.case-insensitive-name-matching=true
bigquery.views-enabled=true
EOF
```
7. If you do an `ls`, you should now see the four configuration files that you created, one per database system. 
8. `sudo mv $HOME/*.properties /etc/trino/catalog/` 
9. `sudo service trino restart`
10. Wait for 60 seconds and run: `sudo service trino status`. Make sure that the service is running before continuing on. <br>

Note: each time you change a configuration file under `/etc/trino/catalog/`, you need to restart Trino to load the change.

### Part 6: Install MongoDB

This is not a typo, we need to install MongoDB on our VM because the trino connector for Mongo doesn't play nicely with Atlas. 

1. Run the following command without making any changes:
```
cat <<EOF > $HOME/mongodb-org-7.0.repo
[mongodb-org-7.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/7/mongodb-org/7.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-7.0.asc
EOF
```
2. `sudo mv $HOME/mongodb-org-7.0.repo /etc/yum.repos.d`
3. `sudo yum install -y mongodb-org`
4. `sudo systemctl start mongod`
5. `sudo systemctl status mongod`
6. You should see something similar to:
```
● mongod.service - MongoDB Database Server
   Loaded: loaded (/usr/lib/systemd/system/mongod.service; enabled; vendor preset: disabled)
   Active: active (running) since Sat 2023-11-18 23:12:25 UTC; 18s ago
     Docs: https://docs.mongodb.org/manual
 Main PID: 4278 (mongod)
   CGroup: /system.slice/mongod.service
           └─4278 /usr/bin/mongod -f /etc/mongod.conf
```
Now create some test data in Mongo:

7. `mongosh`
8. `use college;`
9. `db.createCollection('takes');`
10. `db.takes.insertMany([{'sid': 'kev18', 'cno': 'CS329E'}, {'sid': 'bzen26', 'cno': 'CS329E', 'grade': 'B+'}, {'sid': 'jc', 'cno': 'CS327E'}, {'sid': 'paulg', 'cno': 'CS326E', 'grade': '-A'}, {'sid': 'jerryh', 'cno': 'CS329E'}, {'sid': 'jerryh', 'cno': 'CS327E', 'grade': 'B'}]);`
12. `db.takes.findOne();`

### Part 7: Install the Trino cli on your VM
1. `wget https://repo1.maven.org/maven2/io/trino/trino-cli/432/trino-cli-432-executable.jar`
1. `mv trino-cli-432-executable.jar trino`
1. `chmod +x trino`
1. `sudo mv trino /usr/local/bin`
1.  append `/usr/local/bin` to your `PATH` variable as follows: <br>
    * `vim .bash_profile` <br>
    * change the line in the `.bash_profile` to:<br>
      `PATH=$PATH:$HOME/.local/bin:$HOME/bin:/usr/local/bin`<br>
1. `source .bash_profile`

Note: both partners should go through steps 5 and 6 because each person has a different `bash_profile`. 

7. `trino --version`
8. You should see:
```
$ trino --version
Trino CLI 432
```

### Part 8: Run some basic queries from the Trino cli
1. `trino --server http://localhost:8080`
1. `trino> show catalogs;`
1. You should see:
```
 Catalog  
----------
 bigquery 
 mongo    
 mysql    
 postgres 
 system   
 tpch     
(6 rows)
```
1. Run queries in MySQL:
```
trino> show schemas from mysql;
trino> show tables from mysql.final_project;
trino> select * from mysql.final_project.person;
```
1. Run queries in Postgres:
```
trino> show schemas from postgres;
trino> show tables from postgres.final_project;
trino> select * from postgres.final_project.person;
```
1. Run queries in MongoDB:
```
trino> show schemas from mongo;
trino> show tables from mongo.final_project;
trino> select * from mongo.final_project.person;
```
1. Run queries in BigQuery:
```
trino> show schemas from bigquery;
trino> show tables from bigquery.final_project;
trino> select * from bigquery.final_project.person;
```

### Part 9: Install the Trino cli on JupyterLab
1. Open JupyterLab and run the following commands in a terminal window:
1. wget https://repo1.maven.org/maven2/io/trino/trino-cli/432/trino-cli-432-executable.jar
1. mv trino-cli-432-executable.jar trino
1. chmod +x trino
1. sudo mv trino /usr/local/bin

Note: `/usr/local/bin` should already be in your PATH, you don't need to add it in this case.  

### Part 10: Connect to Trino from JupyterLab
1. Open the GCP console and go to the Compute Engine page
1. Copy the private IP of your Trino VM
1. Go back to JupyterLab and open a terminal window
1. Replace the IP address from the command below and then run it:
`trino http://10.128.0.5:8080`
1. `trino> show catalogs;`
1. You should see the same output as earlier. 

Your setup is now complete! 

### Part 11: Restarting Trino and MongoDB:
You'll need to stop your Trino VM in addition to JupyterLab, MySQL, and Postgres. When you start it back up, the Trino service will need to be manually restarted as: <br>
`sudo service trino start`<br><br>
MongoDB should restart automatically, you can check that it is running as follows:<br>
`sudo systemctl status mongod`<br><br>
If MongoDB is not running, start it up as follows:<br>
`sudo systemctl start mongod`

### Part 12: Configure Mongo to allow remote connections:

1. SSH into your Trino VM (refer to Part 2 if you have questions on how to SSH):
1. `sudo vim /etc/mongod.conf`
1. Inside the `/etc/mongod.conf` file, replace `bindIp: 127.0.0.1` with: `bindIp: 0.0.0.0`
1. Type: `:wq!` to save the file and quit vim
1. `sudo systemctl restart mongod` to restart MongoDB
1. `sudo systemctl status mongod` to make sure that Mongo is active
1. Go back to your `final-project-mongodb.ipynb` and after changing the HOST and url variables, you should be able to connect to your new MongoDB server and run the rest of the cells in your notebook