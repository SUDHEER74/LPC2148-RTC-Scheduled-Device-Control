# 📚 Library Management System Using C

## 📌 Overview

The Library Management System is a menu-driven application developed using **C Programming**.

The project uses a **Singly Linked List (SLL)** to maintain book records dynamically and **File Handling** to store book information permanently in a text file.

Users can add, display, search, edit, count and issue books through a menu-driven interface.

The system also prevents duplicate book records and loads previously saved records when the application starts.

---

## 🎯 Objective

The main objective of this project is to develop a simple and efficient Library Management System using C programming concepts.

The project combines:

- 📖 Book record management
- 🔗 Singly Linked List implementation
- 👉 Structure pointers
- 🧠 Dynamic memory allocation
- ⚙️ User-defined functions
- 💾 File handling
- 🧩 Modular programming
- 🛠️ Automated compilation using Makefile

---

## ⚙️ Key Features

| Feature | Description |
|---|---|
| ➕ Add Book | Adds new book records |
| 📋 Display Books | Displays all available book records |
| 🔢 Count Books | Counts available copies of a specific book |
| ✏️ Edit Book | Updates book information |
| 📤 Issue Book | Issues a book and decreases its available count |
| 🔍 Search by Title | Finds books using the book title |
| 👤 Search by Author | Finds books using the author name |
| 💾 Save Records | Saves book information in a text file |
| 🔄 Load Records | Loads previously saved records |
| 🛡️ Duplicate Check | Prevents duplicate title-author records |

---

## 🧰 Technologies Used

- 💻 C Programming
- 🔗 Singly Linked List
- 🏗️ Structures and Pointers
- 🧠 Dynamic Memory Allocation
- 📂 File Handling
- 🛠️ GCC Compiler
- ⚙️ Makefile
- 🐧 Linux Terminal
- 🐙 Git and GitHub

---

## 🧠 System Architecture

The application uses a Singly Linked List as its primary data structure.

### Input

- Book Name
- Author Name
- Number of Pages
- Available Book Count
- Menu Selection

### Processing

- Create and allocate book nodes
- Insert new records into the linked list
- Search and compare book records
- Update book information
- Issue books and update available count
- Save and load records using file handling

### Output

- 📋 Book information
- 🔢 Available book count
- 🔍 Search results
- ✏️ Updated records
- 💾 File storage confirmation

### Overall Working Flow

```text
       User Input
           ↓
      Main Menu
           ↓
    Select Operation
           ↓
   Library Operations
           ↓
    Singly Linked List
           ↓
    Display / Update
           ↓
      File Handling
           ↓
       books.txt
```

---

## 🔗 Singly Linked List Implementation

Each book is maintained as a node in a Singly Linked List.

### Book Structure

```c
struct Book
{
    char name[50];
    char author[50];
    int pages;
    int count;
    struct Book *next;
};
```

### Node Representation

```text
 HEAD
  |
  v
+------------------+      +------------------+
| Book 1           |      | Book 2           |
| Name             |      | Name             |
| Author           |      | Author           |
| Pages            |      | Pages            |
| Count            |      | Count            |
| Next ------------+----->| Next = NULL      |
+------------------+      +------------------+
```

Each node stores book information and a pointer to the next node.

### Memory Management

- `malloc()` dynamically allocates memory for a new book node.
- `free()` releases memory when required.
- `free_list()` releases all allocated nodes before program termination.

---

## 📋 Menu System

### Main Menu

```text
========== LIBRARY MANAGEMENT ==========

A. Add Book
L. List Books
C. Count Specific Book
E. Edit Book Information
T. Take Book
F. Find Book
S. Save Book Information
Q. Quit

Enter Your Choice:
```

### ➕ Add Book

The user enters the book name, author, number of pages and available count.

The system creates a new node and inserts it into the linked list.

### 📋 Display Books

Displays all book records stored in the linked list.

### 🔢 Count Specific Book

Searches for a book using its title and author and displays its available count.

### ✏️ Edit Book Information

Allows the user to update the selected book information.

### 📤 Issue Book

Searches for the requested book and decreases the available count when copies are available.

### 🔍 Find Book

Provides two search operations:

- Find by Title
- Find by Author

---

## 💾 File Handling

The project uses a text file named `books.txt` for permanent storage.

### Save Operation

The `save_books()` function:

1. Opens `books.txt` in write mode.
2. Traverses the linked list.
3. Writes book information using `fprintf()`.
4. Closes the file using `fclose()`.

### Load Operation

The `load_books()` function:

1. Opens `books.txt` in read mode.
2. Reads previously saved records.
3. Creates linked-list nodes dynamically.
4. Restores book information.
5. Closes the file.

### 📄 Text File Format

