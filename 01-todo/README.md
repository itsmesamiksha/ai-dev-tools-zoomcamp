# ai-dev-tools-zoomcamp
This file has steps to create the todo app using AI. 

Here Claude is used to create the TODO app. We can use ChatGPT but here i am using claude and gitlab co-pilot assistant in the coding.

This Django TODO application with the following features:
Features:
User Authentication: Login/logout with user-specific todos
CRUD Operations: Create, Read, Update, Delete todos
Status Management: Pending, In Progress, Completed
Priority Levels: Low, Medium, High (with color coding)
Due Dates: Optional deadline tracking
Filtering: Filter todos by status
Responsive Design: Bootstrap-based UI

structure should look like:
```
django-todo-app/
├── venv/
├── todoproject/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── todo/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   ├── forms.py 
│   └── urls.py
├── templates/
│   ├── base.html
│   ├── todo/
│   │   ├── todo_list.html
│   │   ├── todo_form.html
│   │   └── todo_confirm_delete.html
│   └── registration/
│       └── login.html
└── manage.py
