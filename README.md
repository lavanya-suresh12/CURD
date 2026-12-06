# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 07/11/2026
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
math.html

<html>
<head>
    <title>samplepage</title>
</head>
<body>

    <h2>Churn Rate</h2>

    <form method="POST">
        {% csrf_token %}

        <label>Customers Lost:</label>
        <input type="number" name="lost" value="{{l}}"><br><br>

        <label>Initial Customer:</label>
        <input type="number" name="initial" value="{{i}}"><br><br>

        <input type="submit" value="Calculate"><br><br>

        <label>Churn Rate:</label>
        <input type="text" value="{{churnrate}}" readonly>
    </form>
</body>
</html>
```

```
views.py

from django.shortcuts import render

def churn_rate(request):
    l = float(request.POST.get('lost', 0))
    i = float(request.POST.get('initial', 0))

    churnrate = (l/i)*100 if request.method == 'POST' and i != 0 else 0

    print("Customerslost =", l)
    print("InitialCustomers =", i)
    print("ChurnRate =", churnrate)

    return render(
        request,
        'math.html',
        {'l': l, 'i': i, 'churnrate': churnrate}
    )
```

```
urls.py

from django.contrib import admin
from django.urls import path
from myapp import views

urlpatterns = [
    path('', views.churn_rate, name='churn_rate'),
]
```


## OUTPUT

![alt text](<Screenshot 2026-12-07 012825.png>)

![alt text](<Screenshot 2026-12-07 012512.png>)

![alt text](<Screenshot 2026-12-07 012639.png>)

![alt text](<Screenshot 2026-12-07 012653.png>)
## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


