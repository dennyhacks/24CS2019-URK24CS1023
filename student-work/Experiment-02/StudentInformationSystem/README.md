# Student Information System (Flask)

Experiment 2 – Development of a Python Flask Web Application with Git and GitHub.

## Features
- View the list of students (Name, Regno, CGPA)
- Add a student using the form
- Delete a student

## Project structure
```
StudentInformationSystem/
├── app.py
├── requirements.txt
└── templates/
    └── index.html
```

## Run
```bash
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000 in a browser.

## Git commands used
```bash
git add .
git commit -m "Initial commit - Flask Student Management"
git branch -M main
git remote add origin https://github.com/dennyhacks/24CS2019-URK24CS1023.git
git push -u origin main
```
