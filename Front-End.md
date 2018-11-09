# Purpose of this page
This page explains how the front end code is working, how to launch, deploy the app, and the useful links that can help the development of new features.
This wiki is based on the commit [a675c9be1672534e0d560d6e8ae2afb5b1b91815](https://github.com/gardners/surveysystem/commit/a675c9be1672534e0d560d6e8ae2afb5b1b91815).

# Overview
The front end is a web application, that can be launched in a browser independently of a back end. In that case, the functionalities are limited, since it needs a back end from which it needs to receive questions to display.

## Technologies
The Front End is built with : 
* [React](https://reactjs.org/), used to structure the code and build the user interface. More precisely, the front was created with [create-react-app](https://github.com/facebook/create-react-app).
* [survey-react](https://www.npmjs.com/package/survey-react), a library, designed to work with React, which allows to create surveys. It is the backbone of the web application.
* [Bootstrap](https://getbootstrap.com/), for the CSS design of the application.

Those are the 3 main libraries used for the project. To be able to understand and improve the existing code, a minimal knowledge about react and surveyjs is mandatory. 

## Requirements

### OS
The Front End was developed on Ubuntu 18. Working on other Linux distribution should work as well, and even Windows. 
But if you want to work with the back end as well, which will probably will be the case, you must use Linux, because of lighttp.
 
In conclusion, to be sure that everything works as expected, use Ubuntu.   

### Nodejs and npm
To set up the working environment of the front end, you must have npm. 
If you want to make tests by using the available mocked back end, you need Nodejs to launch it.

The easiest thing to do is to go there : [Install Nodejs](https://nodejs.org/en/). It is not recommended to use apt get install npm since another package with this name exists, and it leads to errors. 

## Important commands
Those commands must be launched in surveysystem/front. They require npm. 
* **npm install** : use it the first time you cloned the repository. This command will install the needed packages for the project
* **npm start** : use it to launch locally the front end. Then go to http://localhost:3000/ to see the app. However, with the current version of the front end and back end, using this command will not allow the front and the back to communicate, because of [CORS](https://fr.wikipedia.org/wiki/Cross-origin_resource_sharing). It is still possible to use this command if you use the mocked back end. This command is useful because the code is compiled on the go, and the modifications you do in the code are automatically displayed in the browser : you win a lot of time when you test new features.
* **npm build** : this command creates a production-optimised code, and stores it in surveysystem/front/build/. The back end uses this folder to send to clients the application when they connect to it. 

**If you want to launch the surveysystem as a whole(backend+frontend)**, you have to launch the executable ./testrun, in surveysystem/backend/> This is currently the command that allows to have a fully working production version of the system. You have to launch it again everytime you make a change in the code. 

## Demo
If you want to see what the front end looks like, you can quickly deploy a local-working version of it. However, don't look at the code, because it heavily changed since then. Here are the steps to make it work :
* git clone https://github.com/gardners/surveysystem.git
* cd surveysytem/mocked_back
* npm run start
* in a new console/tab, cd surveysystem/front
* npm run
* in your browser, go to http://localhost/survey/10 (in fact, you can put any number or string after survey/)

Few points to know : 
* always answer (even partially) a question. If you don't do it, the survey will "crash". 
* the mocked back end will select 5 random questions from the 14 available, and send them to the front. After that, it will send a stop message, finishing the survey. To launch the survey again, type 'rs' (reset) in the console of mocked_back, then refresh the browser page.

# Code logic 

## File organisation
the source code is found in surveysystem/front/, by following these rules : 
* since it is a React project, Components (kind of 'classes') are used. They are located in the /components folder. There is a component for 

api calls
   axios
   urls
   how it works
custom question types
logging
code logic
json of question
   how to create a survey
   how serialisation to csv works




