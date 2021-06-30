# Documentation

## Overview

This application consists of 5 components: A React web client, Express web server, Flask web server, MongoDB database, and a Node chatbot. Each component and its purpose will be covered in detail, with a description of their logical file structures when necessary, relevant data structures, and important functions. A simplified sequence diagram of a typical use case is shown below.

![Dashboard Sequence Diagram](https://raw.githubusercontent.com/zachary-silver/twitch-sentiment-analysis/master/client/public/Dashboard%20Sequence%20Diagram.jpg)

Further references to root within this document will refer to the root directory of this repository containing the client/ and server/ subdirectories. Every subdirectory pertaining to a component of the application that must be deployed has a corresponding README file associated with it. These READMEs contain basic dependency installation and deployment instructions.

## Web Client

The dashboard web client is written in Javascript using the React framework and provides the user with a simple interface to visualize their chat messages’ sentiments.

### Logical File Structure

The logical file structure is expressed in relation to the flow of data through the application via the passing of React props from parent component to child component. As a result, not all files are included but may be referenced when needed. The root of the logical file structure is located at root/client/src/App.js. Both props and components are referenced as React specific concepts but can largely be interchanged with inherited data (props) and class or function (component) respectively.

![Logical File Structure](https://github.com/zachary-silver/twitch-sentiment-analysis/blob/master/client/public/Logical%20File%20Structure.jpg?raw=true)

### App.js

The App component makes a fetch request to the Express server’s /twitch/user route to acquire the current user’s session. If the current user has an active session, a session object containing user specific information is passed down to the child Header and Body components. If there is no active session associated with the user, an empty session object is passed. Child components are implemented and expected to use the existence of the session object’s properties, or lack thereof, as an indicator of whether or not there is an active session.

***
* Javascript Arrays are indicated by “[ ]”, Objects are indicated by “{ }”, and 0 or more is indicated by “...”.

| Variable   | Definition |
| ---------- | ---------- |
| session    | `{ accessToken: String, refreshToken: String, id: String, login: String, display_name: String, type: String, broadcaster_type: String, description: String, profile_image_url: String, offline_image_url: String, view_count: Number, email: String, created_at: String }` |
***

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
| fetchMinDate() | `Makes a fetch request to the Express server’s /twitch/messages/oldest route and sets the minDate state variable to the resultant message time stamp’s Date or to the current Date if there’s no valid response.` |
| fetchModelReport() | `Makes a fetch request to the Express server’s /twitch/report route, calculates the margin of error for positive, negative, neutral, and macro average stats in the response Object, and sets the positiveStats, negativeStats, neutralStats, averages, and accuracy state variables accordingly.` |
| fetchMessages() | `Makes a fetch request to the Express server’s /twitch/messages/:from-:to/:page route and sets the messages state variable to the result.` |

A few of the state variables and their purpose require further explanation.

The timeFrame state variable is used to determine how messages are bucketed, or more directly put, what “x” values they are assigned to when generating the graphData state variable. Valid timeFrames are defined in Util.js as Hour, Day, and Week and bucket messages into minute, hour, or day intervals respectively from the time specified in the fromDateTime state variable.

The graphData state variable’s structure is defined as is for the purposes of using it with the data visualization library that is leveraged to display the stacked line graph. Each data entry must have an id (sentiment label), a color (line and background color), and an array of x, y data points (x being minutes, hours, or days ahead of fromDateTime, and y being the number of messages).

The positiveStats, negativeStats, neutralStats, averages, and accuracy state variables all come from the Flask server and reference the sentiment analysis model used to analyze messages. The only additional piece of information calculated by the web client is the margin of error for each measurement of precision.

### SentimentGraphOptions.js