# Student Record Management System (Java)

This project is a **console-based Student Record Management System** implemented in Java.  
It demonstrates the use of **Object-Oriented Programming (OOP)** concepts like **inheritance, constructors, methods, arrays/collections, and conditional logic**.

The program allows the user to:
- Add student records (roll number, name, course, marks).
- Automatically calculate grade based on marks.
- Display all stored student records.
- Exit the application.

---

##  Features
1. **Class-based design**
   - `Person` (parent class) → has `name`.
   - `Student` (child class) → inherits from `Person`, and has fields like `rollNo`, `course`, `marks`, and `grade`.

2. **Constructors**
   - Default constructor.
   - Parameterized constructor.

3. **Methods**
   - `inputDetails()` → Takes user input.
   - `displayDetails()` → Prints student details.
   - `calculateGrade()` → Calculates grade (A, B, C, D) based on marks.

4. **Menu-driven interface**
   - Add Student
   - Display All Students
   - Exit

---

## Grade Calculation
- Marks `90 and above` → **Grade A**
- Marks `75–89` → **Grade B**
- Marks `50–74` → **Grade C**
- Marks `< 50` → **Grade D**

---
## OUTPUT

===== Student Record Menu =====

Add Student

Display All Students

Exit
Enter your choice: 1
Enter Roll No: 101
Enter Name: Rahul
Enter Course: B.Tech
Enter Marks: 87.0

===== Student Record Menu =====

Add Student

Display All Students

Exit
Enter your choice: 2

Roll No: 101
Name: Rahul
Course: B.Tech
Marks: 87.0
Grade: B

===== Student Record Menu =====

Add Student

Display All Students

Exit
Enter your choice: 3
Exiting the application. Goodbye!


---

##  How to Run the Program
1. Save the code in a file named `StudentRecordSystem.java`.
2. Open terminal/command prompt and navigate to the folder containing the file.
3. Compile the code:
   ```bash
   javac StudentRecordSystem.java


Run the program:

java StudentRecordSystem


