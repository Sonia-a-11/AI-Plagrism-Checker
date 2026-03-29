CREATE DATABASE plagiarism_checker;

USE plagiarism_checker;

CREATE TABLE checks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    text1 TEXT,
    text2 TEXT,
    similarity FLOAT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
