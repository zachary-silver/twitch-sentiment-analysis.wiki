# Deploying the Application

There are 4 applications and 1 database that must be deployed for the dashboard to function as intended. A Flask server which analyzes message sentiments, an Express server which fulfills requests made by the web client, a chatbot which retrieves Twitch messages, the dashboard web client itself, and a MongoDB database which stores users and messages. From this point on, root will refer to the root directory of this cloned repository.

### MongoDB Database

In order to install MongoDB, follow the instructions found on: [MongoDB Installation]( https://docs.mongodb.com/manual/installation/)

No further database setup is required beyond ensuring that the mongod process is running before starting the Express server and chatbot.

### Flask Server

From the root/server/flask directory run:

`pip install -r requirements.txt`

`export FLASK_APP=api.py`

`export FLASK_ENV=production`

`flask run --host=localhost --port=8080`

The port number can be changed to your liking, so long as this change is reflected in the Express server’s .env file.

### Express Server

Before running the server you must update the .env file that exists in root/server/express with the appropriate values. Two of which, TWITCH_CLIENT_ID and TWITCH_SECRET, require a client ID and client secret acquired from Twitch by registering the application.

In order to register the application, follow the instructions found on: [Twitch Application Registration](https://dev.twitch.tv/docs/authentication#registration)

Additionally a hard to guess value should be assigned to SESSION_SECRET for secure session management within the application.

Then, from the root/server/express directory run:

`npm install`

`npm start`

### Chatbot

Before running the chatbot, an OAUTH token must be generated and assigned to the TWITCH_IRC_TOKEN variable in the .env file within root/server/express.

In order to generate the token, follow [this link](https://twitchapps.com/tmi/) and click connect.

Then, from the root/server/express directory run:

`node chatbot.js`

### Web Client

Before running the web client, the two environment variables, REACT_APP_SERVER_URL and REACT_APP_CLIENT_URL in the .env file within the root/client directory must both point to wherever the express server and web client are being hosted respectively.

From the root/client directory run:

`npm install --legacy-peer-deps`

`npm start`
