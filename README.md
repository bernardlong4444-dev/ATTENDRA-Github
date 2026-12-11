ATTENDRA: QR Attendance Management System
A research project for Data Structures and Algorithms (CIT10333).
College of Information Technology
University of Negros Occidental – Recoletos, Inc.

Group 8 – K23

Researchers / Developers:
Eufemio, Michelle G.
Longakit, Bernard F.

November 2026

ATTENDRA: QR Attendance Management System

A Java-based QR Attendance Management System developed for the Data Structures and Algorithms course (CIT10333), College of Information Technology, University of Negros Occidental – Recoletos, Inc.

Group 8 – K23

ABOUT THE PROJECT
ATTENDRA is a desktop-based attendance management application developed using Java Swing. It provides separate interfaces for teachers and students to manage and record classroom attendance through QR codes.
Teachers can generate QR attendance sessions, manage student records and class schedules, monitor attendance records, and generate reports. Students can submit attendance by scanning a QR code using a webcam or by uploading a QR image. They can also view their class schedules and attendance history.
The application uses SQLite for database storage and Java data structures to organize and manage application records.

FEATURES
Teacher Portal
Dashboard
Attendance Records
QR Session Generator
Class Schedules
Student Management
Attendance Reports
My Profile
Settings
Student Portal
Dashboard
QR Attendance
Class Schedule
Attendance History
My Profile
Settings

REQUIREMENTS
Java Development Kit (JDK) 25
Maven for dependency management
IntelliJ IDEA or another Java IDE
Webcam (for live QR scanning)
External Libraries and Dependencies:
ZXing – QR code generation and decoding
SQLite JDBC – Database connectivity
Webcam Capture – Webcam access and live scanning

HOW TO BUILD AND RUN
Download or clone the ATTENDRA repository.
Open the project in IntelliJ IDEA.
Allow Maven to load and download the required dependencies.
Make sure JDK 25 is configured as the project SDK.
Locate attendra.main.Main.
Run the Main class to launch the application.

DATA STRUCTURES AND ALGORITHMS
Data Structures
Custom Hash Table
ArrayList
LinkedList
HashMap
LinkedHashMap
LinkedHashSet
TreeSet
Algorithms and Operations
Hashing
Separate Chaining
Rehashing
Linear Search
Filtering
Merge Sort

DATABASE
ATTENDRA uses SQLite to store attendance-related information, including attendance sessions, attendance records, and QR session information.
LIMITATIONS
The application is currently a desktop-based system.
Live QR scanning requires a compatible webcam.
The application requires a local database connection.
The system is intended for classroom attendance management and does not replace official institutional attendance records.
FUTURE WORK
Improve database backup and recovery mechanisms.
Strengthen account authentication and password security.
Enhance QR session security and validation.
Improve attendance report generation and data management.
Explore mobile-device support for student QR scanning.
 

