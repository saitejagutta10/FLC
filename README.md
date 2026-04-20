# Furzefield Leisure Centre — Booking System
### 7COM1025 Programming for Software Engineers | University of Hertfordshire

---

## Quick Start

### Prerequisites
- Java 17+ JDK
- Apache Maven 3.6+

### Build & Run

```bash
# 1 — Compile and run all JUnit 5 tests
mvn test

# 2 — Package into a self-contained executable JAR
mvn package

# 3 — Run the program
java -jar target/FLC-Booking-System.jar
```

---

## Project Structure

```
FLC/
├── pom.xml
└── src/
    ├── main/java/flc/
    │   ├── Main.java                   Entry point
    │   ├── model/
    │   │   ├── Day.java                Enum: SATURDAY | SUNDAY
    │   │   ├── TimeSlot.java           Enum: MORNING | AFTERNOON | EVENING
    │   │   ├── BookingStatus.java      Enum: BOOKED | CHANGED | CANCELLED | ATTENDED
    │   │   ├── Member.java             Member entity
    │   │   ├── Lesson.java             Lesson entity (capacity, price, reviews)
    │   │   ├── Booking.java            Booking entity (state machine)
    │   │   ├── Review.java             Post-attendance review & rating
    │   │   └── Timetable.java          Indexed collection of lessons
    │   ├── service/
    │   │   └── SystemManager.java      Central controller (Façade pattern)
    │   ├── data/
    │   │   └── DataInitializer.java    10 members | 48 lessons | 22+ reviews
    │   └── ui/
    │       └── ConsoleUI.java          9-option menu-driven CLI
    └── test/java/flc/
        └── FLCSystemTest.java          23 JUnit 5 tests
```

---

## System Design

### Class Diagram (text)

```
Member          Booking              Lesson
──────          ───────              ──────
memberId   1──< memberId        1──< lessonId
name            bookingId >──1       exerciseType
email           lessonId             day : Day
                status               timeSlot : TimeSlot
                                     weekNumber
Review                               price
──────                               bookedMemberIds
memberId                             reviews : List<Review>
lessonId
rating (1-5)         Timetable
comment              ─────────
                     lessons : Map<id, Lesson>
```

### Design Patterns

| Pattern | Location | Justification |
|---------|----------|---------------|
| **Façade** | `SystemManager` | Single API surface; hides internal coordination between Member, Lesson, Booking |
| **Repository** | `Timetable` | Encapsulates multi-index lesson lookup (by ID, day, type) |
| **Value Object** | `Review` | Immutable after creation; no identity |
| **State Machine** | `Booking` | Explicit lifecycle: BOOKED → CHANGED/CANCELLED/ATTENDED |
| **Factory Method** | `DataInitializer` | Centralised object creation keeps `Main` clean |

### Design Principles

- **SRP**: Each class has one reason to change (`Lesson` manages capacity; `SystemManager` manages rules)
- **OCP**: New exercise types, days, or time slots can be added via enums / data without changing business logic
- **Encapsulation**: All fields private; mutation only through explicit methods
- **DRY**: `requireMember`, `requireLesson`, `requireActiveBooking` helpers eliminate repetitive validation

---

## Business Rules Enforced

| Rule | Enforced in |
|------|------------|
| Max 4 members per lesson | `Lesson.addMember()` + `SystemManager.bookLesson()` |
| No duplicate bookings | `SystemManager.bookLesson()` |
| No time conflicts | `SystemManager.checkTimeConflict()` |
| Booking ID never reused | Sequential counter in `SystemManager.generateBookingId()` |
| Only ATTENDED bookings in reports | `Lesson.getAttendanceCount()` uses review count |
| Rating must be 1–5 | `Review` constructor + `SystemManager.attendLesson()` |

---

## Sample Data

| Type | Count |
|------|-------|
| Members | 10 (M001–M010) |
| Weekends | 8 |
| Lessons per weekend | 6 (Sat×3 + Sun×3) |
| Total lessons | 48 |
| Exercise types | 5 (Yoga £12, Zumba £10, Box Fit £11, Aquacise £9.50, Body Blitz £10.50) |
| Pre-seeded reviews | 22 |

---

## Sample Console Output

