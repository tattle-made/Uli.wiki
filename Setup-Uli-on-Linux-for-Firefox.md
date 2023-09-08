## Prerequisites : 
- npm : v9.6.7^
- nodejs : v18.17.1^
- Docker: 20.10.7

## Get Uli Source Code
```
git clone https://github.com/tattle-made/Uli.git
cd Uli
```

##  Add Credentials
the REST API server for Uli requires certain credentials to be setup in a file named `development.env`. Run `touch browser-extension/development.env` to create the file. Open the file and copy-paste the following : 
```bash
NODE_ENV=development
AWS_BUCKET_NAME=
SERVICE_AWS_ACCESS_KEY_ID=
SERVICE_AWS_SECRET_ACCESS_KEY=
DB_HOST=uli_dev
DB_USERNAME=tattle
DB_PASSWORD=tattle_pw
DB_FIELD_ENCRYPTION_KEY=very-secure-key
```
The missing values can be ignored for now. You can read the credential guide to fully understand how to fill it. You can also reach out to uli_support@tattle.co.in to get some keys that will work with our sandbox environment.

# Start Database and the API server
We will use docker to start a SQL server that will be accessible on port 3306. Run `cd browser-extension` and `docker-compose up db db-gui api-server`. This brings up a SQL service and a SQL web GUI service. Run `docker ps` to verify. 
Your output should look something like this : 
```bash
CONTAINER ID   IMAGE                                    COMMAND                  CREATED              STATUS          PORTS                                                                              NAMES
f15a12c199d3   browser-extension_api-server             "/entrypoint.sh node…"   33 seconds ago       Up 32 seconds   0.0.0.0:3000->3000/tcp, :::3000->3000/tcp                                          api-server
f87165bfc8f3   adminer                                  "entrypoint.sh php -…"   About a minute ago   Up 33 seconds   0.0.0.0:8080->8080/tcp, :::8080->8080/tcp                                          browser-extension_db-gui_1
3aacd6a0ff55   mysql                                    "docker-entrypoint.s…"   2 days ago           Up 33 seconds   0.0.0.0:3306->3306/tcp, :::3306->3306/tcp, 33060/tcp                               browser-extension_db_1
```
To verify if the db gui is working well, visit localhost:8080