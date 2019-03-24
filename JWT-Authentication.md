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

This is the default page of the application. The page will ask user to enter email and password. Once user click on login button, in backend a token will be generated using JWT. User will be redirected to home page.

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/input.jpeg)

**2. Home**: 

On home page user will have a feature to validate the token. Once user click on button, his details will be displayed.

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/output.jpeg)

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/output2.jpeg)

**Code:**

**User Service:**

We have implemented service for accessing Rest API.

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/service.png)

**Index.js:**

Configured Express in the file and created server on port 4000.

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/index.png)

**User Route:**

In this file we have added routes for accessing REST API.

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/route1.png)

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/route.png)

**Login**

This file contains the logic to generate token using JWT.

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/login_html.png)

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/login_ts.png)

**Home**

This file has logic to verify the JWT token

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/home_html.jpeg)

![](https://github.com/naveenamadepally13/jwt/blob/master/Screenshots/home_ts.jpeg)

**Contribution**

**Naveena Madepally -17**

1. Setup the project repository.

2. Implemented logic for authenticating the token

3. Added UI for Home page.

4. Documentation. 

**Neha Navgale - 19**

1. Initial setup of the application.

2. Implemented logic for generating the token

3. Added UI for login page.

4. Documentation

**Conclusion:**
While working on this assignment we learned about JWT authentication.