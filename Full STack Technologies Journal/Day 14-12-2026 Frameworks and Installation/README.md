# Full Stack Development – Technology Learning Journal

**Status:** In Progress  
**Repository:** Full Stack Development Learning Journal  
**Last Updated:** December 2026  

---

## 1. Introduction

This journal documents my learning journey in **Full Stack Development**. It covers the installation, purpose, features, and communication between different technologies used to build full stack web applications.

### Technologies Covered
- HTML
- CSS
- JavaScript
- Node.js
- Express.js
- React.js
- Angular
- MongoDB

---

## 2. Understanding Full Stack Development

Full Stack Development involves building both the frontend and backend of a web application. A full stack application generally consists of three main layers:

- **Frontend:** The user interface that users see and interact with.
- **Backend:** Handles business logic, authentication, API requests, and server-side operations.
- **Database:** Stores and manages application data.

---

## 3. Technologies and Their Purposes

### 3.1 Node.js

**What is Node.js?**  
Node.js is an open-source JavaScript runtime environment that allows JavaScript to run outside a web browser.

**Purpose & Usage:**
- Runs JavaScript on the server side
- Handles server-side operations
- Supports asynchronous programming
- Provides access to packages through **npm** (Node Package Manager)
- **Used for:** Backend development

**Installation Steps:**
1. Visit the official Node.js website and download the recommended **LTS** version.
2. Run the installer (with administrator permission if required) and complete the setup.
3. Verify the installation:

```bash
node --version
npm --version
```

---

### 3.2 Express.js

**What is Express.js?**  
Express.js is a lightweight web application framework built on top of Node.js.

**Purpose & Usage:**
- Creates backend servers
- Handles HTTP requests and responses
- Creates REST APIs
- Connects the backend with databases
- Manages routing and middleware
- **Used for:** Backend development

**Installation Steps:**
1. Install Node.js first.
2. Create a project folder and open a terminal inside it.
3. Initialize the project and install Express:

```bash
npm init -y
npm install express
```

4. Create a file named `server.js`:

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Welcome to Express.js!');
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

5. Start the server and open `http://localhost:3000` in your browser:

```bash
node server.js
```

---

### 3.3 React.js

**What is React.js?**  
React is a JavaScript library used to build interactive user interfaces.

**Purpose & Usage:**
- Creates dynamic user interfaces
- Builds reusable UI components
- Updates the user interface efficiently
- Handles user interactions and communicates with backend APIs
- **Used for:** Frontend development

**Installation Steps:**
1. Ensure Node.js and npm are installed.
2. Create a React project using Vite, install dependencies, and start the dev server:

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

3. Open the local URL displayed in the terminal.

---

### 3.4 Angular

**What is Angular?**  
Angular is a TypeScript-based web application framework developed by Google.

**Purpose & Usage:**
- Builds dynamic web applications
- Provides component-based architecture
- Supports routing, forms, and data binding
- Supports HTTP communication with backend APIs
- **Used for:** Frontend development

**Installation Steps:**
1. Ensure Node.js and npm are installed.
2. Install Angular CLI globally, create a project, and start the dev server:

```bash
npm install -g @angular/cli
ng new my-angular-app
cd my-angular-app
ng serve --open
```

> **Note:** React and Angular are alternative frontend technologies. You generally choose one for a particular frontend project rather than using both together.

---

### 3.5 MongoDB

**What is MongoDB?**  
MongoDB is a NoSQL document-oriented database that stores data in flexible, JSON-like documents (BSON internally).

**Purpose & Usage:**
- Stores and retrieves application data
- Updates records and manages collections and databases
- Supports flexible document structures for backend applications
- **Used for:** Database management

**Key Components:**
- **MongoDB Server (`mongod`):** Runs the database server.
- **MongoDB Shell (`mongosh`):** Allows interacting with MongoDB through commands.
- **MongoDB Compass:** Provides a graphical interface to view and manage databases.

**Installation Steps:**
1. Download **MongoDB Community Server** (choose the appropriate Windows version) and run the installer.
2. Install **MongoDB Shell (`mongosh`)** separately if not included.
3. Verify the installation:

```bash
mongod --version
mongosh --version
```

---

## 4. Frontend vs Backend vs Database

| Technology | Category | Purpose |
| :--- | :--- | :--- |
| **React.js** | Frontend | Builds user interfaces |
| **Angular** | Frontend | Builds web applications |
| **Node.js** | Backend Runtime | Executes JavaScript on the server |
| **Express.js** | Backend Framework | Handles APIs and HTTP requests |
| **MongoDB** | Database | Stores application data |

- **Frontend:** React.js, Angular
- **Backend:** Node.js, Express.js
- **Database:** MongoDB

---

## 5. How Frontend, Backend, and Database Communicate

### Communication Flow
1. The user interacts with the frontend (**React** or **Angular**).
2. The frontend sends an **HTTP request** (typically with **JSON**) to the backend.
3. **Node.js** runs the backend server and **Express.js** receives and processes the request.
4. Express communicates with **MongoDB** using a MongoDB driver or an ODM such as **Mongoose**.
5. MongoDB retrieves or updates the requested data and returns a response.
6. Express sends a **JSON response** back to the frontend, which updates the user interface.

### Architecture Diagram

```text
          USER
            |
            v
    FRONTEND LAYER
    (React / Angular)
            |
            |  HTTP Request (JSON)
            v
     BACKEND LAYER
 (Node.js + Express.js)
            |
            |  Database Query
            v
    DATABASE LAYER
       (MongoDB)
            |
            |  Data Response
            v
 (Node.js + Express.js)
            |
            |  JSON Response
            v
    FRONTEND LAYER
    (React / Angular)
            |
            v
    DISPLAY TO USER
```

### Example Flow: User Registration
1. A user enters their name, email, and password in a React or Angular registration form.
2. The frontend sends a `POST` request to the Express API:

```http
POST http://localhost:3000/api/register
```

3. Node.js and Express validate the request and save the user record in MongoDB.
4. MongoDB confirms the write, Express returns a JSON response, and the frontend shows a registration success message.

---

## 6. Summary of Installation Commands

| Technology | Installation Command / Step |
| :--- | :--- |
| **Node.js** | Download LTS installer from the official Node.js website |
| **Express.js** | `npm install express` |
| **React.js** | `npm create vite@latest my-react-app -- --template react` |
| **Angular CLI** | `npm install -g @angular/cli` |
| **MongoDB** | Download MongoDB Community Server installer |
| **MongoDB Shell** | Download `mongosh` separately if not included |

---

## 7. Important Learning Outcomes

Through this journal, I have built a foundation in:
- Full stack web application architecture
- Differences between frontend and backend responsibilities
- Running JavaScript on the server with Node.js
- Building REST APIs and routing with Express.js
- Creating component-based UIs with React and Angular
- Storing and managing document data with MongoDB
- Request/response cycles using HTTP and JSON

---

## 8. Conclusion

Full Stack Development brings together frontend UIs, backend logic and APIs, and databases to power complete web applications. Understanding how React or Angular, Node.js and Express.js, and MongoDB connect and exchange data is a core stepping stone toward full stack development.
