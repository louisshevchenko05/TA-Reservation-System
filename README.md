# TA Reservation System

A web-based Teaching Assistant (TA) reservation and course management system developed using PHP, MySQL, JavaScript, HTML, and CSS.

## Project Overview

This project aims to simplify communication and appointment scheduling between students, teaching assistants, and instructors through a centralized web platform.

The system integrates appointment management, course information, discussion forums, announcements, and feedback into a single application.

## Key Features

### User Management
- User authentication
- Role-based functionality
- Separate dashboards for students, teaching assistants, and administrators

### Appointment Management
- TA availability and schedule management
- Student appointment reservations
- Upcoming appointment tracking
- Appointment history
- Appointment feedback

### Course Management
- Course information display
- Student enrollment
- Teaching assistant assignments
- Course announcements
- Announcement reactions

### Discussion Forum
- Course-based Q&A discussion rooms
- Question and reply functionality
- File and image attachment functionality

## Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Backend development |
| MySQL | Relational database management |
| HTML | Website structure |
| CSS | User interface design |
| JavaScript | Interactive functionality |
| SQL | Database queries and operations |
| Git & GitHub | Version control |

## Database Design

The system uses a relational database consisting of 12 interconnected tables:

- users
- roles
- user_roles
- courses
- course_students
- course_tas
- appointments
- ta_schedule
- appointment_feedback
- announcements
- announcement_reactions
- discussion_posts

Primary keys and foreign keys are used to maintain relationships and data integrity.

## System Architecture

User Interface (HTML, CSS, JavaScript)
        |
Backend Application (PHP)
        |
Relational Database (MySQL)

## Local Installation

1. Clone this repository.
2. Install a local PHP and MySQL environment, such as XAMPP.
3. Place the project folder inside the web server directory.
4. Create a MySQL database named `ta_reservation_system`.
5. Import `database.sql`.
6. Configure the database connection in `db_connect.php`.
7. Create test accounts and assign the appropriate roles.
8. Start Apache and MySQL.
9. Open the application through localhost.

## Learning Outcomes

- Full-stack web application development
- Relational database design
- Backend programming with PHP
- SQL queries and database operations
- Role-based application functionality
- User interface development
- Scheduling and reservation system design
- Software debugging and problem-solving

## Future Improvements

- Secure password hashing
- Enhanced input validation
- Improved mobile responsiveness
- Email notifications
- Automated testing
- Production deployment

## Privacy and Security

The database provided in this repository has been sanitized to remove existing personal information and user records.

This application is an educational prototype intended for local development and demonstration. Additional security improvements are required before production deployment.

## Author

Louis Shevchenko Sulaiman (黎益福)

Industrial and Information Management

National Cheng Kung University (NCKU)
