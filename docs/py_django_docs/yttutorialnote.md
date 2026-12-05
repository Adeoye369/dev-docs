# Notes on Django from Youtube Tutorial

## Modifying the Admin Interface

Once you have created the superuser `py manage.py createsuperuser` logged in to the admin (user, password)
You can customize the admin interface.

in your new *employee app* with the following models:

```py title="employees/models.py"
from django.db import models

# Create your models here.
class Department(models.Model):
    name = models.CharField(max_length=40)
    location = models.CharField(max_length=40)

    def __str__(self):
        return f"{self.name} - {self.location}"

class Employee(models.Model):
    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)
    email = models.EmailField(unique=True)
    designation = models.CharField(max_length=50)
    salary = models.IntegerField()
    joining_date = models.DateField()
    is_active = models.BooleanField(default=True)
    department = models.ForeignKey(Department, on_delete=models.SET_NULL, blank=True, null=True)
    manager = models.ForeignKey("self", on_delete=models.SET_NULL, blank=True, null=True )

    def full_name(self):
        return f"{self.first_name} <-> {self.last_name}" 

    def __str__(self):
        return f"{self.first_name} {self.last_name}"
```

Modify the `admin.py` as follows:

```py title="employees/admin.py"
from django.contrib import admin
from .models import Employee, Department

class EmployeeAdmin(admin.ModelAdmin):
    list_display = ['full_name', 'email', 'salary', 'department','manager', 'is_active']
    list_editable = ['salary', 'is_active']

admin.site.register(Employee, EmployeeAdmin)
admin.site.register(Department)

```

![alt text](img/{9ABCF8C3-63DA-4F62-858C-9AE1ACD7F966}.png)


## Loading First Template

1. Make sure your all your apps '**employee**' and '**app_main**' are listed in the installed app

```py title="settings.py" hl_lines="5,6"
INSTALLED_APPS = [
   . . . .
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'employees',
    'app_main'
]

```

2. Next make sure you add '**templates**' as under the template `DIR`config list :

```py title="settings.py" hl_lines="4"
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': ["templates"],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

3. Create directory&html *templates/app_main/home.html*  and create *views.py* in *app_main*

write the following:

```py title="app_main/views.py"
from django.http import HttpRequest, HttpResponse
from employees.models import Employee
from django.shortcuts import render


def home(req: HttpRequest)->HttpResponse:
    context = {'employees': Employee.objects.all()}
    return render(req, 'main/home.html', context)
```

and in your *home.html*: 

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome</title>
</head>
<body>
    <h1>Welcome Home! Okairi</h1>
    <table>
        <thead>
            <tr>
                <th>Last Name</th> <th>First Name</th> <th>Email</th> <th>Is Active</th>
            </tr>
        </thead>
        <tbody>
            {% for e in employees %}
            <tr>
                <td>{{ e.last_name }}</td> <td>{{ e.first_name }}</td> 
                <td>{{ e.email }}</td> <td>{{ e.is_active }}</td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
    
</body>
</html>
```

### Collecting static files

In your `settings.py` add the followig lines:

```py
# for productionl django create 'staticfiles' folder to collect all statics
STATIC_ROOT = BASE_DIR/'staticfiles' 
```

Then run `py manage.py collectstatic` 

## Adding Action to the Table List
We will be use font awesome 4 for this. Search google & go to w3schools,
copy the `link` add it to head

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
```

Add extra html for actions
```html
                <td>
                    . . .
                </td>
                <td>
                    <div><a href="#"><i class="fa fa-eye"></i></a></div>
                    <div><a href="#"><i class="fa fa-edit"></i></a></div>
                    <div><a href="#"><i class="fa fa-trash"></i></a></div>
                </td>
            </tr>
```

![alt text](img/chrome_sb4l9smZJO.png)

### Adding Url Patterns needed

- First in your *app_main/urls.py* add the path to employee :

```py title="app_main/urls.py" hl_lines='2 8'
from django.contrib import admin
from django.urls import path, include
from . import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
    path('employees/', include('employees.urls'))
]
```

- Then add the `urls.py` in employees directory and add the needed Pattern,

```py title="employees/urls.py"
from django.urls import path
from . import views


