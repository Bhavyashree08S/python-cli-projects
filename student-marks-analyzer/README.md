# Student Marks Analyzer

A simple Python command-line project that analyzes student marks and provides useful statistics such as student averages, subject-wise averages, and the class topper.

This project demonstrates the use of Python dictionaries, loops, and basic data analysis logic.

## Features

- Accepts marks for multiple students
- Stores data using a Python dictionary
- Calculates **average marks for each student**
- Identifies the **top scoring student (Topper)**
- Computes **subject-wise averages**
- Works completely in the **command line interface**

## Technologies Used

- Python
- Basic Data Structures (Dictionary, Lists)

## How the Program Works

1. The program asks for the **number of students**.
2. For each student, the user enters:
   - Student name
   - Marks for three subjects (Math, Science, English).
3. The program then:
   - Calculates the **average score for each student**
   - Finds the **topper based on total marks**
   - Calculates **average marks for each subject**

## Example Input


Enter number of students: 2
Enter Student name: Alice
Enter the Scores separated by space: 80 85 90

Enter Student name: Bob
Enter the Scores separated by space: 75 70 88


## Example Output


Alice: Average: 85.0
Bob: Average: 77.7

Topper: Alice with 255 marks

Subject-wise averages:
Math: 77.5
Science: 77.5
English: 89.0


## Project Structure


student-marks-analyzer

│

├── student_marks_analyzer.ipynb

└── student_marks_analyzer.py


## Author

Bhavyashree
