# To-Do List App

A simple To-Do List web application built with Flask and MySQL. Users can add, mark as complete, and delete tasks.

## Tech Stack
- Python
- Flask
- MySQL (phpMyAdmin)
- HTML/CSS

## Features
- Add new tasks
- View all tasks
- Mark tasks as completed
- Delete tasks

## Setup Instructions

1. Clone the repository
```bash
git clone <your-repo-link>
```

2. Create a virtual environment and activate it
```bash
python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate # Mac/Linux
```

3. Install dependencies
```bash
pip install -r requirements.txt
```

4. Create a MySQL database named `todo_db` and a table named `tasks`:
```sql
CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending'
);
```

5. Update database credentials in `app.py` if needed

6. Run the app
```bash
python app.py
```

7. Open browser at `http://127.0.0.1:5000`