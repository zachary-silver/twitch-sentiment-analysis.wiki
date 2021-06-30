# Documentation

## Overview

This application consists of 5 components: A React web client, Express web server, Flask web server, MongoDB database, and a Node chatbot. Each component and its purpose will be covered in detail, with a description of their logical file structures when necessary, relevant data structures, and important functions. A simplified sequence diagram of a typical use case is shown below.

![Dashboard Sequence Diagram](https://raw.githubusercontent.com/zachary-silver/twitch-sentiment-analysis/master/client/public/Dashboard%20Sequence%20Diagram.jpg)

Further references to root within this document will refer to the root directory of this repository containing the client/ and server/ subdirectories. Every subdirectory pertaining to a component of the application that must be deployed has a corresponding README file associated with it. These READMEs contain basic dependency installation and deployment instructions.

## Web Client (root/client)

The dashboard web client is written in Javascript using the React framework and provides the user with a simple interface to visualize their chat messages’ sentiments.

### Logical File Structure

The logical file structure is expressed in relation to the flow of data through the application via the passing of React props from parent component to child component. As a result, not all files are included but may be referenced when needed. The root of the logical file structure is located at root/client/src/App.js. Both props and components are referenced as React specific concepts but can largely be interchanged with inherited data (props) and class or function (component) respectively.

![Logical File Structure](https://github.com/zachary-silver/twitch-sentiment-analysis/blob/master/client/public/Logical%20File%20Structure.jpg?raw=true)

### App.js

The App component makes a fetch request to the Express server’s /twitch/user route to acquire the current user’s session. If the current user has an active session, a session object containing user specific information is passed down to the child Header and Body components. If there is no active session associated with the user, an empty session object is passed. Child components are implemented and expected to use the existence of the session object’s properties, or lack thereof, as an indicator of whether or not there is an active session.

* Javascript Arrays are indicated by “[ ]”, Objects are indicated by “{ }”, and 0 or more is indicated by “...”.

| Variable   | Definition |
| ---------- | ---------- |
| session    | `{ accessToken: String, refreshToken: String, id: String, login: String, display_name: String, type: String, broadcaster_type: String, description: String, profile_image_url: String, offline_image_url: String, view_count: Number, email: String, created_at: String }` |

### Header.js

The Header component only requires the user session to be passed down as a prop in order to display the user’s Twitch name in the center of the header and to pass it on to the LoginButton component.

### LoginButton.js

Depending on the properties of the session object passed to it, the LoginButton component will either display the text “Login” and redirect the user to the express server’s /twitch/login route or display the text “Logout” and make a fetch request to the Express server’s /twitch/logout route to clear the current session and redirect the user back to the dashboard upon being clicked.

### Body.js

The Body component simply acts as a structural wrapper for the SentimentGraph component.

### SentimentGraph.js

The SentimentGraph component is considered to be the primary component of the web application and contains the largest number of data members as a result. It’s the immediate parent component of the SentimentGraphOptions, SentimentGraphStats, Info, Legend, and StackedLineGraph components. This component’s state variables and their structures are defined below.

| Variable   | Definition |
| ---------- | ---------- |
| messages   | `[ { sentiment: Number, time_stamp: Number } ... ]` |
| fromDateTime | `Date` |
| toDateTime | `Date` |
| timeFrame | `String` |
| minDate | `Date` |
| graphData _*There should always be three elements with ids of corresponding to each sentiment label_ | `[ { id: Number, color: String, data: [ { ‘x’: Number, ‘y’: Number }, ... ], margin_of_error: Number }, { *same definition as previous }, { *same definition as previous } ]` |
| positiveStats | `{ precision: Number, recall: Number, f1-score: Number, support: Number, margin_of_error: Number }` |
| negativeStats | `*same definition as positiveStats` |
| neutralStats | `*same definition as positiveStats` |
| averages | `*same definition as positiveStats` |
| accuracy | `Number` |
| infoSelected | `Boolean` |
| loading | `Boolean` |

There are 3 important fetch request functions that belong to this component and are worth describing below.

| Function   | Description |
| ---------- | ----------- |
| fetchMinDate() | _Makes a fetch request to the Express server’s /twitch/messages/oldest route and sets the minDate state variable to the resultant message time stamp’s Date or to the current Date if there’s no valid response._ |
| fetchModelReport() | _Makes a fetch request to the Express server’s /twitch/report route, calculates the margin of error for positive, negative, neutral, and macro average stats in the response Object, and sets the positiveStats, negativeStats, neutralStats, averages, and accuracy state variables accordingly._ |
| fetchMessages() | _Makes a fetch request to the Express server’s /twitch/messages/:from-:to/:page route and sets the messages state variable to the result._ |

A few of the state variables and their purpose require further explanation.

The timeFrame state variable is used to determine how messages are bucketed, or more directly put, what “x” values they are assigned to when generating the graphData state variable. Valid timeFrames are defined in Util.js as Hour, Day, and Week and bucket messages into minute, hour, or day intervals respectively from the time specified in the fromDateTime state variable.

The graphData state variable’s structure is defined as is for the purposes of using it with the data visualization library that is leveraged to display the stacked line graph. Each data entry must have an id (sentiment label), a color (line and background color), and an array of x, y data points (x being minutes, hours, or days ahead of fromDateTime, and y being the number of messages).

The positiveStats, negativeStats, neutralStats, averages, and accuracy state variables all come from the Flask server and reference the sentiment analysis model used to analyze messages. The only additional piece of information calculated by the web client is the margin of error for each measurement of precision.

### SentimentGraphOptions.js

The SentimentGraphOptions component is responsible for providing the 7 different options available to the user displayed above the graph stats and stacked line graph itself. In order to do so, it’s passed the fetchMessages, setTimeFrame, setInfoSelected, setFromDateTime, and setToDateTime functions as props.

### SentimentGraphStats.js

The SentimentGraphStats component computes and displays the total messages, positive messages, negative messages, neutral messages, and net message sentiment given the graphData state variable passed as a prop. These must be calculated given the graphData state variable and not the messages state variable because they must correspond to the currently viewed data.

### Info.js

The Info component is responsible for providing the Sentiment Analysis Model Breakdown view. It does so by creating a table view of the positiveStats, negativeStats, neutralStats, averages, and accuracy state variables passed down as props.

### Legend.js

The Legend component displays the color coded legend inside the stacked line graph.

### StackedLineGraph.js

The StackedLineGraph component leverages the [nivo React library](https://www.npmjs.com/package/nivo) to display the stacked line graph. This component also takes the given graphData state variable passed down as a prop and generates an upper and lower bound for the message counts given the margin of error for each semantic label to be displayed as an estimated range instead of a single line for each.

### Footer.js

The Footer component is empty and only serves a structural purpose.

## Node Chatbot (root/server/express)

The chatbot is written in Javascript, leverages the [tmi.js Twitch IRC library](https://tmijs.com/), and is located at root/server/express/chatbot.js. While the chatbot is an essential component of the entire application, it acts largely independently from the rest. The chatbot’s sole purpose is to listen for any and all messages sent to registered users’ chat channels and store them in the MongoDB database.

### Chatbot.js

Upon starting up the chatbot, the chatbot will connect to and query the database for all registered users. After receiving all registered users, the chatbot authenticates with Twitch’s servers before it can connect to all the users’ chat channels. It then buffers and writes messages to the database 1,000 messages at a time.

The chatbot queries the database for registered users, authenticates with Twitch’s servers, and reconnects to the chat channels at 10 minute intervals so that the chatbot doesn’t get timed out of the chat channels by Twitch and newly registered users can begin having their chat messages retrieved no longer than 10 minutes after logging in for the first time. A simplified sequence diagram of the chatbot’s functionality is shown below.

![Chatbot Sequence Diagram](https://raw.githubusercontent.com/zachary-silver/twitch-sentiment-analysis/master/client/public/Chatbot%20Sequence%20Diagram.jpg)

## Express Server (root/server/express)

The Express server is written in Javascript and acts as a mediator between MongoDB, Twitch, and the web client. The root of this application is located at root/server/express/app.js.

### app.js

This file handles setting up cookie-based session management, cors, the /twitch route, and other driver/configuration code.

### routes/twitch.js

This file contains the majority of the code in the Express server and provides all the routes available to the web client. The [passport library](http://www.passportjs.org/) is leveraged to help with the Twitch authentication flow.

There are 3 important routes that exist in this file and are worth describing below.

| Route   | Description |
| ------- | ----------- |
| /messages/:from-:to/:page | _This route is used to retrieve messages from the database within a certain time range, send the messages to the Flask server to be analyzed, and return the results. This route supports pagination and a page size of 100,000 messages is used. Responses are returned in the form of:_ `{ messages: [ { sentiment: Number, time_stamp: Number }, ... ], nextPage: Number }` _While there are more messages to be returned in the given time range, nextPage should always take the value of :page + 1, otherwise a value of :page indicates there are no more pages. A nextPage value of -1 is used to indicate an error._ |
| /messages/oldest | _This route is used to retrieve the oldest message stored in the database belonging to the active session user’s channel. Responses are returned in the form of:_ `{ message: { time_stamp: Number, content: String } }` _A message value of null is returned to indicate an error._ |
| /report | _This route is used to retrieve the sentiment analysis model report given by the Flask server. Responses are returned in the form of:_ `*see /report route in Flask Server` _An Object property called error is added and given a description of what went wrong to indicate an error._ |

## Flask Server (root/server/flask)

The Flask server is written in Python and computes the sentiments of messages as well as returns a statistical report of the loaded model’s performance. However, besides using the model, everything else related to sentiment analysis is handled within the analysis subdirectory. The server file is located at root/server/flask/api.py.

### api.py

This file provides 2 routes that are used by the other components of the application and are described below.

| Route   | Description |
| ------- | ----------- |
| /predict | _This is a POST route used to retrieve the sentiments of supplied chat messages. Supplied messages are expected to be in the JSON form of:_ `{ messages: [ { time_stamp: Number, content: String }, ... ] }` _Responses are returned in the form of:_ `{ sentiments: [ Number, ... ] }` _The value of sentiments is an array of 0s, 1s, and -1s corresponding to a neutral, positive, or negative message respectively. Each sentiment is located at the same index the analyzed message was received._ |
| /report | _This is a route used to retrieve the statistical breakdown of the sentiment analysis model being used in the /predict route. Responses are returned in the form of:_ `{ 0: { f1-score: Number, precision: Number, recall: Number, support: Number }, 1: { *same as previous }, -1: { *same as previous }, macro avg: { *same as previous }, weighted avg: { *same as previous } }` |

### analysis/analyze.py

This file provides the functions necessary to save and load a model, preprocess messages, load training and test data, predict messages, get a model report, and train a model.

### analysis/models

The random forest model used (rf.joblib) and other saved models can be found in this subdirectory.

### analysis/data and analysis/lexica

The data subdirectory contains the labeled Twitch dataset (labeled_dataset.csv) while the lexica subdirectory contains the Twitch lexicon used (emote_average.tsv).

## Sentiment Analysis Model

The sentiment analysis model used by the Flask server is a random forest classifier. Higher overall accuracy was achieved over the other tested alternative multi-layer perceptron (MLP) model with the training strategies that were employed. All model training is done by leveraging the [scikit-learn machine learning library](https://scikit-learn.org/stable/index.html).

### Training and Validation Data

A combination of a labeled dataset of 1923 Twitch messages and a lexicon of 101 Twitch emotes were used to train the model with an 80/20 training/validation split.

The weight of Twitch emotes was experimentally increased during training to see if it would increase the accuracy of either model. No amount of additional weight given to emotes resulted in an increase of accuracy until the emotes alone accounted for a sufficiently large portion of the entire training and validation set. As a result, no additional weight was given to emotes in the final model.

An additional 1923 labeled Twitter messages were experimentally added to see if the content of the messages were similar enough to Twitch messages, resulting in an increase in predictive accuracy. This also proved to be untrue, resulting in a lower overall accuracy and were left out as a result.

### Text Preprocessing

Considering how short Twitch messages often are, minimal preprocessing was done to achieve better predictive accuracy. All single quotes, names as indicated by a prefixed ‘@’ symbol, non-unicode word characters, stop words, and duplicate white space are removed from messages. Additionally, trailing and leading whitespace are removed and all characters are set to lowercase.

Further preprocessing was experimented with but only led to lower accuracy.

### Vectorizer

A [TF-IDF vectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html?highlight=tfidfvectorizer#sklearn.feature_extraction.text.TfidfVectorizer) was used to vectorize messages with a feature size of 1000, minimum document frequency of 1, and maximum document frequency of 80%. All three values were experimentally found to yield the highest accuracy with the given dataset.

### Random Forest Classifier

The [random forest classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html?highlight=randomforestclassifier#sklearn.ensemble.RandomForestClassifier) was fit to the training set using a tree count of 200. The rest of the parameters were kept at their default values, which leads to fully grown and unpruned trees. The size of these trees weren’t an issue with the given dataset and weren’t modified, resulting in an overall accuracy of 71.85%.

### Multi-layer Perceptron Classifier

The [MLP classifier](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html?highlight=mlp#sklearn.neural_network.MLPClassifier) was fit to the training set while experimentally updating the hidden layer sizes, activation function, and solver. A hidden layer sizes of (150, 100, 50), activation function of ‘relu’, and solver of ‘adam’ were used to achieve a highest overall accuracy of 67.41%.

## MongoDB (root/server/express/database)

The MongoDB database driver and configuration code is written in Javascript using the [mongoose library](https://mongoosejs.com/docs/).

### index.js

The index.js file defines the user and message schemas and provides a database Object that can be utilized throughout the application for database access. The database and schema Objects are defined below.

| Object  | Definition |
| ------- | ----------- |
| UserSchema | `{ id: String, login: String, display_name: String, description: String, email: String, profile_image_url: String, created_at: String, channel: String }` |
| MessageSchema | `{ time_stamp: Number, content: String }` |
| db | `{ mongoose: Mongoose Object, url: String, schemas: { UserSchema: Schema Object, MessageSchema: Schema Object, }, models: { UserModel: Model Object, MessageModel: Model Object }, populateModels: Function Object }` |

The decision was made to dynamically create a database table with the MessageSchema for each registered user to reduce message query times. As a result, the database Object contains a populateModels field which is a function that must be called to populate the database Object’s models field. This function is described below.

| Function  | Description |
| --------- | ----------- |
| populateModels() | _This function queries the database for all registered users and for each user, adds a model called “{user.channel}MessageModel” as defined by MessageSchema to the database Object’s models field. These models are used to store and query messages belonging to the respective users’ channels._ |