```text
========== LIBRARY BOOKS ==========

Book Name: C Programming
Author: Dennis Ritchie
Pages: 300
Available Count: 5
```

The file uses a readable text format instead of binary storage.

### 🔄 File Handling Flow

```text
       books.txt
           |
           v
       Load Data
           |
           v
    Create Linked List
           |
           v
    Perform Operations
           |
           v
       Save Data
           |
           v
       books.txt
```

---

## 🖥️ Sample Program Outputs

### ➕ Adding a Book

```text
Enter Your Choice: A

Enter Book Name: C Programming
Enter Author Name: Dennis Ritchie
Enter Number of Pages: 300
Enter Available Count: 5

Book added successfully!
```

### 📋 Displaying Books

```text
Enter Your Choice: L

Book Name: C Programming
Author: Dennis Ritchie
Pages: 300
Available Count: 5
```

### 🛡️ Duplicate Book Prevention

```text
Enter Your Choice: A

Book already exists!
```

### 📤 Issuing a Book

```text
Enter Your Choice: T

Book issued successfully!
```

### 🔢 Counting Available Books

```text
Enter Your Choice: C

Available Books: 4
```

### 💾 Saving Book Information

```text
Enter Your Choice: S

Books saved successfully!
```

### 🔄 Loading Previous Records

```text
Books loaded successfully!
```

*Note: These are illustrative expected outputs, not captured test results.*

---

## 🧪 Testing

| Test Case | Expected Result |
|---|---|
| Add a new book | Book added successfully |
| Add duplicate book | Duplicate record rejected |
| Display books | All records displayed |
| Count a specific book | Available count displayed |
| Search by title | Matching book displayed |
| Search by author | Matching books displayed |
| Issue available book | Available count decreases |
| Issue unavailable book | Not available message |
| Edit book information | Information updated |
| Save book records | Records saved in text file |
| Restart application | Previous records loaded |
| Search nonexistent book | Book not found message |

---

## 🧩 Software Modules

| Module | Responsibility |
|---|---|
| `main.c` | Main function and menu handling |
| `library.c` | Book management operations |
| `file.c` | Saving and loading book records |
| `library.h` | Book structure and function declarations |
| `Makefile` | Build and clean instructions |

---

## 📁 Project Structure

```text
Library-Management-System/
|
|-- main.c
|-- library.c
|-- file.c
|-- library.h
|-- Makefile
|-- README.md
|-- books.txt
```

---

## ⚙️ Compilation and Execution

### 🛠️ Compile the Project

```bash
make
```

### ▶️ Execute the Application

```bash
./library
```

### 🧹 Clean Generated Executable

```bash
make clean
```

---

## 🔄 Working Principle

1. The application starts by initializing the linked-list head pointer.
2. Previous book records are loaded from `books.txt`.
3. The main menu is displayed.
4. The user selects an operation.
5. The selected library function performs the requested operation.
6. Book information is maintained using the Singly Linked List.
7. The user can save the updated records.
8. On quitting, records are saved and allocated memory is released.

---

## 🧪 Concepts Demonstrated

| Concept | Implementation |
|---|---|
| Structures | Book record representation |
| Pointers | Linked-list node connections |
| Singly Linked List | Dynamic book record management |
| `malloc()` | Dynamic node allocation |
| `free()` | Memory deallocation |
| Functions | Separate library operations |
| `strcmp()` | String comparison |
| `fopen()` | File opening |
| `fprintf()` | Writing book records |
| `fgets()` | Reading file records |
| `fclose()` | Closing files |

---

## 🚀 Future Improvements

The project can be extended with:

- 🗑️ Delete book functionality
- 👥 Student/member management
- 📥 Book return functionality
- 📅 Issue and return date tracking
- 🔐 User login and authentication
- 🔍 Improved search functionality
- 📊 Book issue history
- ✅ Improved input validation

---

## 🎓 Learning Outcomes

This project provided practical experience with:

- C programming
- Structures and pointers
- Singly Linked List operations
- Dynamic memory allocation
- String handling
- File handling
- Modular programming
- Memory management
- Makefile and GCC
- Git and GitHub

---

## ⭐ Project Summary

The **Library Management System Using C** demonstrates how a menu-driven application can manage book records using a Singly Linked List and File Handling.

The project combines **C Programming, Structures, Pointers, Dynamic Memory Allocation, Linked Lists and File Operations** into a practical application.

---

## 👨‍💻 Author

**Sudheer Nandipati**

🎓 B.Tech – Electronics and Communication Engineering

💻 C Programming | Embedded Systems Enthusiast

🐙 GitHub: https://github.com/SUDHEER74

---

⭐ If you find this project useful, consider giving the repository a star!

**Thank you for visiting!** 😊
