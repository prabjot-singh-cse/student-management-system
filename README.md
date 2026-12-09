# Student Management System

A simple command-line Student Management System built with Python. It allows users to manage student records and stores the data in a CSV file.

## Features

- **Add Student:** Enter a registration number, name, age, course, and place.
- **View Students:** Display the student records stored in the CSV file.
- **Search Student:** Find a student using their registration number.
- **Update Student:** Update a student's name, age, and course using their registration number.
- **Delete Student:** Delete a student record using its registration number.
- **CSV Storage:** Store student records in `data.csv`.

## Technologies Used

- Python
- CSV module
- Object-Oriented Programming (OOP)

## Project Structure

```text
Student-Management-System/
├── mainly.py
├── student.py
├── data.csv          # Created when student records are added
└── README.md
```

## How to Run

1. Make sure Python 3 is installed.
2. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

3. Open the project folder:

   ```bash
   cd Student-Management-System
   ```

4. Run the program:

   ```bash
   python mainly.py
   ```

5. Follow the menu displayed in the terminal.

## Menu Options

```text
1. Add Student
2. View Students
3. Search Student
4. Update Student
5. Delete Student
6. Exit
```

## Data Storage

Student records are stored locally in `data.csv`. Each record contains a registration number, name, age, course, and place.

## Project Purpose

This project demonstrates basic Python programming concepts, including functions, classes and objects, file handling, CSV operations, and menu-driven program design.

---

Developed as a Python academic project.
