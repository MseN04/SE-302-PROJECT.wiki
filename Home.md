# Exam Scheduling System — Project Wiki

Welcome to the official Wiki of the **Exam Scheduling System**, a standalone Java Swing desktop application developed for the **SE 302 – Principles of Software Engineering** course at **İzmir University of Economics** (Section 2, Team #7).

The application automates the generation, validation, inspection, and persistence of conflict-free university exam schedules completely offline on Windows, without requiring an external database or server.

---

## 1. Team Members (Team #7)

* Mehmet Kerem Saman
* Mustafa Şen
* Mehmet İnci
* Umut Berk Şanlı
* Furkan Bayrak
* Abdullah Şamil Turan

---

## 2. Software Architecture

To keep scheduling logic decoupled from the graphical user interface, the application is structured into three layers launched from `Main`:

* **Model Layer (`model`):** Core domain entities and in-memory query methods (`Course`, `Student`, `Classroom`, `ExamSlot`, `ExamAssignment`, `ExamSchedule`). All model classes implement `java.io.Serializable` for disk persistence.
* **Service Layer (`service`):**
  * `CSVImporter`: Parses and validates the four CSV files, building an `ImportResult` with data maps and validation warnings.
  * `ConstraintManager`: Enforces scheduling rules (conflicts, consecutive exams, daily limits, blocked days) and allocates classrooms (including multi-room splitting).
  * `ScheduleGenerator`: Sorts courses by descending enrollment size and executes recursive backtracking to produce valid schedules.
  * `ScheduleStorage`: Saves and reloads serialized `ExamSchedule` objects from disk.
* **UI Layer (`ui`):** Implemented in Java Swing (`MainFrame`), providing the menu bar, exam period and constraint configuration toolbar, four tabbed schedule views, status bar, and offline User Manual dialog.

---

## 3. Installation & Running

### Option A: Windows Installer (End Users)
1. Go to the **Releases** section of this repository and download `ExamScheduler_Setup.exe` (v1.0).
2. Run the Inno Setup installer and follow the setup wizard.
3. Launch **Exam Scheduling System** from the Desktop shortcut or Start Menu.
4. No separate Java installation, database setup, or internet connection is required.

### Option B: Build & Run from Source (Developers)
* **Prerequisite:** Java Development Kit (**JDK 24** recommended; compatible with JDK 21+).
* **IntelliJ IDEA:**
  1. Clone the repository or extract the Source code (zip) archive from the latest Release.
  2. Open the project in IntelliJ IDEA, set the Project SDK to JDK 24, and mark `src` as **Sources Root**.
  3. Run `Main.java`.
* **Command Prompt (CLI):**
  1. Open Command Prompt in the project root directory.
  2. Create an `out` directory, compile all `.java` files under `src` with `javac -d out src/Main.java src/model/*.java src/service/*.java src/ui/*.java`, and launch with `java -cp out Main`.

---

## 4. User Guide

1. **Import / Re-import CSV Data:** Click **Import / Re-import CSVs** (or `File → Import / Re-import CSV Files...`) and select the folder containing the four CSV files (courses, students, classrooms & capacities, attendance lists). Re-importing replaces the active dataset and refreshes all dropdowns without restarting.
2. **Configure Exam Period & Constraints:**
   * Set total **Days** and **Slots/Day**.
   * Toggle **No Consecutive Exams (FR 11)**.
   * Optionally enter comma-separated **Blocked Days** (e.g., `2, 5`).
3. **Generate Schedule:** Click **Generate Schedule** (or `Schedule → Generate Exam Schedule`). The bottom status bar confirms constraint satisfaction and displays execution time.
4. **Inspect Across Four Views:**
   * **Classroom View (FR 5):** Shows exams per room with seated / total enrollment counts for multi-room splits.
   * **Student View (FR 6):** Displays individual student schedules, time slots, and exact assigned rooms (supports student search).
   * **Course View (FR 7):** Displays the assigned day, time slot, total enrollment, and all assigned classrooms for a course.
   * **Day / Slot View (FR 8):** Lists all scheduled exams for a selected day grouped by time slot.
5. **Save & Load Schedules:** Use `File → Save Schedule...` and `File → Load Schedule...` to persist and restore schedules without regenerating.
6. **Built-in Help:** Access the offline manual anytime via `Help → User Manual`.

---

## 5. Requirements Summary

### Functional Requirements (FR 1 – FR 16)
* **Data Management:** CSV import (FR 1), session re-import without restart (FR 2), and format/referential integrity validation with non-crashing warning dialogs (FR 16).
* **Scheduling & Constraints:** Configurable days/slots (FR 3), automated generation (FR 4), custom blocked days (FR 9), no simultaneous exams per student (FR 10), no consecutive exams on the same day (FR 11), max 2 exams per day per student (FR 12), classroom capacity enforcement with multi-room splitting (FR 13), and no classroom collisions in the same slot (FR 14).
* **Views & Persistence:** Classroom, Student, Course, and Day/Slot views (FR 5–FR 8) and disk save/load (FR 15).

### Non-Functional Requirements (NFR 1 – NFR 4)
* **NFR 1 (Usability / Documentation):** Built-in offline User Manual under `Help → User Manual`.
* **NFR 2 (Platform):** Runs natively on Windows via Java Swing and Inno Setup installer.
* **NFR 3 (Language):** 100% English user interface, dialogs, and documentation.
* **NFR 4 (Performance):** Generates valid schedules well under the 15-second limit (~35–45 ms on test datasets).

---

## 6. Test Datasets & Verification

All test datasets are included in the repository to verify normal operation, edge cases, and error handling:

| Dataset | Courses | Students | Classrooms (Total Capacity) | Verification Purpose |
| :--- | :---: | :---: | :---: | :--- |
| `sample_data` | 20 | 250 (11 zero-exam) | 10 (400 seats) | Baseline functional verification & performance (NFR 4) |
| `test1` | 30 | 400 (10 zero-exam) | 14 (515 seats) | Full-scale test: multi-room splitting (FR 13), parallel slots (FR 14), blocked days (FR 9), re-import (FR 2) |
| `test2` | 22 | 260 (5 zero-exam) | 11 (395 seats) | Corrupted data: 7 invalid format/capacity & unknown ID warnings (FR 16), duplicate cleanup |
| `test3` | 20 | 250 | 5 (150 seats) | Negative overflow test: `CourseCode_01` (180 students > 150 total seats) caught safely before backtracking |
