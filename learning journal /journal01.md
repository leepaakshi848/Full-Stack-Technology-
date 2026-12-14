# DAY 01 – INSTALLATION AND SETUP OF FULL STACK DEVELOPMENT TOOLS

## 1. OBJECTIVE

The objective of this activity is to download, install, and configure the essential tools required for Full Stack Web Development. The tools include Node.js, MongoDB, Express.js, and Angular. This activity helps in preparing the system for developing and managing web applications.

---

## 2. INSTALLATION OF NODE.JS

### Introduction

Node.js is an open-source, cross-platform JavaScript runtime environment that allows developers to execute JavaScript code outside a web browser. It is commonly used for server-side development and building web applications.

### Activities Performed

1. Visited the official Node.js website.
2. Downloaded the Node.js installer compatible with the Windows operating system.
3. Executed the installer and followed the installation instructions.
4. Completed the installation process.
5. Opened Command Prompt.
6. Verified the installation using the following commands.

### Commands Used

```bash
node -v
npm -v
```

### Tools Used

- Node.js
- Node Package Manager (npm)
- Command Prompt
- Web Browser

### Learning Outcomes

- Understood the purpose of Node.js.
- Learned how to download and install Node.js.
- Understood the role of npm in managing JavaScript packages.
- Learned to verify Node.js and npm installation through terminal commands.

### Conclusion

Successfully installed Node.js and npm and verified their installation using Command Prompt. Understood the importance of Node.js in executing JavaScript programs and developing server-side applications.

---

## 3. INSTALLATION OF MONGODB

### Objective

To install MongoDB and configure the database environment required for Full Stack Application Development.

### Introduction

MongoDB is an open-source, NoSQL, document-oriented database used to store and manage data in flexible JSON-like documents. It provides an efficient way to handle application data.

### Activities Performed

1. Visited the official MongoDB website.
2. Downloaded MongoDB Community Server.
3. Installed MongoDB using the Windows MSI installer.
4. Configured MongoDB as a Windows service.
5. Installed MongoDB Compass for graphical database management.
6. Installed MongoDB Shell (mongosh).
7. Verified the installation and database connection.

### Tools Used

- MongoDB Community Server
- MongoDB Compass
- MongoDB Shell (mongosh)
- Windows Command Prompt
- Web Browser

### Learning Outcomes

- Understood the concept of NoSQL databases.
- Learned the MongoDB installation process.
- Understood the purpose of MongoDB Compass.
- Learned how to connect to a local MongoDB server.
- Gained basic knowledge of database configuration.

### Conclusion

Successfully installed and configured MongoDB for database management. Understood its role in storing and managing application data and learned the basic process of connecting to a local database server.

---

## 4. INSTALLATION OF EXPRESS.JS

### Objective

To install Express.js and understand its role in backend web application development.

### Introduction

Express.js is a web application framework built on Node.js. It simplifies backend development by providing features to create web servers, handle HTTP requests, and develop APIs.

### Activities Performed

1. Created a new project folder.
2. Initialized the project using `npm init -y`.
3. Installed Express.js using `npm install express`.
4. Verified the installation using `npm list express`.
5. Created a simple Express application.
6. Executed the application using Node.js.
7. Tested the application through a web browser.

### Steps Performed

**Step 1:** Opened Command Prompt.

**Step 2:** Created a new project folder using:

```bash
mkdir express-project
```

**Step 3:** Navigated into the project folder:

```bash
cd express-project
```

**Step 4:** Initialized the Node.js project:

```bash
npm init -y
```

**Step 5:** Installed Express.js using:

```bash
npm install express
```

**Step 6:** Created a JavaScript file named `app.js`.

**Step 7:** Added the following Express application code:

### Program: app.js

```javascript
const express = require('express');

const app = express();

app.get('/', (req, res) => {
    res.send('Hello! Express.js is working.');
});

app.listen(3000, () => {
    console.log('Server running at http://localhost:3000');
});
```

