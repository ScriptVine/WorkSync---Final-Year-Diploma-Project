
# 🕒 WorkSync – Lecturer Attendance Tracking System

WorkSync is my Final Year Project developed as part of my Diploma in Information Technology at Raffles University.

The application combines lecturer attendance tracking, location verification, working-hour analytics and teaching timetable management into a single workspace.

The goal was to simplify attendance management and provide lecturers with better visibility of their working hours and teaching schedules.

## 📱 Application Preview

Application screenshots coming soon.

## 💡 What It Does

WorkSync allows lecturers to clock in and out, track their working hours and manage their teaching schedules.

The system verifies the lecturer's device location during clock-in to check whether they are within the designated campus area.

Attendance records are stored in Cloud Firestore, allowing lecturers to review completed work sessions and view weekly and monthly working-hour summaries.

Lecturers can also import their teaching timetables directly from supported PDF documents, review extracted class details and make corrections before saving.

## ✨ Features

- Secure lecturer authentication
- Location-verified clock-in
- Clock-out and automatic session duration calculation
- Duplicate active session prevention
- Attendance history
- Weekly and monthly working-hour summaries
- PDF timetable import and extraction
- Timetable review and editing
- Semester-based teaching schedules
- Lecturer profile management

## 📲 Application Screens

| Screen | Function |
|---|---|
| Home | Attendance tracking, weekly hours and today's classes |
| Schedule | PDF timetable import and management |
| History | Completed attendance sessions |
| Analytics | Weekly and monthly working-hour summaries |
| Profile | Lecturer account information and logout |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Flutter | Application interface |
| Dart | Application logic |
| Firebase Authentication | Secure user authentication |
| Cloud Firestore | Cloud database |
| Device Location | Campus location verification |
| PDFium / pdfrx | PDF timetable extraction |
| Visual Studio Code | Development environment |
| Google Chrome | Browser testing |

## 🧠 System Architecture

The application follows a three-layer architecture:

- **Presentation Layer:** Flutter screens and user interface.
- **Application Layer:** Business logic, validation and services.
- **Backend Layer:** Firebase Authentication and Cloud Firestore.

Location verification is performed during clock-in, while timetable PDFs are processed locally before reviewed schedule data is saved to Firestore.

## 🔄 Development Methodology

The project was developed using an iterative prototyping approach.

Requirements → Interface Design → Development → Testing → Refinement

The application was continuously improved based on supervisor feedback and development testing.

## 🧪 Testing Results

| Test | Result |
|---|---|
| Automated Tests | 33/33 Passed |
| Static Analysis | Passed |
| Release Web Build | Passed |
| PDF Timetable Extraction | 7 sessions extracted and checked |

Testing covered core application functionality, timetable management and selected access-control restrictions.

## 📂 Project Deliverables

### 🎥 Application Demonstration

[Watch the WorkSync Application Demo](https://youtube.com/shorts/rK6tL8liVp0)

### 📊 Presentation Slides

[View Presentation Slides](WorkSync%20Presentation.pdf)

### 💻 Source Code

[Download WorkSync Source Code (ZIP)](https://drive.google.com/file/d/1ZFkByXsEJ0iOcvpXvcAxKSLQnqBZV1kW/view?usp=sharing)

### 🎨 Project Poster

![WorkSync Project Poster](WorkSync-poster.png)

[View Full Poster](WorkSync-poster.png)

## 🚀 Future Improvements

- On-campus location reliability testing
- Native Android and iOS testing
- Support for additional PDF timetable formats
- Automated supervisor email notifications
- Attendance reminders
- Lecturer usability evaluation
- Supervisor reporting features

## 📚 What I Learned

Through this project, I gained practical experience in:

- Flutter application development
- Firebase integration and cloud databases
- User authentication and access control
- Location-based application functionality
- PDF data extraction and processing
- Software testing and debugging
- Iterative software development
- Technical documentation and project management

## 🎓 Project Information

- **Project:** WorkSync – Lecturer Attendance Tracking System
- **Type:** Final Year Project
- **University:** Raffles University
- **Programme:** Diploma in Information Technology
- **Developer:** Maaha Sami
- **Year:** 2026

---

Developed as an academic project and a foundation for future development.

