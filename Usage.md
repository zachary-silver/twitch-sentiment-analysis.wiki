# Using the Application

![Dashboard](https://raw.githubusercontent.com/zachary-silver/twitch-sentiment-analysis/master/client/public/Capture.PNG)

### Login

In order to use the application, the user must have a registered Twitch account which will also be used as their dashboard account. The Twitch user’s associated chat channel will be used as the source of messages to analyze. Their channel’s chat history will begin being recorded upon initial login to the dashboard.

Clicking the “Login” button in the upper right hand corner of the web page will redirect the user to the official Twitch website for login and authentication. After logging in to Twitch, the user will be redirected back to the dashboard where they will see their Twitch username displayed at the top of the web page. The user can then use the application as desired.

### Options

There are a total of 7 options available to the user. Two of which are date selections, labeled “From” and “To”, used to specify the range of messages they’d like to query from their channel’s history and analyze.

![Dashboard Options](https://raw.githubusercontent.com/zachary-silver/twitch-sentiment-analysis/master/client/public/Capture4.PNG)

The messages will be queried and analyzed, at intervals of up to 100,000 at a time, upon the user clicking the “Retrieve Messages” button. The user is free to use other features of the dashboard while the query is executing, which is indicated by a propagating loading icon directly above the graph.

![Dashboard Retrieve Messages](https://raw.githubusercontent.com/zachary-silver/twitch-sentiment-analysis/master/client/public/Capture5.PNG)

There are 4 different view options provided, 3 of which change what’s displayed in the graph. The “View Hour”, “View Day”, and “View Week” buttons provide different time frames to view the messages at. The user can view data by hour, day, or week and is given the number of messages every minute, hour, or day respectively, from the time specified in the “From” date. By default, the user will be provided with an hour’s view.

![Dashboard View Day](https://raw.githubusercontent.com/zachary-silver/twitch-sentiment-analysis/master/client/public/Capture9.PNG)

The last view option provided is the “View More Info” option. Clicking this button will change the display from the graph to a statistical report of the sentiment analysis model used to analyze each message. Here, the user can see a breakdown of several different metrics from the model like precision, recall, and accuracy. Selecting any of the other view options will display the graph again.

![Dashboard Model Breakdown](https://raw.githubusercontent.com/zachary-silver/twitch-sentiment-analysis/master/client/public/Capture10.PNG)

### Metadata

Directly above the graph, the user is provided with 5 pieces of information. The total number of messages, positive messages, negative messages, neutral messages, and the net message sentiment. The net message sentiment is precisely defined as: (positive messages - negative messages) / total messages. These values always correspond to the data currently displayed in the graph, which may differ depending on the selected view.

### Export Data

An “Export Data” button is provided near the bottom of the page. Clicking this button allows the user to download a csv file containing a more detailed breakdown of the message sentiments and their respective counts at different times, corresponding to the currently selected view. Times are given in “dd/mm/yyyy h:m” format.

![Dashboard CSV Data](https://raw.githubusercontent.com/zachary-silver/twitch-sentiment-analysis/master/client/public/Capture12.PNG)