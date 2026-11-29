Find My Classroom System
A Java Swing desktop application for looking up and managing class schedules. Students find their classes by section, faculty see their own teaching load, and admins can add, update, delete, view, and export schedules.
The whole application lives in a single class, `FindMyClassroom`, inside the `schedule` package. It has no external dependencies, only the Java standard library (Swing and AWT).
---
Table of Contents
Features
Getting Started
Application Flow
UML Class Diagram
Code Reference
Project Structure
Limitations and Future Improvements
---
Features
Role	What they can do
Student	Enter a name and section, then view all classes for that section (subject, teacher, section, time, room).
Faculty	Enter a faculty name, then view their own classes (subject, section, time, room).
Admin	Log in with a username and password, then view all schedules (sorted by subject), add, update, delete (with confirmation), and export everything to `Schedules.txt`.
Other details:
Searches for sections and teacher names are case-insensitive.
Adding or updating a schedule requires every field to be filled in.
Adding a schedule that exactly matches an existing one is rejected as a duplicate.
Closing the window or pressing EXIT asks for confirmation first.
A consistent navy, blue, and gold theme is applied to every screen.
---
Getting Started
Requirements
JDK 8 or newer
Compile and run
From the root of the repository:
```bash
javac -d out src/main/java/schedule/FindMyClassroom.java
java -cp out schedule.FindMyClassroom
```
Or open the folder in VS Code (with the Extension Pack for Java) and run `FindMyClassroom.java`.
> **Tip:** Run the program from the repository root so that **EXPORT SCHEDULES** writes `Schedules.txt` there.
Try it out
The app starts with four sample schedules:
Subject	Teacher	Section	Time	Room
Database Management	Mr. Santos	BSIT 2A	8:00 AM	Room 304
Programming	Ms. Cruz	BSIT 2A	10:00 AM	Room 205
Networking	Mr. Reyes	BSIT 2A	1:00 PM	Room 102
Web Development	Ms. Garcia	BSIT 2B	9:00 AM	Room 201

To test...	Use
Student view	Any name, section `BSIT 2A`
Faculty view	`Mr. Santos`
Admin access	Username `admin`, password `1234`
---
Application Flow
Solid arrows show forward navigation, dashed arrows show going back. Dark blue boxes are screens, gold rounded boxes are dialogs, and red boxes mark the start and end of the program. Dialogs return to the screen they were opened from.
![Screen navigation flow](docs/screen-flow.png)
---
UML Class Diagram
![UML class diagram of FindMyClassroom](docs/uml-class-diagram.png)
How to read it
`~` means package-private (no modifier in the code), `+` means public.
Underlined members are `static`.
The hollow triangle shows inheritance: `FindMyClassroom` extends `JFrame`.
The filled diamond shows composition: the class owns a static `ArrayList<Schedule>` that holds zero or more `Schedule` objects.
Dashed arrows show dependencies on Java library classes the code uses.
Class	Role
`FindMyClassroom`	The main window (`extends JFrame`). Holds the theme colors, the static `schedules` list, the admin credentials, and every screen, dialog, and schedule operation.
`Schedule`	A `static` nested data class with five `String` fields: `subject`, `teacher`, `section`, `time`, `room`.
The Mermaid sources for both diagrams are in `docs/`. Edit the `.mmd` files and paste them into mermaid.live to re-export an updated image.
---
Code Reference
Group	Methods	Purpose
Entry point	`main`, constructor	Applies the look and feel, loads sample data, and opens the window.
UI helpers	`createButton`, `createPanel`, `createTitle`, `styleTable`, `refreshScreen`	Reusable styling for buttons (with hover effect), panels, titles, and tables. `refreshScreen` calls `revalidate()` and `repaint()`.
Screens	`welcomeScreen`, `mainMenu`, `studentScreen`, `showStudentSchedule`, `showFacultySchedule`, `adminMenu`, `viewSchedules`	Each screen clears the content pane, builds a new panel, and displays it.
Login dialogs	`facultyLogin`, `adminLogin`	Pop-up forms. The admin login is checked against `ADMIN_USERNAME` and `ADMIN_PASSWORD`.
Schedule management	`editSchedules`, `addSchedule`, `updateSchedule`, `deleteSchedule`	`editSchedules` shows the Add / Update / Delete / Back choice and calls the matching method.
Data utilities	`addSampleSchedules`, `sortSchedulesBySubject`, `exportSchedules`	Seeds the sample data, sorts alphabetically by subject, and writes all schedules to `Schedules.txt` (overwriting the old file).
Implementation notes:
Schedule tables use an anonymous `DefaultTableModel` subclass that makes every cell read-only.
Button and window events use lambdas and anonymous `MouseAdapter` / `WindowAdapter` classes.
---
Project Structure
```
Schedule-Management-System/
├── .vscode/
├── docs/
│   ├── uml-class-diagram.png     # UML class diagram
│   ├── uml-class-diagram.mmd     # Mermaid source
│   ├── screen-flow.png           # Screen navigation diagram
│   └── screen-flow.mmd           # Mermaid source
├── src/main/java/schedule/
│   └── FindMyClassroom.java      # The entire application
├── .gitignore
├── Schedules.txt                 # Created by EXPORT SCHEDULES
└── README.md
```
---
Limitations and Future Improvements
Current behavior worth knowing about:
No persistence. Schedules live in memory only, so every restart resets to the four sample schedules. `Schedules.txt` is an export and is never read back in.
Simple access control. The admin username and password are hard-coded in the source, and the faculty login only asks for a name.
Student name is not used for searching. It must be filled in, but only the section filters the results.
Exact-name matching. Faculty lookup needs the teacher name exactly as stored (for example `Mr. Santos`), and time is free-form text.
Limited conflict checks. Only exact duplicates are blocked. Two classes in the same room at the same time are allowed.
Ideas for next steps:
Save and load schedules from a file or database.
Move `Schedule` into its own file and separate the data logic from the UI.
Store hashed credentials outside the source code.
Add room and time conflict detection.
---
Author
Made by jeffsayson020-IT.