urlpatterns = [
    # example: /employees/add
    path('add/', views.emp_add, name="emp_add"),

    # example: /employees/3
    path('<int:id>', views.emp_detail, name="emp_detail" ),

    # example: /employees/edit/3
    path('edit/<int:id>', views.emp_edit, name="emp_edit" ),

    # example: /employees/delete/3
    path('delete/<int:id>', views.emp_delete, name="emp_delete" )
]
```

- Add the equivalent functions in `views.py`

```py title="employees/views.py"
from django.http import HttpRequest, HttpResponse
from django.shortcuts import render

# Create your views here.

def emp_add(req: HttpRequest) -> HttpResponse:
    return render(req, 'employees/emp_add.html') 

def emp_detail(req: HttpRequest, id: int)->HttpResponse:
    return render(req, 'employees/emp_detail.html')

def emp_edit(req: HttpRequest, id: int)->HttpResponse:
    return render(req, 'employees/emp_edit.html')


# def emp_delete(req: HttpRequest, id: int)->HttpResponse:
#     return 
```

- Then make sure there is eqivalent html files in the *templates* directory

```html title="templates/employees/emp_add.html"
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="{% static 'main/css/style.css'%}">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
    <title>Add - Okairi</title>
</head>
<body>
   <div class='container'>
     <h1>Add Employee </h1>

   </div>
</body>
</html>
```

Create *emp_edit.html* and *emp_detail.html* as well

- Now lets make all the Icon clickable

 Go to *home.html* modify the icons:

 ```html
    <td>
        <div><a href="{% url 'emp_detail' e.id%}"><i class="fa fa-eye"></i></a></div>
        <div><a href="{% url 'emp_edit' e.id %}"><i class="fa fa-edit"></i></a></div>
        <div><a href="{% url 'emp_delete' e.id %}"><i class="fa fa-trash"></i></a></div>
    </td>
 ```

 stying modification

 ```css
 .container{
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
	gap: 20px;
	width: 90vw;
	margin: 0 auto;
}

.add-emp{
	align-self: flex-end;
	margin-right: 80px;
	font-size: 1.2rem;
	font-weight:700;
}

.add-emp button{
	background-color: hotpink;
	border-radius: 5px;
	padding: 10px;
}
 ```

 ### Making User detail Available

 in your *employees/views.py* mcdify `emp_detail` function:

 ```py titile="employees/views.py"
from django.shortcuts import get_object_or_404

 def emp_detail(req: HttpRequest, id: int)->HttpResponse:
    employee = get_object_or_404(Employee, id=id)
    context = {'employee': employee}
    return render(req, 'employees/emp_detail.html', context)
 ```

 Modify the emp_detail.html to reflect user detail

```html
   <div class='container'>
     <h1>{{employee.full_name }}Employee Detail</h1>

     <div class="container">
            <div> <h2>Salary : {{employee.salary}}</h2></div>
            <div> <h2> Department : {{employee.department}}</h2></div>
     </div>

   </div>
```

## Modifying the Database Model to Acommodate Image Upload

modify your employee model class:

```py title="employees/models.py" hl_lines="6"

class Employee(models.Model):
    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)
    email = models.EmailField(unique=True)
    image = models.ImageField(upload_to="employees_image", default='user_default.png')
    designation = models.CharField(max_length=50)
    . . . .
```

First install *Pillow* , `pip install Pillow`

Then run `py manage.py makemigrations` and `py manage.py migrate`

### Modify your *settings.py* and *app_main/urls.py*

```py title="settings.py"
# lets django understand that the media files will be in root 
MEDIA_URL = 'media/'
MEDIA_ROOT = BASE_DIR / 'media'
```

```py title="app_main/urls.py"
...
from django.conf import settings
from django.conf.urls.static import static

urlpatterns= [ . . . . ]

# Make sure this only works during Development mode
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)

```

Modify such the list to show the images:

```html title="home.html" hl_lines="5 13"

. . . .
    <tr>
                <th>ID</th>
                <th>Picture</th>
                <th>Full Name</th>
. . . 

<tbody>
            {% for e in employees %}
            <tr>
                <td>{{e.id}}</td>
                <td><img src="{{e.image.url}}" alt="{{e.full_name}}"></td>
                <td>{{ e.full_name }}</td>

