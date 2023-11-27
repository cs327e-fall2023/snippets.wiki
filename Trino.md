Follow these steps to set up your environment for [Trino](https://trino.io/docs/current/index.html). Trino is the query federation engine that we are using to query across MySQL, Postgres, Mongo, and BigQuery databases. 

### Part 1: Create a VM for running trino

1. Go to the GCP console and find the Compute Engine page
1. Click on Create Instance
1. On the next page, choose these options:
   * Name: trino
   * Region: us-central1 
   * Machine configuration: E2
   * Machine type: e2-highmem-2 (16G of RAM, 2 vCPUs)
   * OS Version: CentOS
   * OS Version: CentOS 7
   * Boot Disk Size: 20GB
   * Identity and API Access: Compute Engine default account
   * Access Scopes: Set access for each API 
   * BigQuery: Enabled
   * Firewall: Allow HTTP and HTTPS traffic
1. Click Create

### Part 2: Connect to trino VM
1. Once your trino VM has been created, click on the down arrow next to the SSH option
1. Choose View gcloud command and then Run in Cloud Shell. This opens up a Cloud Shell terminal at the bottom of your screen 
1. Click the Maximize or Open in New Window option on the right side of the Cloud Shell terminal
1. Hit Return to ssh into your trino VM. You may be prompted to grant Cloud Shell access to your trino VM. Click Authorize.  

### Part 3: Configure VM for trino
1. Once connected to your trino VM over ssh, run the command: `sudo vim /etc/security/limits.conf`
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
### Part 4: Install trino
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
9. `sudo service trino restart`<br>

Note: each time you change a configuration under /etc/trino/catalog/, you should restart trino to load the changes.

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
1. `sudo mv $HOME/mongodb-org-7.0.repo /etc/yum.repos.d`
1. `sudo yum install -y mongodb-org`
1. `sudo systemctl start mongod`
1. `sudo systemctl status mongod`