### Main Menu
```
  ╔══════════════════════════════════════════════════════╗
  ║   FURZEFIELD LEISURE CENTRE — BOOKING SYSTEM  v1.0  ║
  ╚══════════════════════════════════════════════════════╝

  ┌─────────────────────────────────────┐
  │            MAIN MENU                │
  ├─────────────────────────────────────┤
  │  1. View Timetable                  │
  │  2. Book a Lesson                   │
  │  3. Change a Booking                │
  │  4. Cancel a Booking                │
  │  5. Attend Lesson & Leave Review    │
  │  6. View My Bookings                │
  │  7. View All Members                │
  │  8. Lesson Attendance Report        │
  │  9. Income Champion Report          │
  │  0. Exit                            │
  └─────────────────────────────────────┘
```

### Lesson Attendance Report (option 8)
```
════════════════════════════════════════════════════════════════════════════════
  LESSON ATTENDANCE & AVERAGE RATING REPORT
════════════════════════════════════════════════════════════════════════════════
ID       Exercise     Day        Time Slot       Week   Attendees   Avg Rating
────────────────────────────────────────────────────────────────────────────────
L1SAM    Yoga         Saturday   Morning         1      3           4.67
L1SAA    Zumba        Saturday   Afternoon       1      2           3.50
L1SUM    Aquacise     Sunday     Morning         1      2           4.50
L2SAE    Box Fit      Saturday   Evening         2      3           4.00
L2SUA    Body Blitz   Sunday     Afternoon       2      2           4.50
...
════════════════════════════════════════════════════════════════════════════════
```

### Income Champion Report (option 9)
```
════════════════════════════════════════════════════════════
  EXERCISE INCOME REPORT
════════════════════════════════════════════════════════════
  Yoga            £108.00 ★ CHAMPION
  Box Fit         £55.00
  Aquacise        £38.00
  Body Blitz      £42.00
  Zumba           £40.00
────────────────────────────────────────────────────────────
  Highest income exercise: Yoga  (£108.00)
════════════════════════════════════════════════════════════
```

### Error Handling Examples
```
  ✗ ERROR: Sorry, the lesson 'Yoga' on Saturday Morning (Week 1) is FULL.

  ✗ ERROR: Duplicate booking not allowed: Alice Thompson already has an
           active booking for lesson L1SAM.

  ✗ ERROR: Time conflict: M001 already has a booking at Saturday Morning
           in Week 1.
```

---

## JUnit Test Coverage (23 tests)

| # | Test | Covers |
|---|------|--------|
| 1 | Book lesson success | Happy path |
| 2 | Booking ID uniqueness | Unique IDs |
| 3 | Capacity enforcement | Max 4 |
| 4 | Available spaces count | Decrements |
| 5 | Duplicate booking prevention | Same member+lesson |
| 6 | Time conflict detected | Same slot |
| 7 | No conflict – different slots | Sat AM vs Sat PM |
| 8 | No conflict – different weeks | W1 vs W2 same slot |
| 9 | Change booking | Updates lesson + status |
| 10 | Change to full lesson fails | Capacity on new |
| 11 | Cancel booking | Status + slot freed |
| 12 | Cannot cancel twice | Idempotency guard |
| 13 | Attend lesson | Status + review stored |
| 14 | Average rating calculation | (4+2+3)/3 = 3.0 |
| 15 | Rating < 1 rejected | Input validation |
| 16 | Rating > 5 rejected | Input validation |
| 17 | Income report has champion | Report content |
| 18 | Lesson report has data | Report content |
| 19 | Non-attended not in income | Attendance gate |
| 20 | View timetable by day | Filter correctness |
| 21 | View timetable by exercise | Filter correctness |
| 22 | DataInitializer: 10+ members, 48+ lessons | Data requirements |
| 23 | DataInitializer: 20+ reviews | Data requirements |

---

## Assumptions Made

1. "Weeks" are numbered 1–8 and represent consecutive weekends (not calendar months)
2. A member can attend any number of lessons per weekend as long as no time slot conflicts
3. Income is counted per individual attendance (price × attendee count per lesson)
4. A booking must be ACTIVE (BOOKED or CHANGED) before it can be attended — cancelled bookings cannot be attended
5. Booking IDs are sequential strings (BK0001, BK0002…) and are never reused after cancellation
6. The system is self-contained: no database, file I/O, or network is needed
7. Reviews can only be submitted once per attended booking (review is tied to the booking, not resubmittable)
