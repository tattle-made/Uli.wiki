## Overview
The source code for Uli's browser extension is contained within the `browser-extension` directory. You can read our [learning guide](https://github.com/tattle-made/Uli/wiki/%5Bdraft%5D-Learning-Guide) to know more about the various components that make up the browser extension.

The code is primarily broken into two folders, `plugin` and `api-server`.

| Directory  | Description                                                    |
| ---------- | -------------------------------------------------------------- |
| plugin     | code for browser extension - essentially the frontend        |
| api-server | a rest server for storing user preferences and archived tweets - essentially the backend |

## Prerequisites : 
- npm : v9.6.7^
- nodejs : v18.17.1^
- Docker: 20.10.7

## Cloning the Repository and Installation
Clone the repository and navigate to the `browser-extension` folder.
```sh
git clone https://github.com/tattle-made/Uli.git
cd Uli/browser-extension/
```

Next, install all the necessary packages in the `api-server` and `plugin` folders. 
```sh
cd api-server && npm install
cd ..
cd plugin && npm install
cd ..
```
We've completed step 1 – Uli is cloned, and all the required browser extension libraries are now installed. 

## Step 2 -  Basic Setup
1. Add Credentials for API server - Navigate to the `api-server` folder and create a new file called `development.env` with the following content.
Add this content inside the `development.env` file.
```
NODE_ENV=development
AWS_BUCKET_NAME=XXXXXXXXXXX
SERVICE_AWS_ACCESS_KEY_ID=XXXXXXXXXX
SERVICE_AWS_SECRET_ACCESS_KEY=XXXXXXX
DB_HOST: XXXXXXXXXXX
DB_USERNAME: XXXXXXXXXXX
DB_PASSWORD: XXXXXXXXXXX
DB_FIELD_ENCRYPTION_KEY=very-secure-key
```
2. Change the control characters of `entrypoint.sh` file.
```sh
dos2unix entrypoint.sh
```
3. Next, navigate to the `plugin` folder and include the following code in the `manifest.json` file. Add this entry to the `connect-src` section within the `content_security_policy` in the `manifest.firefox.json` file.
```
http://localhost:3000 ws://localhost
```
Your `content_security_policy` in the `manifest.firefox.json` should now look like this. 
```json
    "content_security_policy": {
        "extension_pages": "default-src 'none'; connect-src http://localhost:3000 ws://localhost https://ogbv-plugin.tattle.co.in/ https://uli-media.tattle.co.in/; font-src https://fonts.gstatic.com; object-src 'none'; script-src 'self'; style-src https://fonts.googleapis.com 'self' 'unsafe-inline'; img-src https://uli-media.tattle.co.in/; base-uri 'none'; form-action 'none'; frame-ancestors 'none'; report-uri 'none';"
    },
```

## Step 3 - Starting the Development Server
1. Now to begin the backend development server for coding, run the following command in the terminal within the `browser-extension` folder. 
```sh
docker-compose up
```
If you get `ERROR: Unknown database 'uli_dev'`, the database was not successfully created and database migration failed. Manually create the `uli_dev` database by logging into `http://localhost:8080/` using the username and password from `Uli/browser-extension/api-server/db/config/config.js` and execute the following.
```sh
docker-compose down -v
docker-compose up
```
You should now see database migration in the logs.

2. Next, we have to start the backend server.
```sh
docker exec -it api-server nodemon index.js
```
You can also manually access the `api-server` container within Docker Desktop. Inside the container's terminal, run the command `nodemon index.js` after navigating to the `api-server` in Docker Desktop.

Now, you have successfully started the development server.
2. Now, to run the plugin development server, navigate to the `plugin` folder. You'll need to modify the `plugin/package-json` file as described below.
- replace the command `cp` with `copy`
- replace the front slashes in all the file paths to double back slashes
3. Now run the following command to begin local plugin development. 
```sh
1. For Chrome : npm run dev:chrome
2. For Firefox : npm run dev:firefox
```
This command will create a `-p` and a `dist` folder
The `dist` directory should now have the following structure.
```
dist/
    background.js
    content-script.js
    content-script.js.map
    icon16.png
    icon32.png
    manifest.json
    options.html
    options.js
    options.js.map
```

## Load Uli on Firefox
Once you run the `npm run dev:chrome` command or the `npm run dev:firefox`, a `dist` folder will be created. This folder contains the unreleased extension. Load it in your browser to see the extension in action and develop it further. 

To load Uli
   * Go to `Setup` by executing `about:debugging` in the address bar (where you enter url's and do your web searches)
   * Next, Click on `This Firefox` in the left-hand sidebar. 
   * You will now see a `Temporary Extensions` dropdown. Within it, click on the `Load Temporary Add-on..` button and load **any single file from the dist folder**. This will load the extension into the browser. 
   * To see the extension in action, you will have to open a new tab. 

Uli is all setup on Firefox. 

Try the steps mentioned in [this video](https://www.youtube.com/watch?v=2IBZzbQs6UU) to try Uli out


