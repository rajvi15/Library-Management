Library Management System
A simple, console-based Java application designed to manage library records. This system allows users to perform basic CRUD (Create, Read, Update, Delete) operations on book records and ensures data persistence using file handling.

📌 Features

Add Books: Input book details including ID, Title, Author, and Year.


Search Books: Find specific books using their unique Book ID.


Update Records: Modify the Title, Author, or Year of existing books.


Delete Books: Remove books from the system using their ID.

View All: Display a list of all books currently stored in the library.

Data Persistence: All data is automatically saved to and loaded from a text file (books.txt), ensuring records remain available after the program exits.

🛠️ Tech Stack
Language: Java (Core)

Concepts: Object-Oriented Programming (OOP), File I/O, Exception Handling, Collections Framework (ArrayList).

📂 Project Structure
LibraryManagementSystem.java: The entry point of the application. Handles the main menu and user input via the console.

Library.java: Acts as the controller. It manages the list of books and handles business logic (adding, searching, updating, deleting) and file operations (loading/saving).

Book.java: The model class representing a book entity with attributes (id, title, author, year) and serialization logic.

books.txt: The database file where book records are stored in a pipe-separated format (ID|Title|Author|Year).
