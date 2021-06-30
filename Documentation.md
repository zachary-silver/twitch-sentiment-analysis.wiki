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