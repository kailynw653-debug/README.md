# Inventory Management System

#### Video Demo: <PASTE YOUR YOUTUBE LINK HERE>

## Description:

This project is a Python-based Inventory Management System designed to help small businesses track and manage their inventory efficiently. The application provides a graphical user interface (GUI) built using Tkinter, allowing users to easily add, view, and delete inventory items without requiring technical expertise.

The system uses an SQLite database to store inventory data such as item name, quantity, and price. SQLite was chosen because it is lightweight, reliable, and does not require a separate server, making it ideal for small-scale applications.

The main functionality of the application includes:
- Adding new inventory items
- Viewing all stored inventory
- Deleting selected items
- Automatic database storage and retrieval

The program is structured using multiple functions, including a main() function that controls the GUI and execution flow. Additional functions such as add_item(), view_items(), and delete_item() handle specific tasks, ensuring the code is modular and easy to maintain.

## Files in This Project

- TermProject.py: Contains the full application code including GUI, database logic, and functions.
- requirements.txt: Lists the required Python libraries used in the project.
- README.md: Provides documentation and explanation of the project.

## Design Decisions

Tkinter was selected for the GUI because it is built into Python and allows for quick development of simple desktop applications. This makes it accessible and easy to deploy.

SQLite was chosen as the database because it is lightweight and does not require additional setup, which is beneficial for small businesses.

The program follows a modular design where each function handles a specific task. This improves readability, maintainability, and scalability. If the system grows, it can be expanded by adding new features such as editing items, search functionality, or barcode scanning.

## Future Improvements

- Add user authentication
- Implement search and filter features
- Add barcode scanning support
- Upgrade database to PostgreSQL for scalability
- Convert to a web-based application

## Conclusion

This project demonstrates the use of Python, GUI development, and database integration to solve a real-world problem. It highlights the importance of clean design, usability, and scalability in software development.
