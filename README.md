
# Student Assignment Submission & Deadline Tracker

## 1. Project Title

**Student Assignment Submission & Deadline Tracker**

## 2. Project Overview

The Student Assignment Submission & Deadline Tracker is a student-oriented assignment management system designed to help students organize their academic assignments and manage submission deadlines efficiently.

The proposed system allows students to view institution-assigned assignments, check deadlines, upload completed assignment files, and monitor their submission status. It aims to reduce missed deadlines, improve time management, and make assignment tracking easier for students.

This project is currently proposed as a prototype for a college practical project.

## 3. Problem Statement

Students often face difficulties managing multiple assignments, remembering submission deadlines, and keeping track of completed and pending work. Manual tracking using notebooks or messages can lead to missed deadlines, confusion, and late submissions.

The Student Assignment Submission & Deadline Tracker aims to provide a simple and organized platform where students can view assignments, track deadlines, and monitor their submission progress in one place.

## 4. Objectives

- To provide a centralized dashboard for student assignments.
- To display assignment details and submission deadlines.
- To help students identify pending and completed assignments.
- To provide an option for uploading completed assignment files.
- To track assignment submission status.
- To display submission confirmation and uploaded file information.
- To help students manage their time and avoid late submissions.

## 5. Features

### Student Dashboard
- Displays an overview of assignments.
- Shows pending, submitted, and late assignments.
- Highlights upcoming deadlines.

### Assignment List
- Displays assignment titles and descriptions.
- Shows assigned dates and due dates.
- Provides assignment submission information.

### Assignment Deadline Tracking
- Displays deadlines for each assignment.
- Helps students identify upcoming submissions.
- Highlights overdue assignments.

### Assignment File Upload
- Provides an interface for selecting completed assignment files.
- Allows students to upload files before the deadline (planned functionality).

### Submission Status
Assignments can have the following statuses:

- **Submitted:** Assignment submitted before or on the deadline.
- **Pending:** Assignment has not yet been submitted and the deadline has not passed.
- **Late:** Assignment submitted after the deadline or remains overdue, depending on the system's status rules.

### Submission Confirmation
- Displays a confirmation message after a successful submission (planned functionality).
- Shows the submission date and time.

### Uploaded File Information
- Displays the uploaded file name.
- Shows file type and file size.
- Displays the submission timestamp.

### Upcoming Deadline Tracking
- Displays assignments with approaching deadlines.
- Helps students prioritize their academic work.

## 6. System Workflow

1. Student opens the application.
2. Student views the dashboard.
3. The system displays the assignment list.
4. Student checks assignment details and deadlines.
5. Student selects an assignment.
6. Student chooses the completed assignment file.
7. Student submits the file through the submission interface.
8. The system processes the submission (planned functionality).
9. The submission status is updated.
10. Student views the submission confirmation and file information.

## 7. Technologies Used

The following beginner-friendly technologies are suggested for developing this project:

| Technology | Purpose |
|------------|---------|
| HTML5 | Structure of the web application |
| CSS3 | Styling and responsive design |
| JavaScript | Interactive features and basic logic |
| Python | Backend development |
| Flask | Connecting frontend with backend |
| SQLite | Database for assignment and submission records |

### Technology Description

- **HTML:** Creates the structure of webpages.
- **CSS:** Makes the application attractive and user-friendly.
- **JavaScript:** Adds interactivity and dynamic behavior.
- **Python:** Handles application logic.
- **Flask:** Provides a simple framework for building the web application.
- **SQLite:** Stores assignment details and submission records in a database.

These technologies are suitable for beginners and can be introduced gradually during project development.

## 8. Project Structure

The following is a suggested project structure:

```text
Student-Assignment-Submission-Deadline-Tracker/
│
├── app.py
├── README.md
├── requirements.txt
│
├── templates/
│   ├── index.html
│   ├── dashboard.html
│   ├── assignments.html
│   └── submission.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
│
├── uploads/
│   └── (uploaded files - planned)
│
└── database/
    └── assignments.db
```

*Note: This is a proposed structure. Files and folders may be added as development progresses.*

## 9. How the System Works

The proposed application works through the following modules:

### Module 1: Dashboard
Provides a summary of assignments, pending submissions, completed submissions, and upcoming deadlines.

### Module 2: Assignment Management
Displays assignment titles, descriptions, assigned dates, and due dates.

### Module 3: Deadline Tracking
Helps students monitor deadlines and identify assignments that are due soon or overdue.

### Module 4: File Submission
Allows students to select and submit completed assignment files through the application interface.

### Module 5: Submission Status
Tracks assignment status as Submitted, Pending, or Late.

### Module 6: Submission Information
Displays the uploaded file name, file type, file size, and submission date and time.

*These modules describe the planned functionality of the prototype. Actual implementation and server-side file storage are not yet completed.*

## 10. Installation and Setup

Since this project is currently a proposed prototype, the following setup steps are intended for the planned Flask-based implementation.

### Prerequisites

- Python 3.x
- Visual Studio Code or any Python code editor
- Basic knowledge of HTML, CSS, Python, and JavaScript

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Student-Assignment-Submission-Deadline-Tracker.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Student-Assignment-Submission-Deadline-Tracker
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

Once the Flask implementation and `requirements.txt` are available:

```bash
pip install -r requirements.txt
```

### Step 6: Run the Application

After the backend has been implemented:

```bash
python app.py
```

Open the application in your browser using the local address provided by Flask, typically:

```text
http://127.0.0.1:5000
```

*The above instructions describe the planned development setup. The application may not run until the required source files and functionality have been implemented.*

## 11. Future Scope

The project can be enhanced in the future with the following features:

- Student login and authentication.
- Teacher or administrator login.
- Integration with institutional assignment systems.
- Real database management.
- Actual server-side file storage.
- Email or notification reminders for upcoming deadlines.
- Automatic late-submission detection.
- Assignment search and filtering.
- Download submitted assignments.
- Teacher feedback and grading system.
- Mobile-friendly responsive interface.
- Dashboard analytics and progress reports.

---

## Project Status

**Status:** Proposed Project / Prototype

This project is currently in the planning and prototype stage. The described features and workflow represent the proposed design. Full implementation, institutional integration, database connectivity, and actual server-side file storage are future development tasks.

---

## Conclusion

The Student Assignment Submission & Deadline Tracker aims to make assignment management easier and more organized for students. By providing a centralized dashboard, deadline tracking, file submission options, and submission status monitoring, the proposed system can help students improve their academic organization, time management, and assignment completion habits.


