# Lab 8 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to perform User Authentication with Email and Password using JWT token.

### Languages Used:

HTML, CSS, Typescript, Javascript

### Tool Used: 

WebStorm, GitHub

### Framework Used:

Bootstrap-4, Angular-7.2.3, Node, Express

### Introduction:

The application will ask user to enter email and password and will generate token for user. User will be able to verify the token on home page.

### Design/Implementation:

**Develop Angular Project:**

In order to create a Angular project we have followed below steps:
1. Created new angular project using command: **ng new JWTToken**. This will create all the files and install packages required for any angular project.
2. Navigate to project directory: **cd JWTToken**
3. Installed tsLint using command: **npm install tslint typescript**
4. Installed Express : **npm install express --save**.
6. Installed Bootstrap using command: **npm install bootstrap**
7. Added login and home components in project using command: **ng generate component login** , **ng generate component home**.
8. Created service using command: **ng generate service login**
9. Added user.js file in routes folder to add routes.
10.Created index.js file and created server.
11.In order to run angular and node js we changed start value in package.json file to **ng build && node index.js**

**UI Design:**

The application has two components

**1. Login**:

This is the default page of the application. The page will display the list of all the customers added so far. Customers details are displayed in a grid. At the top of the page user will have a button to add new customer. Each row in grid will display basic information of each customer along with edit and delete button to update or delete customer's data. 

**2. Home**: 

From the landing page once user clicks on 'Add customer' button, this page will open up. The page contains a form for the user to fill the customer's information (First Name, Last Name, Email, Address, Phone number). Once user fills all the information and click on Add customer button, customer's data will be stored in mongoDB and user will be redirected to home page which will list all the customers along with the newly created customer.


**Code:**

**User Service:**

We have implemented service for accessing Rest API.

**Index.js:**

Configured Express in the file and created server on port 4000.

**User Route:**

In this file we have added routes for accessing REST API.

**Login**

This file contains the logic to generate token using JWT.

**Home**

This file has logic to verify the JWT token

**Contribution**

**Naveena Madepally -17**

1. Setup the project repository.

2. Implemented logic for authenticating the token

3. Added UI for Home page.

4. Documentation. 

**Neha Navgale - 19**

1. Initial setup of the application.

2. Implemented logic for generating the token

3. Added UI for customer add form.

4. Documentation

**Conclusion:**
While working on this assignment we learned about JWT authentication.