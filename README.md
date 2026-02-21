# Python Projects

A collection of Python projects covering data analysis, object-oriented programming, GUI applications, data visualization, file handling, and more.

> Feel free to share any inputs or perspectives — the more angles one can reconcile, the sounder the understanding.

---

## Table of Contents

1. [EASY DME – Lower-Back Assessment Tool](#1-easy-dme--lower-back-assessment-tool)
2. [Text Message Abbreviations Translator](#2-text-message-abbreviations-translator)
3. [1970–1982 Manufactured Cars – Data Insights](#3-19701982-manufactured-cars--data-insights)
4. [OOP Practice – Vehicle Models](#4-oop-practice--vehicle-models)
5. [Student Records Management App](#5-student-records-management-app)
6. [File Handling Practice](#6-file-handling-practice)
7. [Monthly Temperature Graph – Data Visualization](#7-monthly-temperature-graph--data-visualization)
8. [Traffic Light – State Machines Practice](#8-traffic-light--state-machines-practice)

---

## Projects

### 1. EASY DME – Lower-Back Assessment Tool

**File:** `EASY DME.py`

A self-diagnostic CLI tool that helps users make an informed decision about Durable Medical Equipment (DME) and health support products (e.g., back braces, knee braces) without requiring an initial visit to a certified provider.

**How it works:**
- Presents the user with a series of scored questions covering age, gender, known spinal deformities, degenerative diseases, pain sensations, BMI, and more.
- Each answer carries a weighted score (1 = light, 2 = moderate, 3 = mod-to-severe, 4 = severe) across 11 questions (max score: 39).
- A total score ≤ 19 indicates a *slightly-increased risk* disposition; ≥ 20 indicates a *highly-increased risk* disposition.
- Recommends an appropriate DME product based on the final score.

**Key concepts:** Conditional logic, dictionaries, scoring algorithms, user input validation, `sys` module.

---

### 2. Text Message Abbreviations Translator

**File:** `TEXT MESSAGE ABBREVIATIONS TRANSLATOR.py`

A CLI program that takes a text message as input and translates any recognized text acronyms/abbreviations into their full English equivalents — making the message readable for anyone unfamiliar with modern texting shorthand.

**Example:**
```
Input:  "so funny LOL ROTFL"
Output: "SO FUNNY LAUGHING OUT LOUD ROLLING ON THE FLOOR LAUGHING"
```

**How it works:**
- Reads a reference file (`3000 Popular Text Acronyms in English.txt`) containing ~3,000 abbreviations and their translations.
- Parses the file into a dictionary (abbreviation → meaning) using Python's `partition()` method on tab-delimited content.
- Splits the user's message into tokens, looks up each token in the dictionary, and replaces any matches with the full translation.
- Displays the number of acronyms found and the fully translated message.

**Key concepts:** File I/O, dictionaries, string manipulation (`partition`, `split`, `upper`, `replace`), list comprehension.

---

### 3. 1970–1982 Manufactured Cars – Data Insights

**File/Folder:** `Manufactured 1970-1982 Cars insights -pandas & visualization`

A data analysis script that derives insights from a CSV dataset of cars manufactured between 1970 and 1982, using **pandas** for data manipulation and **matplotlib** for visualization.

**Insights extracted:**
1. Shape of the dataset.
2. Names of Japanese cars with V6 engines.
3. Cars with missing horsepower data.
4. Count of cars with mpg ≥ 20.
5. Name of the most fuel-efficient car (highest mpg).
6. Maximum, minimum, and average car weights.
7. Dataset shape after dropping rows with missing values.
8. Two-subplot scatter plot: *mpg vs. weight* and *mpg vs. displacement*.

**Dependencies:** `pandas`, `matplotlib`

**Key concepts:** DataFrame operations, boolean indexing, `dropna`, subplots, scatter plots.

---

### 4. OOP Practice – Vehicle Models

**File/Folder:** `OOP practice - vehicle models`

A demonstration of core Object-Oriented Programming (OOP) principles in Python through a hierarchy of vehicle classes.

**Class hierarchy:**
- `Vehicle` – base class with `make`, `model`, `year`; supports `<` comparison by year.
- `Car(Vehicle)` – adds `num_doors`; overrides `get_info()`.
- `Motorcycle(Vehicle)` – adds `bike_type`; overrides `get_info()`.
- `Truck(Vehicle)` – adds `capacity`; overrides `get_info()` and `<` (compares by capacity).
- `PickupTruck(Car, Truck)` – multiple inheritance; adds `has_cover`; merges `Car` and `Truck` info.

Each class implements a `honk()` method and an overridden `get_info()` method.

**Key concepts:** Inheritance, multiple inheritance, method overriding, `super()`, dunder methods (`__lt__`).

---

### 5. Student Records Management App

**File/Folder:** `Student Records Management App`

A desktop GUI application for managing student records, built with **tkinter** for the interface and **SQLite** for persistent storage.

**Features:**
| Action | Description |
|---|---|
| Add Student | Inserts a new record (PantherID, Name, Email) into the database |
| List Students | Displays all student records with a timestamp |
| Search Record | Looks up a student by PantherID |
| Update Record | Updates Name and Email for a given PantherID |
| Delete Record | Removes a student record by PantherID |
| Export Record | Exports all records to a `students.csv` file |

**Dependencies:** `tkinter` (standard library), `sqlite3` (standard library), `csv` (standard library), `datetime` (standard library)

**Key concepts:** GUI programming with tkinter, SQLite CRUD operations, event-driven programming, CSV export.

---

### 6. File Handling Practice

**File/Folder:** `file handling practice`

A CLI menu-driven application that demonstrates core file-handling operations in Python, including error handling throughout.

**Menu options:**
1. Create a new text file
2. Read text file content
3. Append text to an existing file
4. Search for text within a file
5. Export text file content to a CSV file
6. Exit

**Key concepts:** File I/O (`open`, `read`, `write`, `append` modes), `csv` module, exception handling (`try`/`except`), menu-driven loops.

---

### 7. Monthly Temperature Graph – Data Visualization

**File/Folder:** `monthly temperature graph - data visualization`

A data visualization script that reads monthly high and low temperature data for Atlanta from a CSV file and renders a line chart using **matplotlib**.

**Chart features:**
- Dual line plot: monthly high temperatures (blue dashed) and low temperatures (green dotted).
- Annotated peak with an arrow pointing to the highest temperature of the year.
- Legend, axis labels, and title.

**Dependencies:** `matplotlib`, `pandas`

**Key concepts:** `pandas` CSV ingestion, `matplotlib` line plots, annotations, legends, subsets of a DataFrame.

---

### 8. Traffic Light – State Machines Practice

**File/Folder:** `traffic light - state machines practice`

A graphical simulation of a traffic light implemented as a **finite state machine** using Python's `turtle` module.

**States:**
| State | Color | Transition |
|---|---|---|
| 0 | Green | → Orange after 1 second |
| 1 | Orange | → Red after 1 second |
| 2 | Red | → Green after 1 second |

**How it works:**
- Draws a housing for the traffic light using the `turtle` graphics library.
- A timer-based event (`wn.ontimer`) drives automatic state transitions every second.
- The turtle shape visually cycles through green → orange → red → green.

**Key concepts:** State machines, `turtle` graphics, event-driven programming, `ontimer`, global state.

---

## Getting Started

### Prerequisites

- Python 3.x
- Install third-party dependencies as needed:

```bash
pip install pandas matplotlib
```

> `tkinter`, `sqlite3`, `csv`, `turtle`, and other modules used in these projects are part of the Python standard library and require no separate installation.

### Running a Project

Navigate to the project folder (or file) and run it with Python:

```bash
python "EASY DME.py"
python "TEXT MESSAGE ABBREVIATIONS TRANSLATOR.py"
python "Manufactured 1970-1982 Cars insights -pandas & visualization"
python "OOP practice - vehicle models"
python "Student Records Management App"
python "file handling practice"
python "monthly temperature graph - data visualization"
python "traffic light - state machines practice"
```

---

## Author

**Darling Ngoh**

---

*Contributions, suggestions, and perspectives are always welcome!*

