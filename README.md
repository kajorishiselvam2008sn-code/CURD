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
    <title>Student Management System</title>
</head>
<body>

<h1>STUDENT MANAGEMENT SYSTEM</h1>

<a href="{% url 'add' %}">Add New Student</a>

<br><br>

<table border="1" cellpadding="8">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Email</th>
        <th>Phone</th>
        <th>DOB</th>
        <th>Gender</th>
        <th>Department</th>
        <th>Course</th>
        <th>Year</th>
        <th>Semester</th>
        <th>Address</th>
        <th>City</th>
        <th>State</th>
        <th>Pincode</th>
        <th>Admission Date</th>
        <th>Actions</th>
    </tr>

    {% for s in students %}
    <tr>
        <td>{{ s.id }}</td>
        <td>{{ s.name }}</td>
        <td>{{ s.email }}</td>
        <td>{{ s.phone }}</td>
        <td>{{ s.dob }}</td>
        <td>{{ s.gender }}</td>
        <td>{{ s.department }}</td>
        <td>{{ s.course }}</td>
        <td>{{ s.year }}</td>
        <td>{{ s.semester }}</td>
        <td>{{ s.address }}</td>
        <td>{{ s.city }}</td>
        <td>{{ s.state }}</td>
        <td>{{ s.pincode }}</td>
        <td>{{ s.admission_date }}</td>
        <td>
            <a href="{% url 'update' s.id %}">Edit</a>

            <form method="POST" action="{% url 'delete' s.id %}">
                {% csrf_token %}
                <button type="submit"
                onclick="return confirm('Are you sure?')">
                    Delete
                </button>
            </form>
        </td>
    </tr>
    {% empty %}
    <tr>
        <td colspan="16">No student records found.</td>
    </tr>
    {% endfor %}

</table>

</body>
</html>

## OUTPUT

<img width="632" height="722" alt="Screenshot 2026-12-14 141229" src="https://github.com/user-attachments/assets/6c601aa9-0b82-44c0-849e-332ec05ff690" />
<img width="407" height="242" alt="Screenshot 2026-12-14 141245" src="https://github.com/user-attachments/assets/2985074a-5ba6-4eea-a45a-1bd517de676c" />




## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


