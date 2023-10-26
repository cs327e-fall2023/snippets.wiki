#### Part 1: Register for Neo4j Aura 
1. From the GCP console, search 'Neo4j Aura'
1. From the Neo4j Aura page, click the Subscribe button. If you don't have billing permissions on your project, you will see an error. This step should be done by the person who set up the GCP project. 
1. Once you subscribe, you'll need to click on the Enable button to enable the Neo4j Aura API from GCP. 
1. On the API page, click on the Manage via Neo4j button and click Confirm to leave Google. 
1. On the Sign In page, log in with your GCP account. 

#### Part 2: Create Neo4j Instance
1. On the Instances page in Neo4j Aura, click the New Instance button. 
1. On the Create an Instance page, choose the smallest instance size (1 GB of memory, 1 CPU, 2 GB of storage for $0.09/hour), keep the instance name the same, select I understand, and click the Create button. 
1. On the next page, you should see your Instance01 being created. Wait a couple minutes until this completes. 
1. When your instance is running, click on Open to connect to it. 

#### Part 3: Create Sample Dataset
1. In Neo4j Aura, copy the connection URL for your instance. 
1. Open the Neo4j Browser at [https://browser.neo4j.io/](https://browser.neo4j.io/)
1. In the Connect to Neo4j page, paste the connection string and enter your Neo4j username and password. Click Connect. 
1. Once connected to the Neo4j Browser, enter `:play movie-graph` in the editor and click the arrow to run.
1. On the second page of the `:play movie-graph`, click the arrow to run the page that has the CREATE commands that look like this: 

```
CREATE (TheMatrix:Movie {title:'The Matrix', released:1999, tagline:'Welcome to the Real World'})
CREATE (Keanu:Person {name:'Keanu Reeves', born:1964})
CREATE (Carrie:Person {name:'Carrie-Anne Moss', born:1967})
CREATE (Laurence:Person {name:'Laurence Fishburne', born:1961})
CREATE (Hugo:Person {name:'Hugo Weaving', born:1960})
CREATE (LillyW:Person {name:'Lilly Wachowski', born:1967})
CREATE (LanaW:Person {name:'Lana Wachowski', born:1965})
CREATE (JoelS:Person {name:'Joel Silver', born:1952})
```
This creates the movie graph and you should soon see the 171 node labels and 253 relationship types on the left-side of the editor. 

#### Part 5: Install Neo4j Shell
1. Open JupyterLab on GCP
1. Open a terminal and run these commands:
1. `wget https://dist.neo4j.org/cypher-shell/cypher-shell_5.13.0_all.deb`
1. `sudo apt install ./cypher-shell_5.13.0_all.deb`
1. `cypher-shell -v`

The expected output from the previous command is:<br>
`Cypher-Shell 5.13.0`

#### Part 6: Connect to your Neo4j Aura database from JupyterLab
1. From your terminal on JupyterLab, run: `cypher-shell -a <NEO4J_URI> -u neo4j -p <NEO4J_PASSWORD>`

   Replace `<NEO4J_URI>` with your URI and `<NEO4J_PASSWORD>` with your password. Your credentials are in the `credentials.txt` file that you
   downloaded when you created your Neo4j instance. 

   For example: `cypher-shell -h neo4j+s://0a734789.databases.neo4j.io -u neo4j -p password`

The expected output from the previous command is:

```
(base) jupyter@jupyterlab2:~$ cypher-shell -a neo4j+s://0a704781.databases.neo4j.io -u neo4j -p p4vnzZs-dzEeboBLZLSfCX5C9Gm1pdzRKVFJr3qUiXE
Connected to Neo4j using Bolt protocol version 5.3 at neo4j+s://0a704781.databases.neo4j.io:7687 as user neo4j.
Type :help for a list of available commands or :exit to exit the shell.
Note that Cypher queries must end with a semicolon.
neo4j@neo4j> 
```

Your setup is complete. Please go back to the [Neo4j Aura console](https://console.neo4j.io/) and pause your instance. 



