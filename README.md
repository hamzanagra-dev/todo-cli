# CLI To-Do List Manager

A robust, user-friendly command-line interface (CLI) application for managing your daily tasks, built with Python and SQLite.

## Description

This application allows you to create, view, update, delete, and search for tasks directly from your terminal. It's designed to be fast, efficient, and easy to use, with a colorful and intuitive interface.

### How It Works & System Design

The application is built on a clean, three-tier architecture that separates different aspects of the program for maintainability and scalability.

*   **Project Structure:**
    *   `main.py` (**Presentation Layer**): This is the user-facing part of the app. It handles displaying menus, capturing user input, and orchestrating the overall flow. It does not contain any core task-management logic itself.
    *   `tasks.py` (**Business Logic Layer**): This file contains the "brains" of the application. It defines what a task is and implements all the core logic for adding, updating, deleting, and searching for tasks.
    *   `storage.py` (**Data Access Layer**): This module is the sole intermediary between the application and the database. It abstracts all database operations (Create, Read, Update, Delete) so that the rest of the app doesn't need to know how or where the data is stored.

*   **Data Storage & Fetching:**
    *   The application uses an **SQLite database** (`tasks.db`) for persistent data storage. This is a lightweight, serverless, file-based database that is perfect for small to medium-sized applications.
    *   On startup, the app loads all tasks from the database into memory.
    *   Every change (add, update, delete) is immediately written to the database, ensuring data is always saved and consistent. This eliminates the need for a "save on exit" feature and prevents data loss.

*   **User Experience (UX) Improvements:**
    *   The `colorama` library is used to provide a rich, color-coded terminal interface, which makes menus, success messages, and errors much easier to read.
    *   When performing actions like updating or deleting a task, the application first displays a summarized list of all tasks, making it easy for the user to identify the correct task ID without having to go back to the main list.

### Technologies Used

*   **Python 3:** The core programming language.
*   **SQLite 3:** For robust and persistent data storage (via the built-in `sqlite3` module).
*   **Colorama:** A third-party library for cross-platform colored terminal text.

## How to Run the App

1.  Navigate to the project directory in your terminal:
    ```bash
    cd /path/to/your/project/todo-cli
    ```

2.  Run the main script using Python 3:
    ```bash
    python3 main.py
    ```

## Features

### Basic Features

*   **Add Task:** Create a new task with a title, description, priority, and due date.
*   **List Tasks:** View all tasks in a detailed, easy-to-read format.
*   **Filter Tasks:** Display only "Pending" or "Completed" tasks.
*   **Update Task:** Modify the details of an existing task.
*   **Toggle Status:** Mark a task as complete or incomplete.
*   **Delete Task:** Remove a task from the list.

### Bonus Features

*   **Keyword Search:** Search for tasks by a keyword present in the title or description.
*   **Persistent Database Storage:** All tasks are saved in an SQLite database, so your data is safe even after closing the app.
*   **User-Friendly Interface:** A colorful and interactive CLI with clear prompts and menus.
*   **Robust Architecture:** A clean separation of concerns makes the code easy to maintain and extend.

## How Gemini Code Assist Was Used in Building This App

Gemini Code Assist served as a world-class AI pair programmer throughout the development of this project, significantly accelerating the process and improving code quality.

*   **Initial Scaffolding & Refactoring:** Gemini helped evolve the project from a single-file script into a modular three-tier application. It suggested the separation of concerns into `main.py`, `tasks.py`, and `storage.py`, providing the initial code structure for each.

*   **Database Migration:** Gemini was instrumental in migrating the data storage mechanism from a simple JSON file to a more robust SQLite database. It generated the complete `storage.py` module, including the database initialization schema and all the necessary CRUD (Create, Read, Update, Delete) functions.

*   **Bug Fixing & Debugging:** When errors like `ModuleNotFoundError` and `sqlite3.OperationalError` occurred, Gemini analyzed the traceback and provided precise, actionable solutions, explaining the root cause of each issue.

*   **Feature Implementation:** Gemini provided the logic and code for implementing new features, such as the keyword search functionality and the UX improvement of showing a task summary before modification actions.

*   **Code Quality and Documentation:** It assisted in refactoring code for better readability and maintainability, such as extracting the main `if/elif` block into its own function. It also generated clear, layman-friendly comments and this `README.md` file to thoroughly document the project.