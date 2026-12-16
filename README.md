# CodeAlpha Cloud Computing Internship

## Task 1: Data Redundancy Removal System

### Project Description
The Data Redundancy Removal System is a Python-based application designed to identify duplicate data, validate new records and prevent redundant information from being stored in a database.

The system checks new customer information against existing records and stores only valid and unique data.

### Features
- Add new customer records.
- Validate customer names, email addresses and phone numbers.
- Detect duplicate email addresses.
- Detect duplicate phone numbers.
- Identify similar names with different contact details.
- Classify records as redundant, unique or possible false positives.
- Prevent duplicate records from being inserted.
- Display all saved customer records.

### Technologies Used
- Python
- SQLite
- Regular Expressions
- SequenceMatcher
- SQL
- Visual Studio Code

### Python Libraries
- `sqlite3` – Database management.
- `re` – Data validation.
- `difflib` – Similarity checking.

### How to Run
1. Install Python on your computer.
2. Open Visual Studio Code.
3. Create a file named `data_redundancy.py`.
4. Copy and paste the Python source code.
5. Open the terminal.
6. Run the command:

   `python data_redundancy.py`

7. Select an option from the menu.
8. Add customer details and test the duplicate detection system.

### Sample Operations
1. Add unique customer data.
2. Try adding the same customer again.
3. Enter a similar name with different contact information.
4. View all saved customer records.

### Database
The project uses SQLite to store customer information in a database file named `customer_database.db`.

### Learning Outcomes
- Understanding database management.
- Learning data validation techniques.
- Identifying redundant data.
- Understanding false positive detection.
- Practising Python programming.
- Learning SQL queries and database operations.

### Future Improvements
- Connect the application to a hosted cloud database.
- Create a web-based interface.
- Add user authentication.
- Implement cloud data backup.
- Improve duplicate detection using advanced matching techniques.

### Internship Details
**Organization:** CodeAlpha  
**Internship Domain:** Cloud Computing  
**Project:** Data Redundancy Removal System  
**Task:** Task 1

### Note
This version is a local prototype using SQLite. Cloud database integration and deployment are future implementation steps. The project is developed for educational purposes.
