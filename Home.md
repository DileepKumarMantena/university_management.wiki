# University Management System 

## Table of Contents

1. [University Management System (UMS) with Django](#university-management-system-ums-with-django)
2. [University Management System with Django (Student App)](#university-management-system-with-django-student-app)

---

## University Management System (UMS) with Django

### Overview

The University Management System (UMS) is a web application designed to streamline administrative tasks within a university environment. Built using Django, a high-level Python web framework, UMS offers comprehensive modules for managing students, courses, and faculty members.

### Project Structure

#### Directory Structure

```
university_management/
├── university_management/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── students/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── templates/
│   │   └── students/
│   │       └── ...
│   ├── static/
│   │   └── students/
│   │       └── ...
│   └── migrations/
├── courses/
│   └── ... (similar structure as students app)
├── faculty/
│   └── ... (similar structure as students app)
└── manage.py
```

### Features

- **Students Module**: Manages student information including personal details, courses enrolled, and academic performance.
- **Courses Module**: Handles course management, including course creation, scheduling, and enrollment.
- **Faculty Module**: Manages faculty details such as teaching assignments, research interests, and contact information.

### API Endpoints

#### Students API

- **List all students**: `GET /students/`
- **Retrieve a student**: `GET /students/<int:id>/`
- **Create a student**: `POST /students/`
- **Update a student**: `PUT/PATCH /students/<int:id>/`
- **Delete a student**: `DELETE /students/<int:id>/`

#### Courses API

- **List all courses**: `GET /courses/`
- **Retrieve a course**: `GET /courses/<int:id>/`
- **Create a course**: `POST /courses/`
- **Update a course**: `PUT/PATCH /courses/<int:id>/`
- **Delete a course**: `DELETE /courses/<int:id>/`

#### Faculty API

- **List all faculty members**: `GET /faculty/`
- **Retrieve a faculty member**: `GET /faculty/<int:id>/`
- **Create a faculty member**: `POST /faculty/`
- **Update a faculty member**: `PUT/PATCH /faculty/<int:id>/`
- **Delete a faculty member**: `DELETE /faculty/<int:id>/`

### Implementation Details

#### Models

- **Student**: Manages student details such as name, date of birth, and email.
- **Course**: Stores course information like course name, code, description, and credits.
- **Faculty**: Stores faculty information including name, department, and contact details.

#### Views and URLs

- Each module (students, courses, faculty) has dedicated views and URLs to handle CRUD operations.
- URLs are configured in `urls.py` files of respective apps and included in the main `urls.py` of the project.

#### Templates and Static Files

- HTML templates and static files (CSS, JS) are organized within each app’s directory to maintain separation of concerns.

### Integration and Deployment

- UMS is designed to be scalable and maintainable, following best practices of Django development.
- Deployment involves setting up a production server, configuring database connections, and serving static files.

### Conclusion

The University Management System built with Django provides a robust platform for universities to manage student, course, and faculty data efficiently. By leveraging Django’s powerful features, UMS ensures reliability, security, and ease of maintenance, making it an ideal solution for educational institutions.

---

## University Management System with Django (Student App)

### Overview

The University Management System is a web application built using Django, a high-level Python web framework. This system allows administrators to manage student records, including registration, listing, editing, and deleting students. It also includes user authentication and logout features.

### Features

1. **Student Registration**
   - A form allows administrators to register new students with details such as student ID, name, date of birth, gender, email, phone number, address, enrollment date, program, year of study, GPA, and optional profile picture.

2. **Student Listing**
   - Displays a table of all registered students with their basic information.
   - Provides options to edit or delete each student record.

3. **Student Editing**
   - Allows administrators to update student details using a form.
   - Validates and saves changes to the database upon submission.

4. **Student Deletion**
   - Confirms deletion of a student record upon user confirmation.

5. **User Authentication**
   - Allows administrators to log in to the system securely.
   - Prevents unauthorized access to student management features.

6. **User Logout**
   - Logs out the currently logged-in administrator.
   - Redirects to a confirmation page with the option to return to the home page or log in again.

### Implementation Details

#### Project Structure

- **Models** (`models.py`):
  - Defines the `Student` model with fields for student details.
  - Uses Django's built-in `User` model for authentication.

- **Views** (`views.py`):
  - Implements views for student registration, listing, editing, and deletion.
  - Manages user authentication and logout functionality.

- **Forms** (`forms.py`):
  - Contains forms for student registration and editing, validating input data.

- **Templates**:
  - **HTML Templates** (`templates/`):
    - `register_student.html`: Form for student registration.
    - `student_list.html`: Displays a table of student records with options to edit or delete.
    - `edit_student.html`: Form for editing student details.
    - `confirm_delete.html`: Confirmation page for deleting a student record.
    - `logout_success.html`: Confirmation page after user logout.
  - **CSS Styles** (`static/`):
    - Custom CSS for styling HTML templates.

#### Dependencies

- Python 3.x
- Django 3.x
- Bootstrap 4.x (for front-end styling)

#### Setup Instructions

1. **Clone the Repository**:
   ```bash
   git clone <repository_url>
   cd university_management_project
   ```

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Database Setup**:
   - Configure your database settings (`settings.py`).
   - Run migrations:
     ```bash
     python manage.py makemigrations
     python manage.py migrate
     ```

4. **Run the Development Server**:
   ```bash
   python manage.py runserver
   ```

5. **Access the Application**:
   - Open your web browser and go to `http://localhost:8000/`.
   - Log in with your administrator credentials to access student management features.

### Conclusion

The University Management System built with Django provides a robust platform for managing student records efficiently. With its intuitive user interface and comprehensive functionality, administrators can easily register, view, edit, and delete student information while ensuring secure user authentication and logout capabilities.