```

```css title="app_main/css/style.css"
td>img{
	width: 50px;
	border-radius: 50%;
}
```

Then you should have something like this:
![Adding Default image icon](img/chrome_3c1EnQ9xAl.png)


## Adding Forms

- Using Django forms

- for **add employees path** in urlpatterns
`path('add/', views.emp_add, name="emp_add")`

- In your *employees/view.py* and add `emp_add` function and create `emp_add.html`

- Link the button to add employees :
`<button> <a href="{% url 'emp_add' %}">Add Employee</a> </button>`

### Loading the Form

- create `form.py` in employee app.

```py title='employees/form.py'
from django import forms
from .models import Employee

class EmployeeForm (forms.ModelForm):
    class Meta:
        model = Employee
        fields = '__all__'

```

In your `emp_detail.html` add the following

```html
     <form action="{% url 'emp_add' %}"      
     method='POST' 
     enctype='multipart/form-data'>

      {% csrf_token %}
      {{form.as_p}}
      <button class="submit">Submit</button>
     </form>
```

Update your `views.py`

```py title='employees/views.py'
from django.shortcuts import render, get_object_or_404, redirect,

def emp_add(req: HttpRequest) -> HttpResponse:
    form = EmployeeForm()

    if req.method == 'POST':
        # bind form data
        form = EmployeeForm(req.POST, req.FILES)
        if form.is_valid():
            form.save()
            return redirect('home')
        else:
            print(form.errors)
    
    return render(req, 'employees/emp_add.html', {'form': form}) 
```
 
## Handling Employee's Edit

in your `views.py`

```py
def emp_edit(req: HttpRequest, id: int)->HttpResponse:
    employee = get_object_or_404(Employee, id=id)

    if req.method == 'POST':
        # Handle user's post
        form =  EmployeeForm(req.POST, req.FILES, instance=employee)
        if form.is_valid():
            form.save()
            return redirect('home')
        else:
            print(form.errors)
    else:
        # populate form on page load (GET)
        form = EmployeeForm(instance=employee)
        
    return render(req, 'employees/emp_edit.html', {'form': form})
```
in your `edit_form.html`:

```html
 <form action="{%url 'emp_edit' form.instance.id %}" method="POST" enctype="multipart/form-data">
        {% csrf_token %}
        {{form.as_p}}
        <button class="submit">Submit</button>
      </form>
```

## Django Authentications, Permissions and Groups

For use authenication you can have another app called *'accounts'* so you have `accounts/user` or `accounts/register` but for now we will just use the home(*app_main*)

!!! note
    Django gives us default *users* tables so no need to go ahead and create that.

- Run `py manage.py startapp accounts` to create accounts app

- Next go to *settings.py* and add the app in installed app

```py title='app_main/settings.py' hl_lines="6"
INSTALLED_APPS = [
    . . . .
    'django.contrib.staticfiles',
    'app_main',
    'employees',
    'accounts'
]
```

- Add the path to *app_main/urls.py* 
```py hl_lines="7"
from . import views
from accounts import views as acct_views # since we already have views we use 'acct_views' instead

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
    path('register/', acct_views.register, name='register'),
    path('employees/', include('employees.urls'))
]
```

- Add new function in *views.py* and create new template html *register*

```py title="accounts/views.py"
from django.http import HttpRequest, HttpResponse
from django.shortcuts import render


def register(req: HttpRequest)->HttpResponse:
    return render(req, 'accounts/register.html')
```

```html title="templates/register.html"
<!DOCTYPE html>
. . . .
    <title>Register</title>
</head>
<body>
    Register Here
</body>

```

## Using Django User Registration Form

- import class `UserCreationForm`
- Modify your views as follows:

```py title="accounts/views.py" hl_lines="1 4-5"
from django.contrib.auth.forms import UserCreationForm

def register(req: HttpRequest)->HttpResponse:
    form = UserCreationForm()
    return render(req, 'accounts/register.html', {'form': form})
```

In your *register.html* add the following:

```html title="accounts/register.html" hl_lines="1 5 11-15"
{% load static %}
<!DOCTYPE html>
<html lang="en">
. . . 
    <link rel="stylesheet" href="{% static 'main/css/style.css'%}">
    <title>Register</title>
</head>
<body>
        <h2>Register here</h2>
        <div>
            <form action="" method="POST">
                {% csrf_token %}
                {{form}}
                <button type="submit">Register </button>
            </form>
        </div>