**Step 8:** Saved the file.

**Step 9:** Executed the application using:

```bash
node app.js
```

**Step 10:** Opened the browser and visited:

**http://localhost:3000**

Verified that the output message was displayed successfully in the browser.

### Tools Used

- Node.js
- npm
- Express.js
- Visual Studio Code
- Command Prompt
- Web Browser

### Learning Outcomes

- Understood the purpose of Express.js.
- Learned how to install Node.js packages using npm.
- Learned to create a basic Express server.
- Understood how to handle HTTP requests and responses.
- Gained practical knowledge of executing and testing a backend application.

### Conclusion

Successfully installed Express.js and executed a basic web server using Node.js. Through this activity, I gained a basic understanding of backend application development and learned how Express.js handles client requests and sends responses.

---

## 5. INSTALLATION OF ANGULAR CLI

### Objective

To install Angular CLI and configure the environment for Angular application development.

### Introduction

Angular is an open-source web application framework used to develop dynamic and interactive web applications. Angular CLI (Command Line Interface) provides commands to create, develop, test, and manage Angular projects.

### Activities Performed

1. Installed Angular CLI using npm.
2. Verified the installation using `ng version`.
3. Created a new Angular project.
4. Started the Angular development server.
5. Opened and tested the application in a web browser.

### Steps Performed

**Step 1:** Opened Command Prompt.

**Step 2:** Checked the Node.js and npm versions:

```bash
node -v
npm -v
```

**Step 3:** Installed Angular CLI globally using:

```bash
npm install -g @angular/cli
```

**Step 4:** Waited for the installation to complete.

**Step 5:** Verified the Angular CLI installation using:

```bash
ng version
```

**Step 6:** Created a new Angular project using:

```bash
ng new my-angular-app
```

**Step 7:** Navigated into the project directory:

```bash
cd my-angular-app
```

**Step 8:** Started the Angular development server:

```bash
ng serve --open
```

**Step 9:** Opened the application in the web browser at:

**http://localhost:4200**

**Step 10:** Verified that the Angular application was running successfully.

### Tools Used

- Node.js
- npm
- Angular CLI
- Visual Studio Code
- Command Prompt
- Web Browser

### Learning Outcomes

- Understood the purpose of Angular.
- Learned how to install Angular CLI.
- Learned how to create an Angular project.
- Learned how to run an Angular application locally.
- Understood the basic process of setting up a frontend development environment.

### Conclusion

Successfully installed Angular CLI and used it to create and run a basic Angular application. This activity provided a basic understanding of Angular project creation and local development server execution.

---

## 6. OVERALL LEARNING OUTCOMES

Through this activity, I learned how to install and configure four important technologies required for Full Stack Web Development.

The major concepts learned include:

1. **Node.js:** Provides an environment to execute JavaScript outside the browser.
2. **MongoDB:** Used to store and manage application data.
3. **Express.js:** Simplifies backend development and helps create web servers and APIs.
4. **Angular:** Used to develop dynamic and interactive frontend applications.
5. **npm:** Helps install and manage JavaScript packages.
6. **Command Prompt:** Used to execute development commands and manage projects.
7. **Full Stack Development:** Understood how different technologies work together to develop complete web applications.

---

## 7. OVERALL CONCLUSION

This activity helped me understand the initial setup process involved in Full Stack Web Development. I gained practical experience in installing and configuring Node.js, MongoDB, Express.js, and Angular.

I also learned how to use Command Prompt, execute npm commands, create project folders, initialize Node.js projects, install packages, create a basic Express server, and run an Angular application.

Overall, this activity provided a strong foundation for understanding the Full Stack Development environment and prepared me for further learning and practical implementation of web applications.

---

**Activity Status:** Installation and Setup Completed.

**Next Step:** Learn the fundamentals of frontend and backend development and start building basic web applications.

**Learn | Practice | Build | Improve**
