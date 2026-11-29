# Smart Library Seat Management System

An enterprise-grade, modern desktop application built for university library seat management. Designed as an academic capstone/mini-project demonstrating all concepts required by the university Java curriculum.

---

## 1. Project Overview

The **Smart Library Seat Management System** provides real-time seating visibility, self-service desk reservations, interactive check-in/out workflows, automated no-show auto-release, and administrative analytics for university libraries.

### Key Capabilities:
* **Interactive Floor Plan Grid:** Visual 4x5 seating pods across independent library floors (20 seats per floor) with real-time status indicators (🟢 Available, 🟡 Reserved, 🔴 Occupied) and facility badges (🔌 Power Socket, 🪟 Window View, 🖥️ PC Workstation).
* **Strict Overlap Prevention:** Mathematical time-slot validation preventing double bookings:
  $$\text{Overlap} \iff (\text{NewStart} < \text{ExistingEnd}) \land (\text{NewEnd} > \text{ExistingStart})$$
* **No-Show Detection & Grace Period:** 15-minute grace period after slot start; unattended reservations automatically transition to `NO_SHOW` and release seats.
* **Smart Rule-Based Recommendation:** Scores and ranks available seats based on student study preferences.
* **Live Analytics & Reports:** Occupancy metrics, JavaFX `PieChart` visual capacity breakdown, and CSV report export.
* **Dual Theme Engine:** Clean Academic Red Light theme (default) and Deep Crimson Dark theme with session persistence via Java Object Serialization.

---

## 2. Technology Stack & Architecture

| Layer | Technologies Used |
| :--- | :--- |
| **Language** | Java 17+ (Compiled on Oracle JDK 26) |
| **User Interface** | JavaFX 21 (Controls, FXML, Graphics, Charts, CSS3) |
| **Database** | MySQL Server 8.0+ |
| **Database Access** | JDBC with Data Access Object (DAO) Pattern |
| **Build Tool** | Apache Maven 3.9+ (Wrapper included via `mvnw.cmd`) |
| **Testing** | JUnit 5 Jupiter |
| **Security** | Salted SHA-256 Cryptographic Password Hashing |

### Architecture: 3-Tier Layered Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 PRESENTATION LAYER (JavaFX)                 │
│      FXML Views, Custom CSS Themes, UI Controllers          │
├─────────────────────────────────────────────────────────────┤
│                  BUSINESS / SERVICE LAYER                   │
│   BookingService, SeatService, AuthService, Recommender     │
├─────────────────────────────────────────────────────────────┤
│                 DATA ACCESS LAYER (DAO Pattern)             │
│   UserDAO, FloorDAO, SeatDAO, BookingDAO, ActivityLogDAO    │
│       • PreparedStatements  • JDBC Transactions             │
├─────────────────────────────────────────────────────────────┤
│                    DATABASE LAYER (MySQL)                   │
│      Foreign Keys, Unique Constraints, Indexed Lookups      │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Java Syllabus Concepts Mapping

Every syllabus concept is explicitly demonstrated in the codebase:

| Java Syllabus Requirement | Implementation in Project | File Reference |
| :--- | :--- | :--- |
| **Abstraction** | `abstract class User` with common identity and abstract polymorphic `getRoleDisplayName()` | `src/main/java/com/library/seatmgmt/model/User.java` |
| **Encapsulation** | Private fields, getters, setters, invariant checks | Domain models in `model/` |
| **Inheritance** | `Student extends User` and `Admin extends User` | `Student.java`, `Admin.java` |
| **Polymorphism** | Overridden methods, dynamic method dispatch in collections | `getRoleDisplayName()`, `toString()` |
| **Interfaces** | Clean contracts separating business logic from MySQL implementations | `dao/` package interfaces |
| **Custom Exceptions** | Hierarchy with `LibraryException` as root, `BookingConflictException`, `SeatUnavailableException`, etc. | `exception/` package |
| **Collections & Generics** | Generic collections (`List<Seat>`, `Map<Integer, Booking>`), custom `Comparator` | `RecommendationService.java`, DAOs |
| **Date & Time API** | Modern `LocalDate`, `LocalTime`, `LocalDateTime`, `Duration` without legacy Date | `Booking.java`, `ValidationUtil.java` |
| **File I/O & CSV Export** | Writing formatted spreadsheet reports with `BufferedWriter` & `FileWriter` | `src/main/java/com/library/seatmgmt/util/FileUtil.java` |
| **Object Serialization** | Persisting user theme preferences across sessions using `ObjectOutputStream` / `ObjectInputStream` | `src/main/java/com/library/seatmgmt/util/SerializationUtil.java` |
| **Logging** | Rotating application audit log files using `java.util.logging.Logger` | `src/main/java/com/library/seatmgmt/util/LoggerUtil.java` |
| **JDBC Transactions** | Atomic booking creation with `setAutoCommit(false)`, `commit()`, and `rollback()` | `src/main/java/com/library/seatmgmt/dao/impl/BookingDAOImpl.java` |

---

## 4. Setup and Execution Instructions

### Step 1: Database Setup (MySQL)
1. Ensure your MySQL server service is running.
2. Open MySQL Workbench, MySQL CLI, or your preferred SQL tool.
3. Execute the provided SQL script:
   ```powershell
   mysql -u root -p < schema.sql
   ```
4. Verify or update your database credentials in:
   `src/main/resources/config/db.properties`
   ```properties
   db.url=jdbc:mysql://localhost:3306/library_seat_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
   db.username=root
   db.password=YOUR_PASSWORD
   ```

### Step 2: Running Automated Unit Tests
To run the automated JUnit 5 test suite verifying conflict algorithms, serialization, file I/O, and scoring:
```powershell
.\mvnw.cmd test
```

### Step 3: Launching the Desktop JavaFX Application
To launch the native desktop GUI:
```powershell
.\mvnw.cmd javafx:run
```
*(Alternatively, open the project in **IntelliJ IDEA** and run `src/main/java/com/library/seatmgmt/Main.java`).*

### Step 4: Web Browser Preview (Optional)
A companion preview server is available for instant inspection in any web browser:
```powershell
java -cp target/classes com.library.seatmgmt.util.WebPreviewServer
```
Open: **http://localhost:8080**

---

## 5. Default Demonstration Accounts

| Role | Username | Password | Purpose |
| :--- | :--- | :--- | :--- |
| **Student** | `student1` | `password123` | Arjan Singh Sawhney — Reserve seats, test check-in/out, view personal history |
| **Student** | `student2` | `password123` | Arnav Chachra — Reserve seats, test check-in/out, view personal history |
| **Student** | `student3` | `password123` | Parth Singh — Reserve seats, test check-in/out, view personal history |
| **Administrator** | `admin` | `password123` | Mr. Divij Misra — Manage floors, inspect live PieChart, trigger no-show auto-release |
