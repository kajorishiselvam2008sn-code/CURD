# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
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


<!DOCTYPE html>
<html>
<head>
    <title>Student Management</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">
</head>

<body class="bg-light">

<div class="container mt-5">

    <h1 class="text-center text-primary mb-4">
        Student Management System
    </h1>

    <!-- Add Student Form -->
    <div class="card p-4 mb-4">
        <h3>Add Student</h3>

        <form method="POST" action="{% url 'add' %}">
            {% csrf_token %}

            <input type="text" name="name"
                   class="form-control mb-3"
                   placeholder="Enter Student Name" required>

            <input type="email" name="email"
                   class="form-control mb-3"
                   placeholder="Enter Student Email" required>

            <button type="submit" class="btn btn-success">
                Add Student
            </button>
        </form>
    </div>

    <!-- Display Student Records -->
    <div class="card p-4">
        <h3>Student Records</h3>

        <div class="table-responsive">
            <table class="table table-bordered table-striped mt-3">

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
                                Update
                            </a>

                            <form method="POST"
                                  action="{% url 'delete' student.id %}"
                                  style="display:inline;">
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

<footer class="bg-dark text-white text-center p-3 mt-5">
    Student Management System | © 2026
</footer>

</body>
</html>


## OUTPUT

<img width="736" height="540" alt="Screenshot 2026-12-12 005042" src="https://github.com/user-attachments/assets/dda7c021-306a-415d-b8b4-cc62d1526227" />


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


