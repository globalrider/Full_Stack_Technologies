Full Stack Development – Technology Learning Journal
1. Introduction

This journal documents my learning journey in Full Stack Development. It covers the installation, purpose, features, and communication between different technologies used to build full stack web applications.

The technologies covered in this journal are:

HTML, CSS and JavaScript
Node.js
Express.js
React.js
Angular
MongoDB
2. Understanding Full Stack Development

Full Stack Development involves building both the frontend and backend of a web application.

A full stack application generally consists of three main layers:

Frontend: The user interface that users see and interact with.
Backend: Handles business logic, authentication, API requests and server-side operations.
Database: Stores and manages application data.
3. Technologies and Their Purposes
3.1 Node.js

What is Node.js?

Node.js is an open-source JavaScript runtime environment that allows JavaScript to run outside a web browser.

Purpose:

Runs JavaScript on the server side.
Handles server-side operations.
Supports asynchronous programming.
Provides access to packages through npm.

Used for: Backend development.

Download: https://nodejs.org/

Installation steps:

Visit the official Node.js website.
Download the recommended LTS version.
Run the installer if you have administrator permission.
Complete the installation.
Verify the installation using:
bash
node --version
npm --version


Important: npm (Node Package Manager) is used to install and manage JavaScript packages.

3.2 Express.js

What is Express.js?

Express.js is a lightweight web application framework built on top of Node.js.

Purpose:

Creates backend servers.
Handles HTTP requests and responses.
Creates REST APIs.
Connects the backend with databases.
Manages routing and middleware.

Used for: Backend development.

Download / Documentation: https://expressjs.com/

Installation steps:

Install Node.js first.
Create a project folder.
Open the terminal inside the folder.
Initialize the project:
bash
npm init -y

Install Express:
bash
npm install express

Create a file named server.js.

Example:

javascript
const express = require('express');

const app = express();

app.get('/', (req, res) => {
    res.send('Welcome to Express.js!');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});

Start the server:
bash
node server.js

Open http://localhost:3000 in your browser.
3.3 React.js

What is React.js?

React is a JavaScript library used to build interactive user interfaces.

Purpose:

Creates dynamic user interfaces.
Builds reusable UI components.
Updates the user interface efficiently.
Handles user interactions.
Communicates with backend APIs.

Used for: Frontend development.

Download / Documentation: https://react.dev/

Installation steps:

Install Node.js and npm.
Open the terminal.
Create a React project using Vite:
bash
npm create vite@latest my-react-app -- --template react

Move into the project folder:
bash
cd my-react-app

Install dependencies:
bash
npm install

Start the development server:
bash
npm run dev

Open the local URL displayed in the terminal.
3.4 Angular

What is Angular?

Angular is a TypeScript-based web application framework developed by Google.

Purpose:

Builds dynamic web applications.
Provides component-based architecture.
Supports routing.
Provides forms and data binding.
Supports HTTP communication with backend APIs.

Used for: Frontend development.

Download / Documentation: https://angular.dev/

Installation steps:

Install Node.js and npm.
Install Angular CLI:
bash
npm install -g @angular/cli

Create an Angular project:
bash
ng new my-angular-app

Move into the project folder:
bash
cd my-angular-app

Start the development server:
bash
ng serve --open

Angular will open the application in your browser.

Note: React and Angular are alternative frontend technologies. You generally choose one for a particular frontend project rather than using both together.

3.5 MongoDB

What is MongoDB?

MongoDB is a NoSQL document-oriented database that stores data in flexible, JSON-like documents (BSON internally).

Purpose:

Stores application data.
Retrieves and updates records.
Manages collections and databases.
Supports flexible document structures.
Provides database operations for backend applications.

Used for: Database management.

Downloads:

MongoDB Community Server: https://www.mongodb.com/try/download/community
MongoDB Shell: https://www.mongodb.com/try/download/shell
MongoDB Compass: https://www.mongodb.com/try/download/compass

Installation steps:

Download MongoDB Community Server.
Choose the appropriate Windows version.
Run the installer.
Complete the installation.
Install MongoDB Shell (mongosh) separately if it is not included.
Verify the installation:
bash
mongod --version
mongosh --version


MongoDB Components:

MongoDB Server (mongod): Runs the database server.
MongoDB Shell (mongosh): Allows users to interact with MongoDB through commands.
MongoDB Compass: Provides a graphical interface to view and manage databases.
4. Frontend vs Backend vs Database
Technology	Category	Purpose
React.js	Frontend	Builds user interfaces
Angular	Frontend	Builds web applications
Node.js	Backend runtime	Executes JavaScript on the server
Express.js	Backend framework	Handles APIs and HTTP requests
MongoDB	Database	Stores application data

Important:

React and Angular are frontend technologies.
Node.js and Express.js are backend technologies.
MongoDB is used for database management.
5. How Frontend, Backend and Database Communicate

In a full stack application, all these technologies work together.

Communication Flow
The user interacts with the frontend (React or Angular).
The frontend sends an HTTP request to the backend.
Node.js runs the backend application.
Express.js receives and processes the request.
Express communicates with MongoDB using a MongoDB driver or an ODM such as Mongoose.
MongoDB retrieves or updates the requested data.
The backend sends a response, usually in JSON format.
The frontend receives the response and updates the user interface.
Architecture Diagram
text
          USER
            |
            v
     FRONTEND LAYER
      React / Angular
            |
            | HTTP Request
            | (JSON)
            v
      BACKEND LAYER
         Node.js
         Express.js
            |
            | Database Query
            v
       DATABASE LAYER
          MongoDB
            |
            | Data Response
            v
       Express / Node.js
            |
            | JSON Response
            v
      React / Angular
            |
            v
     DISPLAY TO USER

Example of Communication

Suppose a user registers on a website.

The user enters their name, email and password in the React or Angular registration form.
The frontend sends the registration details to an Express API.
Node.js executes the backend code.
Express validates the request.
The backend stores the user information in MongoDB.
MongoDB confirms the operation.
Express sends a response to the frontend.
The frontend displays a registration success message.

Example API endpoint:

text
POST http://localhost:3000/api/register

6. Summary of Installation Commands
Technology	Installation command
Node.js	Download from official website
Express.js	npm install express
React.js	npm create vite@latest my-react-app -- --template react
Angular CLI	npm install -g @angular/cli
MongoDB	Download Community Server installer
MongoDB Shell	Download mongosh separately if needed
7. Important Learning Outcomes

After learning these technologies, I understood:

The basic architecture of full stack development.
The difference between frontend and backend development.
The role of Node.js in server-side JavaScript execution.
How Express.js helps create backend APIs.
How React and Angular are used to create frontend applications.
How MongoDB stores and manages application data.
How frontend applications communicate with backend APIs.
How backend applications communicate with databases.
The importance of HTTP requests and JSON responses.
8. Conclusion

Full Stack Development combines frontend technologies, backend technologies and databases to create complete web applications.

React and Angular help build the user interface, Node.js and Express.js handle server-side operations, and MongoDB stores application data.

Understanding how these technologies communicate with each other is an important foundation for becoming a Full Stack Developer.

Learning Journal Status: In Progress

Repository: Full Stack Development Learning Journal