</body>
</html>
```

![Register form page](img/{4A1BF837-058B-4051-A90F-E6F7CED8DF3E}.png)

### Modify to create user
modify your views.py to accomodate create a new user

```py title="accounts/views.py"
def register(req: HttpRequest)->HttpResponse:

    if req.method == 'POST':
        user_form = UserCreationForm(req.POST)
        if user_form.is_valid(): 
            user_form.save()
            return redirect('home')

    user_form = UserCreationForm()
    return render(req, 'accounts/register.html', {'form': user_form})

```

and in your *register.html* modify like so:

```html title="templates/main/register.html" hl_lines="2"

<form action="{% url 'register' %}" method="POST">
                {% csrf_token %}
                {{form}}
                <button type="submit">Register</button>
            </form>
```

## Use Crispy form  in django

- first install cripsy `pip install django-crispy-forms`
- we will be use bootstrap 5.  `pip install crispy-bootstrap5`
- Put *crispy-forms, crispy-bootsrap5* inside installed apps. Also set bootstrap5 as and allowed template pack and as the default template pack for your project
```py
   INSTALLED_APPS = (
    ...
    "crispy_forms",
    "crispy_bootstrap5",
    ...
)

CRISPY_ALLOWED_TEMPLATE_PACKS = "bootstrap5"
CRISPY_TEMPLATE_PACK = "bootstrap5"
```

- Finally

```html title="register.html" hl_lines="2 12 15"
{% load static %}
{% load crispy_forms_tags %}
<!DOCTYPE html>
<html lang="en">
<head>
. . . .
    <link rel="stylesheet" href="{% static 'main/css/style.css'%}">
    <title>Register</title>
</head>
<body>
        <h2>Register here</h2>
        <div style="max-width: 60%; margin: 100px auto">
            <form action="{% url 'register' %}" method="POST">
                {% csrf_token %}
                {{form | crispy}}

                <button type="submit">Register</button>
            </form>
        </div>
    
</body>
</html>
```

## Adding Alert Message 

in `employees/views.py` load in the message

```py title="employees/views.py" hl_lines="1 10 11 24 25"
from django.contrib import messages

def emp_add(req: HttpRequest) -> HttpResponse:
    form = EmployeeForm()
    if req.method == 'POST':
        # bind form data
        form = EmployeeForm(req.POST, req.FILES)
        if form.is_valid():
            form.save()
            # Flash message here
            messages.success(req, "New Employee User Added Successfully!!")
            return redirect('home')
        else:
            print(form.errors)
    return render(req, 'employees/emp_add.html', {'form': form}) 

. . . .

def emp_delete(req: HttpRequest, id: int)->HttpResponse:
    emp = get_object_or_404(Employee, id=id)
    user_name = emp.full_name()
    emp.delete()

    # flash message here
    messages.warning(req, f"user '{user_name}' removed from the employee list")
    return redirect('home')

```

Then in your *home.html* Add the following bootstrap code:

```html title="templates/main/home.html"
...
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" ></script>
...

{% if messages %}
  <div class="container-fluid px-5 mt-0" id="message-container">
    {% for message in messages %}
      <div class="alert alert-{% if message.tags == 'error' %}danger{% else %}{{ message.tags }}{% endif %} alert-dismissible d-flex align-items-center justify-content-between fade show rounded-0 mb-0 py-1" role="alert">
        {{ message }}
        <button type="button" class="btn-close btn-xs ms-2 p-0 pt-2 pe-2" data-bs-dismiss="alert" aria-label="Close"></button>
      </div>
    {% endfor %}
  </div>
{% endif %}

<script>
    document.addEventListener('DOMContentLoaded', (event) => {
    const alerts = document.querySelectorAll('#message-container .alert');
    alerts.forEach((alert) => {
        setTimeout(() => {
            // Using Bootstrap 5 Alert JS instance
            const bsAlert = new bootstrap.Alert(alert);
            bsAlert.close();
        }, 15000); // 15000 ms = 15 seconds
    });
});

</script>
```

## User Login & Logout Authentication

```py title="accounts/views.py"
from django.contrib import auth, messages
from django.contrib.auth.forms import AuthenticationForm

def login(req: HttpRequest)->HttpResponse:
    # Create login form on GET
    login_form = AuthenticationForm()
    # POST if data is submitted
    if req.method == "POST":
        login_form = AuthenticationForm(req, req.POST)
        if login_form.is_valid():
            user = login_form.get_user()
            auth.login(req, user) # login
            messages.success(req, f'{user} Logged in successfully')
            return redirect('home')
        
    return render(req, 'accounts/login.html', {'form': login_form})


