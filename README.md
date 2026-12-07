# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 07-12-2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```
pip install django

django-admin startproject StudentProject

cd StudentProject

python manage.py startapp students
```
settings.py
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'students',
]
```
models.py
```

from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
```
views.py
```

from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

# Display student records
def home(request):
    students = Student.objects.all()
    return render(request, 'home.html', {'students': students})

# Add student
def add(request):
    if request.method == 'POST':
        name = request.POST['name']
        email = request.POST['email']

        Student.objects.create(name=name, email=email)

        return redirect('home')

    return redirect('home')

# Update student
def update(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.save()

        return redirect('home')

    return render(request, 'home.html', {
        'students': Student.objects.all(),
        'edit_student': student
    })

# Delete student
def delete(request, id):
    student = get_object_or_404(Student, id=id)
    student.delete()

    return redirect('home')
```
urls.py
```

from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]
```
home.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">
</head>

<body class="bg-light">

<div class="container mt-5">

    <h2 class="text-center text-primary mb-4">
        Student Management System
    </h2>

    <!-- Add / Update Form -->
    <div class="card p-4 shadow mb-4">

        {% if edit_student %}
            <h4>Update Student</h4>
            <form method="POST" action="{% url 'update' edit_student.id %}">
        {% else %}
            <h4>Add Student</h4>
            <form method="POST" action="{% url 'add' %}">
        {% endif %}

            {% csrf_token %}

            <div class="mb-3">
                <label class="form-label">Student Name</label>
                <input type="text" name="name"
                class="form-control"
                value="{{ edit_student.name|default:'' }}"
                placeholder="Enter student name" required>
            </div>

            <div class="mb-3">
                <label class="form-label">Email Address</label>
                <input type="email" name="email"
                class="form-control"
                value="{{ edit_student.email|default:'' }}"
                placeholder="Enter email address" required>
            </div>

            {% if edit_student %}
                <button type="submit" class="btn btn-success">
                    Update Student
                </button>
                <a href="{% url 'home' %}" class="btn btn-secondary">
                    Cancel
                </a>
            {% else %}
                <button type="submit" class="btn btn-primary">
                    Add Student
                </button>
            {% endif %}

        </form>
    </div>

    <!-- Student Records -->
    <div class="card p-4 shadow">

        <h4 class="mb-3">Student Records</h4>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover">

                <thead class="table-dark">
                    <tr>
                        <th>ID</th>
                        <th>Name</th>
                        <th>Email</th>
                        <th>Actions</th>
                    </tr>
                </thead>

                <tbody>
                    {% for student in students %}
                    <tr>
                        <td>{{ student.id }}</td>
                        <td>{{ student.name }}</td>
                        <td>{{ student.email }}</td>

                        <td>
                            <a href="{% url 'update' student.id %}"
                            class="btn btn-warning btn-sm">
                                Edit
                            </a>

                            <form method="POST"
                            action="{% url 'delete' student.id %}"
                            class="d-inline">
                                {% csrf_token %}
                                <button type="submit"
                                class="btn btn-danger btn-sm"
                                onclick="return confirm('Delete this student?')">
                                    Delete
                                </button>
                            </form>
                        </td>
                    </tr>

                    {% empty %}
                    <tr>
                        <td colspan="4" class="text-center">
                            No student records found.
                        </td>
                    </tr>
                    {% endfor %}
                </tbody>

            </table>
        </div>

    </div>

</div>

</body>
</html>
```
python manage.py makemigrations

python manage.py migrate

python manage.py runserver
## OUTPUT

<img width="966" height="685" alt="image" src="https://github.com/user-attachments/assets/c13f9cae-cdf2-442e-80ce-dc0107628b98" />


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


