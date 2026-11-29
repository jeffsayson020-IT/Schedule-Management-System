# Find My Classroom System

> *Your class schedule, one search away.*

**Find My Classroom System** is a Java Swing desktop application that helps a school keep its class schedules organized and easy to find. Students look up their classes by section, faculty members check their own teaching schedule, and administrators manage the full list of schedules, all from one simple graphical interface.

The whole program lives in a single file, `FindMyClassroom.java` (package `schedule`), and uses only the Java standard library. No extra installations are needed.

---

## Table of Contents

- [Project Features](#project-features)
- [OOP Principles Applied](#oop-principles-applied)
- [Project Structure](#project-structure)
- [How to Run the Program](#how-to-run-the-program)
- [Sample Screenshots / Output / Highlights](#sample-screenshots--output--highlights)
- [Future Improvements](#future-improvements)
- [Thank You](#thank-you)
- [Team Members](#team-members)
- [Acknowledgment](#acknowledgment)

---

## Project Features

| Role | What they can do |
|------|------------------|
| **Student** | Enter a name and section, then view all classes for that section (subject, teacher, section, time, room). |
| **Faculty** | Enter a faculty name, then view their own classes (subject, section, time, room). |
| **Admin** | Log in, then **view** all schedules (sorted by subject), **add**, **update**, **delete** (with confirmation), and **export** every schedule to `Schedules.txt`. |

**General features**

- Searches for sections and teacher names are **case-insensitive**.
- **Input validation:** adding or updating a schedule requires every field to be filled in.
- **Duplicate detection:** adding a schedule that exactly matches an existing one is rejected.
- **Delete confirmation:** the admin must confirm before a schedule is removed.
- **Exit confirmation:** closing the window or pressing **EXIT** asks "Are you sure you want to exit?" first.
- **Read-only tables:** schedule tables cannot be edited by accident.
- **Consistent design:** a navy, blue, and gold theme with hover effects on buttons.
- **Sample data:** four schedules are loaded when the program starts.

---

## OOP Principles Applied

### Encapsulation

- The nested `Schedule` class groups the five pieces of data that describe a class (`subject`, `teacher`, `section`, `time`, `room`) together with its constructor, so a schedule is created and handled as one object.
- The list of schedules (`schedules`) is managed in one place, and every change to it goes through dedicated methods: `addSchedule()`, `updateSchedule()`, `deleteSchedule()`, and `sortSchedulesBySubject()`.
- The admin credentials (`ADMIN_USERNAME`, `ADMIN_PASSWORD`) and the theme colors are `static final` constants, so they cannot be changed while the program runs.
- Screen components (buttons, text fields, labels) are created as local variables inside the method that builds each screen, so one screen does not interfere with another.

### Inheritance

- `FindMyClassroom` **extends** `JFrame`, so it inherits all of the window behavior (`setTitle`, `setSize`, `setLayout`, `add`, `getContentPane`, `setVisible`, and more) instead of rewriting it.
- Anonymous subclasses extend existing Swing classes to customize them:
  - `DefaultTableModel` is extended so table cells are read-only.
  - `WindowAdapter` is extended to show the exit confirmation.
  - `MouseAdapter` is extended to create the button hover effect.

### Polymorphism

- **Method overriding** with `@Override`:
  - `isCellEditable(...)` in the `DefaultTableModel` subclasses (used by the student, faculty, and admin tables).
  - `windowClosing(...)` in the `WindowAdapter` subclass.
  - `mouseEntered(...)` and `mouseExited(...)` in the `MouseAdapter` subclass.
- **One interface, many behaviors:** every button calls the same `addActionListener(...)` method, but each lambda (for example `e -> mainMenu()` or `e -> adminLogin()`) supplies different behavior.
- **Objects used through a common type:** `JPanel.add(...)` accepts any `Component` (labels, buttons, text fields), and `JOptionPane.showConfirmDialog(...)` accepts an `Object[]` that mixes text and components.
- A lambda `Comparator` sorts the schedules by subject.

### Abstraction

- Helper methods hide the styling details so each screen only needs a single call: `createButton(...)`, `createPanel()`, `createTitle(...)`, `styleTable(...)`, and `refreshScreen()`.
- Every screen and operation is its own method (`welcomeScreen()`, `studentScreen()`, `addSchedule()`, `exportSchedules()`, and so on), so the program reads as a set of clear steps without exposing how each one is built.
- `Schedule` models a real-world class schedule as an object.
- The program relies on Swing's built-in abstractions (`JTable` with a table model, listeners, dialogs) instead of handling drawing and events at a low level.
- The project does not declare its own abstract classes or interfaces. Abstraction comes from methods and from the Java library's classes and interfaces.

---

## Project Structure

### Folder Structure

```
Schedule-Management-System/
├── .vscode/
├── docs/
│   ├── uml-class-diagram.png     # UML class diagram
│   ├── uml-class-diagram.mmd     # Mermaid source of the diagram
│   └── screenshots/              # Screenshots used in this README
├── src/main/java/schedule/
│   └── FindMyClassroom.java      # The entire application
├── .gitignore
├── Schedules.txt                 # Created by EXPORT SCHEDULES
└── README.md
```

### UML Class Diagram

![UML class diagram of FindMyClassroom](docs/umldiagram.png)

**How to read it**

- `~` means package-private (no modifier in the code), `+` means public.
- Underlined members are `static`.
- The hollow triangle shows inheritance: `FindMyClassroom` **extends** `JFrame`.
- The filled diamond shows composition: the class owns a static `ArrayList<Schedule>` holding zero or more `Schedule` objects.
- Dashed arrows show dependencies on Java library classes.

| Class | Role |
|-------|------|
| `FindMyClassroom` | The main window (`extends JFrame`). Holds the theme colors, the static `schedules` list, the admin credentials, and every screen, dialog, and schedule operation. |
| `Schedule` | A `static` nested data class with five `String` fields: `subject`, `teacher`, `section`, `time`, `room`. |

### Inside `FindMyClassroom.java`

The code is organized into labeled sections, in this order:

| Section | Contents |
|---------|----------|
| **School color theme** | Static `Color` constants: `NAVY`, `BLUE`, `GOLD`, `LIGHT`, `WHITE`, `DARK`, `GREEN`, `RED`. |
| **Schedule data** | The nested `Schedule` class, the static `schedules` list, and the admin credentials. |
| **Constructor** | Sets up the 900 x 600 window (minimum 700 x 500), the exit-confirmation listener, sample data, and the welcome screen. |
| **UI helpers** | `createButton`, `createPanel`, `createTitle`, `styleTable`, `refreshScreen`. |
| **Sample schedules** | `addSampleSchedules` (runs only if the list is empty). |
| **Screens** | `welcomeScreen`, `mainMenu`, `studentScreen`, `showStudentSchedule`, `showFacultySchedule`, `adminMenu`, `viewSchedules`. |
| **Login dialogs** | `facultyLogin`, `adminLogin`. |
| **Schedule management** | `exportSchedules`, `editSchedules`, `addSchedule`, `updateSchedule`, `deleteSchedule`, `sortSchedulesBySubject`. |
| **Main method** | Applies the cross-platform look and feel, styles dialogs, and launches the window on the Swing event thread. |

<details>
<summary><b>Method reference</b> (click to expand)</summary>

| Method | What it does |
|--------|--------------|
| `createButton(String, Color)` | Returns a styled `JButton` with a border, hand cursor, and hover color change. |
| `createPanel()` | Returns a `JPanel` with the light background color. |
| `createTitle(String)` | Returns a centered, navy `JLabel` title. |
| `styleTable(JTable)` | Applies fonts, colors, row height, a navy header, and centered cells to a table. |
| `refreshScreen()` | Calls `revalidate()` and `repaint()` after the content changes. |
| `addSampleSchedules()` | Adds the four sample schedules if the list is empty. |
| `welcomeScreen()` | Shows the title banner and **GET STARTED** button. |
| `mainMenu()` | Shows the Student, Admin, Faculty, and Exit buttons. |
| `studentScreen()` | Shows the name and section form for students. |
| `showStudentSchedule(name, section)` | Shows a table of schedules matching the section, or a "No Results" message. |
| `facultyLogin()` | Asks for a faculty name in a dialog. |
| `showFacultySchedule(facultyName)` | Shows a table of schedules where the teacher matches the name. |
| `adminLogin()` | Asks for a username and password and checks them against the constants. |
| `adminMenu()` | Shows the View, Edit, Export, and Back buttons. |
| `viewSchedules()` | Sorts the list by subject and shows every schedule in a table. |
| `editSchedules()` | Shows the Add / Update / Delete / Back choice and calls the matching method. |
| `addSchedule()` | Shows a form, validates the fields, rejects exact duplicates, then adds the schedule. |
| `updateSchedule()` | Lets the admin pick a schedule from a drop-down, edit its fields, and save the change. |
| `deleteSchedule()` | Lets the admin pick a schedule, confirm, then remove it. |
| `sortSchedulesBySubject()` | Sorts `schedules` alphabetically by subject, ignoring case. |
| `exportSchedules()` | Writes every schedule to `Schedules.txt` using `FileWriter`, replacing any existing file. |
| `main(String[])` | Entry point. Starts the app inside `SwingUtilities.invokeLater`. |

</details>

---

## How to Run the Program

### Requirements

- JDK 8 or newer

### Steps

The file declares `package schedule;`, so it must sit in a folder named `schedule` (for example `src/main/java/schedule/FindMyClassroom.java`).

1. **Clone the repository**
   ```bash
   git clone https://github.com/jeffsayson020-IT/Schedule-Management-System.git
   cd Schedule-Management-System
   ```
2. **Compile**
   ```bash
   javac -d out src/main/java/schedule/FindMyClassroom.java
   ```
3. **Run**
   ```bash
   java -cp out schedule.FindMyClassroom
   ```

You can also open the folder in VS Code (with the Extension Pack for Java) and run `FindMyClassroom.java` directly.

> **Tip:** Run the program from the repository root so that **EXPORT SCHEDULES** creates `Schedules.txt` there.

### Sample data and test logins

| Subject | Teacher | Section | Time | Room |
|---------|---------|---------|------|------|
| Database Management | Mr. Santos | BSIT 2A | 8:00 AM | Room 304 |
| Programming | Ms. Cruz | BSIT 2A | 10:00 AM | Room 205 |
| Networking | Mr. Reyes | BSIT 2A | 1:00 PM | Room 102 |
| Web Development | Ms. Garcia | BSIT 2B | 9:00 AM | Room 201 |

| To test... | Use |
|------------|-----|
| Student view | Any name, section `BSIT 2A` |
| Faculty view | `Mr. Santos` |
| Admin access | Username `admin`, password `1234` |

---

## Sample Screenshots / Output / Highlights

### Screenshots

**Welcome Screen**

![Welcome Screen](docs/screenshots/welcome-screen.png)

**Main Menu**

![Main Menu](docs/screenshots/main-menu.png)

**Student Information**

![Student Information](docs/screenshots/student-information.png)

**Student Schedule**

![Student Schedule](docs/screenshots/student-schedule.png)

**Faculty Schedule**

![Faculty Schedule](docs/screenshots/faculty-schedule.png)

**Admin Login**

![Admin Login](docs/screenshots/admin-login.png)

**Admin Menu**

![Admin Menu](docs/screenshots/admin-menu.png)

**All Class Schedules**

![All Class Schedules](docs/screenshots/all-schedules.png)

**Add Schedule**

![Add Schedule](docs/screenshots/add-schedule.png)

### Sample Output

**Student search** (name: any, section: `BSIT 2A`)

| Subject | Teacher | Section | Time | Room |
|---------|---------|---------|------|------|
| Database Management | Mr. Santos | BSIT 2A | 8:00 AM | Room 304 |
| Programming | Ms. Cruz | BSIT 2A | 10:00 AM | Room 205 |
| Networking | Mr. Reyes | BSIT 2A | 1:00 PM | Room 102 |

**Faculty search** (name: `Mr. Santos`)

| Subject | Section | Time | Room |
|---------|---------|------|------|
| Database Management | BSIT 2A | 8:00 AM | Room 304 |

**Admin: View Schedules** (sorted alphabetically by subject)

| Subject | Teacher | Section | Time | Room |
|---------|---------|---------|------|------|
| Database Management | Mr. Santos | BSIT 2A | 8:00 AM | Room 304 |
| Networking | Mr. Reyes | BSIT 2A | 1:00 PM | Room 102 |
| Programming | Ms. Cruz | BSIT 2A | 10:00 AM | Room 205 |
| Web Development | Ms. Garcia | BSIT 2B | 9:00 AM | Room 201 |

**Admin: Export Schedules** creates `Schedules.txt`:

```
Subject: Database Management
Teacher: Mr. Santos
Section: BSIT 2A
Time: 8:00 AM
Room: Room 304
-------------------------
Subject: Programming
Teacher: Ms. Cruz
Section: BSIT 2A
Time: 10:00 AM
Room: Room 205
-------------------------
...
```

### Highlights

- Three user roles (Student, Faculty, Admin) in one application.
- Complete **add / update / delete** management with validation and confirmation dialogs.
- Duplicate schedules are blocked automatically.
- Schedules can be exported to a plain text file with one click.
- Clean, consistent interface with a school color theme.
- No external libraries required.

---

## Future Improvements

- Save and load schedules from a file or database so data survives a restart. Right now schedules live in memory only, and `Schedules.txt` is an export that is never read back in.
- Make the `Schedule` fields `private` with getters and setters for stronger encapsulation, and move `Schedule` into its own file.
- Separate the data logic from the user interface.
- Store the admin password outside the source code (it is currently hard-coded) and add a password for faculty login.
- Use the student's name in the search, and detect room and time conflicts when adding or updating schedules.

---

## Thank You

Thank you for taking the time to explore **Find My Classroom System**! We hope it shows how a simple Java Swing application can make finding a classroom easier for students, faculty, and administrators alike. Your feedback and suggestions are always welcome.

---

## Team Members

| Name | Role |
|------|------|
| Sayson, Jefferson A. | Project Lead / Developer |
| Papasin, Rheyn Justin M. | Developer |
| Muñoz, Allen Joseph C. | Documentation / Tester |

GitHub: [jeffsayson020-IT/Schedule-Management-System](https://github.com/jeffsayson020-IT/Schedule-Management-System)

---

## Acknowledgment

We would like to thank our instructor for the guidance and feedback throughout this project, our classmates for their suggestions and testing, and our families and friends for their support. We also thank the creators of the Java platform and the Oracle Java documentation, which were our main references for Swing and AWT.