def logout(req: HttpRequest)->HttpResponse:
    auth.logout(req)
    return redirect('home')

```

in main *urls.py*

```py title="app_main/urls.py" hl_lines="6 7"
urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
    path('employees/', include('employees.urls')),
    path('register/', acct_views.register, name='register'),
    path('login/', acct_views.login, name="login"),
    path('logout/', acct_views.logout, name="logout")
]

```

in main html *home.html*

```html title="main/home.html"

... 

   <div class='container mt-5' >
        {% if user.is_authenticated %}
        <h3>Welcome Home! "{{user}}"</h3>
        <div><a href="{% url 'logout' %}">Logout</a></div>
        {% else %}
        <div>
            <a href="{% url 'register' %}">Register</a> &emsp;
            <a href="{% url 'login' %}">Login</a>
        </div>
        {% endif %}
        
        {% if not user.is_authenticated %}
        <h1>Welcome Home! Okairi</h1>
        {% endif %}

     <div class='add-emp'>
            <button> <a href="{% url 'emp_add' %}">Add Employee</a> </button>
    </div>
...

```

## User Authorization

The `permission_required` decorator in Django is used to protect your views so that only users with specific permissions can access them. 
If a user isn't logged in, they are redirected to the login page. 
If they are logged in but don't have the permission, they receive a `403 Forbidden` error.

### Basic Example (Function-Based View)

Django permissions follow a standard naming convention: `app_label.codename_permission`. 
For instance, if you have a blog app and want to restrict a view to users who can add posts, your permission string looks like "`blog.add_post`".

```py
from django.contrib.auth.decorators import permission_required
from django.shortcuts import render
from django.http import HttpRequest, HttpResponse

# 1. Protect the view using the decorator
@permission_required("blog.add_post", raise_exception=True)
def create_post(req: HttpRequest) -> HttpResponse:
    if req.method == "POST":
        # Handle form submission logic here
        pass
        
    return render(req, 'blog/create_post.html')

```
In our case:

```py title="employees/views.py"
@login_required
@permission_required('employees.add_employee', raise_exception=True)
def emp_add(req: HttpRequest) -> HttpResponse:
    form = EmployeeForm()

    if req.method == 'POST':
        # bind form data
        form = EmployeeForm(req.POST, req.FILES)
        ...
```

Key Parameters Explained

- **`raise_exception=True` (Highly Recommended):** By default, if a logged-in user lacks the permission, Django will loops them back to the login page. 
Setting `raise_exception=True` forces Django to instantly raise a PermissionDenied error, which shows a clean 403 Forbidden page instead of confusing the user with a login screen.

- **login_url:** If you choose not to raise an exception, you can specify exactly where to redirect unauthorized users (e.g., `@permission_required('blog.add_post', login_url='/accounts/login/')`).


### Checking Multiple Permissions At Once
If a user needs to have multiple permissions to see a page, you can pass a list or tuple of permissions. 
The user must have all of them to get through.

```py
@permission_required(["blog.add_post", "blog.change_post"], raise_exception=True)
def manage_posts(req: HttpRequest) -> HttpResponse:
    return render(req, 'blog/manage.html')

```

### Hiding Html from un-authorized user

```html
<!-- navbar.html or index.html -->
<nav>
    <a href="{% url 'home' %}">Home</a>

    <!-- 1. Check if the user has permission to add a blog post -->
    {% if perms.blog.add_post %}
        <a href="{% url 'create_post' %}" class="btn btn-primary">
            + Create New Post
        </a>
    {% endif %}

    <!-- 2. Checking multiple permissions (e.g., must be able to change AND delete) -->
    {% if perms.blog.change_post and perms.blog.delete_post %}
        <button class="btn btn-danger">Moderate Content</button>
    {% endif %}

    <!-- 3. Inverse check: Show a message ONLY if they DON'T have permission -->
    {% if not perms.blog.add_post %}
        <span class="text-muted">Account status: Read-only mode</span>
    {% endif %}
</nav>
```


**How this works under the hood**

- Django automatically passes a perms object into your template context via `django.contrib.auth`.`context_processors.auth` (which is enabled by default in your `settings.py`).

- If `perms.blog.add_post` evaluates to True, Django renders the HTML inside the block. If it is False, the code is completely stripped from the page source before it is sent to the user's browser.