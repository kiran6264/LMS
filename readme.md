#  Scholarship Management System

A web-based platform that simplifies the process of applying and managing Learning environments for students and administrators.



## Table of Contents

- [About](#about)
- [Features](#features)
- [Technologies](#TechStack)
- [Installation](#installation)
- [Usage](#usage)
- [PendingFeatures](#PendingFeatures)
- [Folder Structure](#folder-structure)




##  About

The Simple Learning Management System (LMS) is designed to offer administrators an intuitive, responsive, and user-friendly platform for managing college and course data. It streamlines the process of viewing, adding, updating, and removing records, making academic management more efficient and organized.


## Features
**Student**
- View assigned course materials (PDFs with titles & descriptions)
- Download materials directly from the platform
- View assignments filtered by enrolled course
- Check attendance records, including:
- Individual logs (date & status)
- Visual attendance circle showing percentage with color coding
- View enrolled course and college information

**Trainer**
- Access all courses assigned to the trainer
- View enrolled students for each course
- Mark attendance by date and status
- Upload course materials and assignments with file, title, and description
- Monitor student participation through attendance and uploads

**Admin**
- Secure admin login
- Manage colleges: add, update, or delete
- Manage courses: create, assign trainers, or remove
- Manage student and trainer records
- View all courses, colleges, and assignments in a central dashboard
- Track materials and assignments uploaded





##  Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)

- **Backend**: Node.js with Express.js for REST API development

- **Authentication**: JWT (JSON Web Token) for secure login and role-based access control

- **Database**: MySQL / SQL for storing user, course, attendance, and material data

- **File Uploads**: Multer middleware to handle PDF uploads for materials and assignments

- **API Communication**: Fetch API used in frontend to communicate with backend endpoints

- **File Storage**: PDFs saved in /uploads/materials/ and /uploads/assignments/ and Paths stored in the SQL database



##  Installation


### 1. Install All Requried Packages

```bash
npm install express mysql2 jsonwebtoken bcryptjs multer cors dotenv
```

### 2. Set Up the SQL Database

```bash
Set up MySQl80 wrokbench 80.4.2
```
### 3. Configure Environment Variables
```bash
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=student_portal
JWT_SECRET=your_jwt_secret
```
### 4. Run the Server
```bash
node index.js
```
### 5. Start the Frontend
```bash
index.html (localhost:5000) 
```
## Pending Features
- **Profile Editing**: Allow Admins, Trainers, and Students to update their name, email, and password dynamically.

- **Course Search & Filtering**: Enable users to search and filter courses by category, duration, or college.

- **Enrollment Sorting**: Allow sorting of enrolled students by name, performance, or course.

- **Email Notifications**: Send email updates when students enroll, complete, or drop a course.

- **Role-Based Access Control**: Add multi-admin and trainer roles with custom permissions.

- **Dashboard Analytics**: Show total users, courses, colleges, and active enrollments on the admin dashboard.

- **Progress Tracking**: Enable students to see their course progress and completion status.

- **Feedback System**: Allow students to rate and review courses or trainers.


## Usage
- Students can register, log in, browse available colleges and courses, and enroll in preferred courses.

- Trainers can securely log in, add and manage course content, and view enrolled students.

- Admins can log in with secure credentials, manage all users, add/edit/delete colleges and courses, and oversee the entire LMS system.


## Folder Structure

```
simple-lms/
├── public/
│   ├── about.html
│   ├── student.html
│   ├── trainer.html
│   ├── login.html
│   ├── admin.html
│   ├── about.js
│   ├── student.js
│   ├── trainer.js
│   ├── login.js
│   ├── admin.js
│   └── styles/
│       ├── student.css
│       ├── trainer.css
│       ├── about.css
│       ├── login.css
│       └── admin.css
└── README.md

```



