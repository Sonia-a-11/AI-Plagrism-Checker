Project Description – Plagiarism Checker (Node.js + MySQL + XAMPP)

This project is a Simple Plagiarism Checker Web Application developed using HTML, CSS, JavaScript, Node.js, and MySQL. The main purpose of this system is to compare two text inputs and calculate the similarity percentage between them. It helps users detect copied or similar content easily.

The frontend of the application is designed using HTML and CSS to provide a user-friendly interface where users can enter the original text and the text to compare. JavaScript is used to send data from the frontend to the backend server using an API request.

The backend is developed using Node.js with Express framework. It receives the text inputs, processes them by splitting into words, compares common words, and calculates the similarity percentage. After calculating the result, the backend sends the similarity percentage back to the frontend and also stores the result in the MySQL database.

MySQL database is used to store plagiarism check records including original text, compared text, similarity percentage, and timestamp. The database is managed using XAMPP, which provides Apache server and MySQL services in a local development environment.

When the user enters text and clicks the "Check Plagiarism" button, the system compares both texts and displays the similarity percentage on the screen. The result is also saved in the database for future reference.

This project demonstrates the integration of frontend and backend technologies along with database connectivity. It also helps in understanding REST API communication, server-side processing, and database storage.

🎯 Objectives
To develop a plagiarism detection system
To compare two text inputs
To calculate similarity percentage
To store results in MySQL database
To integrate frontend with backend
🛠 Technologies Used
HTML
CSS
JavaScript
Node.js
Express.js
MySQL
XAMPP
⚙️ Working of Project
User enters two text inputs
Clicks on "Check Plagiarism" button
Data sent to Node.js server
Server calculates similarity
Result displayed on screen
Data stored in MySQL database
✨ Features
Simple user interface
Real-time similarity calculation
Database storage
Fast comparison
Easy to use
📌 Conclusion

The Plagiarism Checker project successfully compares two texts and calculates their similarity. It demonstrates full-stack web development using Node.js and MySQL. The system can be further enhanced by adding file upload, advanced plagiarism detection algorithms, and user authentication.

If you want, I can also give:

Abstract
Aim
Algorithm
Output
Screenshots section
Viva questions

Just say "complete project file" 📄

Project Description – Plagiarism Checker (Node.js + MySQL + XAMPP)

This project is a Simple Plagiarism Checker Web Application developed using HTML, CSS, JavaScript, Node.js, and MySQL. The main purpose of this system is to compare two text inputs and calculate the similarity percentage between them. It helps users detect copied or similar content easily.

The frontend of the application is designed using HTML and CSS to provide a user-friendly interface where users can enter the original text and the text to compare. JavaScript is used to send data from the frontend to the backend server using an API request.

The backend is developed using Node.js with Express framework. It receives the text inputs, processes them by splitting into words, compares common words, and calculates the similarity percentage. After calculating the result, the backend sends the similarity percentage back to the frontend and also stores the result in the MySQL database.

MySQL database is used to store plagiarism check records including original text, compared text, similarity percentage, and timestamp. The database is managed using XAMPP, which provides Apache server and MySQL services in a local development environment.

When the user enters text and clicks the "Check Plagiarism" button, the system compares both texts and displays the similarity percentage on the screen. The result is also saved in the database for future reference.

This project demonstrates the integration of frontend and backend technologies along with database connectivity. It also helps in understanding REST API communication, server-side processing, and database storage.

🎯 Objectives
To develop a plagiarism detection system
To compare two text inputs
To calculate similarity percentage
To store results in MySQL database
To integrate frontend with backend


Make this description in only 350 words for github
Project Description – Plagiarism Checker (Node.js + MySQL + XAMPP)

This project is a simple Plagiarism Checker web application built using HTML, CSS, JavaScript, Node.js, and MySQL. The goal of the system is to compare two pieces of text and calculate the similarity percentage between them. It helps users quickly identify copied or similar content in an easy and efficient way.

The frontend of the application is developed using HTML and CSS to provide a clean and user-friendly interface. Users can enter the original text in one textarea and the text to be compared in another. JavaScript is used to handle user interaction and send the input data to the backend server using a REST API request.

The backend is implemented using Node.js with the Express framework. Once the server receives the input texts, it processes them by converting the content to lowercase and splitting it into words. The system then compares both word lists, identifies common words, and calculates the similarity percentage based on the number of matching words. After computing the result, the backend sends the similarity value back to the frontend for display.

The application also integrates a MySQL database to store each plagiarism check. The database saves the original text, compared text, similarity percentage, and timestamp. This allows users or developers to maintain a history of plagiarism checks. The database is managed using XAMPP, which provides a local development environment with Apache and MySQL services.

When the user clicks the “Check Plagiarism” button, the system sends the data to the backend, calculates the similarity, displays the result instantly, and stores it in the database. This project demonstrates full-stack development by integrating frontend design, backend logic, and database connectivity.

Objectives
Develop a plagiarism detection system
Compare two text inputs
Calculate similarity percentage
Store results in MySQL database
Integrate frontend with backend


CREATE DATABASE plagiarism_checker;

USE plagiarism_checker;

CREATE TABLE checks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    text1 TEXT,
    text2 TEXT,
    similarity FLOAT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
