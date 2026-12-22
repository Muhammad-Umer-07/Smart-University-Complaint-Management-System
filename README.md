# Smart University Complaint Management System

Virtual University of Pakistan, CS619. This two-person student project supports complaint submission, status tracking, administrative review and department-level resolution. It uses Flask, SQLite, Jinja2 and Tailwind CSS. Priority and grouping follow explicit rules.

## Credits
Private source snapshot from magsidev/UniversityComplaintManagement at 55f0be9. The original application commit is credited to magsidev. Muhammad Umer’s documented responsibilities cover the front end and quality assurance. The other team member led backend design and database work.

## Local demonstration
Use synthetic records only. This teaching prototype is unsuitable for production or real complaints. The private copy omits the original database, personal academic documents and embedded credentials. Database inspection and Flask debug mode are disabled. The server listens on localhost.

In a fresh virtual environment install dependencies with `python -m pip install -r requirements.txt`. Set SUCS_DEMO_PASSWORD locally before first launch, then run `python app.py` and visit http://127.0.0.1:5001. Demo users student1, student2, admin1 and hod1 share the password set at initialisation. The login shortcuts select usernames only. Sessions reset at restart unless SUCS_SECRET_KEY is set.

## Tests
Run `python -m pytest -q`. The tests use a temporary database.
