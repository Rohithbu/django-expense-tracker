# Personal Finance & Expense Tracker — Complete Step-by-Step Guide

**Stack:** HTML/CSS, JavaScript (Chart.js), Python (Django), PostgreSQL
**Features:** Register/Login, add income & expenses, categories, monthly budget, dashboard, charts, filters, CSV monthly report.

This code was built and tested (register, add/edit/delete, budget, dashboard, charts data, filters, report download, logout) before writing this guide.

---

## STEP 1 — Install the tools

1. **Python 3.10+** — https://www.python.org/downloads/ (tick **"Add Python to PATH"** on Windows)
2. **PostgreSQL** — https://www.postgresql.org/download/ (remember the password you set for the `postgres` user; keep port `5432`)
3. **VS Code** — https://code.visualstudio.com/ (install the *Python* extension)

Check in a terminal:

```bash
python --version
psql --version
```

---

## STEP 2 — Create the database

Open **pgAdmin** (installed with PostgreSQL) → right-click *Databases* → *Create* → *Database* → name it `expense_tracker`.

Or in a terminal:

```bash
psql -U postgres
CREATE DATABASE expense_tracker;
\q
```

---

## STEP 3 — Create the project folder and virtual environment

```bash
mkdir expense_tracker
cd expense_tracker
python -m venv venv
```

Activate it:

- **Windows (PowerShell/CMD):** `venv\Scripts\activate`
- **Mac/Linux:** `source venv/bin/activate`

You should see `(venv)` in the terminal. Open the folder in VS Code: `code .`
(Press `Ctrl+Shift+P` → *Python: Select Interpreter* → choose the `venv` one.)

---

## STEP 4 — Install packages

Create `requirements.txt` in the project root:

**File: `requirements.txt`**

```text
Django>=5.0
psycopg2-binary>=2.9
python-dotenv>=1.0
```

Then install:

```bash
pip install -r requirements.txt
```

---

## STEP 5 — Create the Django project and app

Run this inside the `expense_tracker` folder (note the dot at the end):

```bash
django-admin startproject config .
python manage.py startapp tracker
```

Now create these extra folders (VS Code: right-click → New Folder):

```bash
mkdir templates
mkdir templates/registration
mkdir templates/partials
mkdir static
mkdir static/css
mkdir static/js
```

Your structure will be:

```
expense_tracker/
├── manage.py
├── requirements.txt
├── .env
├── config/          (settings.py, urls.py ...)
├── tracker/         (models.py, views.py, forms.py, urls.py, admin.py ...)
├── templates/
│   ├── base.html
│   ├── dashboard.html
│   ├── transactions.html
│   ├── transaction_form.html
│   ├── categories.html
│   ├── budget.html
│   ├── confirm_delete.html
│   ├── registration/ (login.html, register.html)
│   └── partials/     (transaction_table.html)
└── static/
    ├── css/style.css
    └── js/main.js
```

---

## STEP 6 — Environment file (database password)

Create a file named `.env` in the project root (same level as `manage.py`). **Change the password to yours.**

**File: `.env`**

```ini
SECRET_KEY=change-me-to-a-long-random-string
DEBUG=True
DB_NAME=expense_tracker
DB_USER=postgres
DB_PASSWORD=your_postgres_password
DB_HOST=localhost
DB_PORT=5432
```

---

## STEP 7 — Configure settings

Open `config/settings.py` and make these changes (don't delete the other lines Django generated):

**(a)** At the very top, add the imports and `.env` loading:

```python
import os
from pathlib import Path
from dotenv import load_dotenv

BASE_DIR = Path(__file__).resolve().parent.parent
load_dotenv(BASE_DIR / '.env')
```

**(b)** Replace `SECRET_KEY` and `DEBUG`:

```python
SECRET_KEY = os.getenv('SECRET_KEY', 'dev-secret-key')
DEBUG = os.getenv('DEBUG', 'True') == 'True'
```

**(c)** Add `'tracker'` to `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'tracker',
]
```

**(d)** In `TEMPLATES`, change `'DIRS': []` to:

```python
'DIRS': [BASE_DIR / 'templates'],
```

**(e)** Replace the whole `DATABASES` block with PostgreSQL:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.getenv('DB_NAME', 'expense_tracker'),
        'USER': os.getenv('DB_USER', 'postgres'),
        'PASSWORD': os.getenv('DB_PASSWORD', ''),
        'HOST': os.getenv('DB_HOST', 'localhost'),
        'PORT': os.getenv('DB_PORT', '5432'),
    }
}
```

**(f)** Change the time zone: `TIME_ZONE = 'Asia/Kolkata'`

**(g)** At the very bottom of the file, add:

```python
STATICFILES_DIRS = [BASE_DIR / 'static']

LOGIN_URL = 'login'
LOGIN_REDIRECT_URL = 'dashboard'
LOGOUT_REDIRECT_URL = 'login'
```

---

## STEP 8 — Models (database tables)

Replace everything in `tracker/models.py`:

**File: `tracker/models.py`**

```python
from django.conf import settings
from django.db import models


class Category(models.Model):
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name='categories')
    name = models.CharField(max_length=50)

    class Meta:
        verbose_name_plural = 'categories'
        ordering = ['name']
        constraints = [
            models.UniqueConstraint(fields=['user', 'name'], name='unique_category_per_user')
        ]

    def __str__(self):
        return self.name


class Transaction(models.Model):
    INCOME = 'income'
    EXPENSE = 'expense'
    TYPE_CHOICES = [(INCOME, 'Income'), (EXPENSE, 'Expense')]

    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name='transactions')
    type = models.CharField(max_length=7, choices=TYPE_CHOICES, default=EXPENSE)
    amount = models.DecimalField(max_digits=12, decimal_places=2)
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True, blank=True)
    date = models.DateField()
    description = models.CharField(max_length=200, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['-date', '-created_at']

    def __str__(self):
        return f'{self.type} {self.amount} on {self.date}'


class Budget(models.Model):
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name='budgets')
    month = models.DateField(help_text='First day of the month')
    amount = models.DecimalField(max_digits=12, decimal_places=2)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=['user', 'month'], name='unique_budget_per_month')
        ]

    def __str__(self):
        return f'{self.user} - {self.month:%b %Y}: {self.amount}'
```

This creates 3 related tables: **Category**, **Transaction**, **Budget**, each linked to a user (foreign keys).

---

## STEP 9 — Admin

Replace `tracker/admin.py`:

**File: `tracker/admin.py`**

```python
from django.contrib import admin
from .models import Category, Transaction, Budget

admin.site.register(Category)
admin.site.register(Transaction)
admin.site.register(Budget)
```

---

## STEP 10 — Forms

Create a **new file** `tracker/forms.py`:

**File: `tracker/forms.py`**

```python
from django import forms
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User

from .models import Category, Transaction, Budget


class RegisterForm(UserCreationForm):
    email = forms.EmailField(required=True)

    class Meta:
        model = User
        fields = ['username', 'email', 'password1', 'password2']


class TransactionForm(forms.ModelForm):
    class Meta:
        model = Transaction
        fields = ['type', 'amount', 'category', 'date', 'description']
        widgets = {'date': forms.DateInput(attrs={'type': 'date'})}

    def __init__(self, *args, user=None, **kwargs):
        super().__init__(*args, **kwargs)
        # only show the logged-in user's categories
        self.fields['category'].queryset = Category.objects.filter(user=user)

    def clean_amount(self):
        amount = self.cleaned_data['amount']
        if amount <= 0:
            raise forms.ValidationError('Amount must be greater than zero.')
        return amount


class CategoryForm(forms.ModelForm):
    class Meta:
        model = Category
        fields = ['name']


class BudgetForm(forms.Form):
    month = forms.DateField(widget=forms.DateInput(attrs={'type': 'month'}, format='%Y-%m'),
                            input_formats=['%Y-%m'])
    amount = forms.DecimalField(max_digits=12, decimal_places=2, min_value=1)
```

---

## STEP 11 — Views (business logic)

Replace everything in `tracker/views.py`:

**File: `tracker/views.py`**

```python
import csv
from datetime import date, datetime
from decimal import Decimal

from django.contrib import messages
from django.contrib.auth import login
from django.contrib.auth.decorators import login_required
from django.db.models import Sum
from django.db.models.functions import TruncMonth
from django.http import HttpResponse
from django.shortcuts import get_object_or_404, redirect, render

from .forms import BudgetForm, CategoryForm, RegisterForm, TransactionForm
from .models import Budget, Category, Transaction

DEFAULT_CATEGORIES = ['Food', 'Travel', 'Shopping', 'Bills', 'Entertainment',
                      'Health', 'Education', 'Salary', 'Other']


def parse_month(value):
    """'2026-10' -> date(2026, 10, 1). Falls back to current month."""
    try:
        return datetime.strptime(value, '%Y-%m').date().replace(day=1)
    except (TypeError, ValueError):
        return date.today().replace(day=1)


def month_transactions(user, month_start):
    return Transaction.objects.filter(user=user, date__year=month_start.year,
                                      date__month=month_start.month)


# ---------- Authentication ----------
def register(request):
    if request.user.is_authenticated:
        return redirect('dashboard')
    form = RegisterForm(request.POST or None)
    if request.method == 'POST' and form.is_valid():
        user = form.save()
        Category.objects.bulk_create([Category(user=user, name=n) for n in DEFAULT_CATEGORIES])
        login(request, user)
        messages.success(request, 'Welcome! Your account has been created.')
        return redirect('dashboard')
    return render(request, 'registration/register.html', {'form': form})


# ---------- Dashboard ----------
@login_required
def dashboard(request):
    month_start = parse_month(request.GET.get('month'))
    qs = month_transactions(request.user, month_start)

    income = qs.filter(type='income').aggregate(t=Sum('amount'))['t'] or Decimal('0')
    expense = qs.filter(type='expense').aggregate(t=Sum('amount'))['t'] or Decimal('0')
    savings = income - expense

    budget_obj = Budget.objects.filter(user=request.user, month=month_start).first()
    budget_amount = budget_obj.amount if budget_obj else None
    budget_used = None
    if budget_amount:
        budget_used = min(int(expense / budget_amount * 100), 100)

    # Pie chart data: expenses by category
    by_cat = (qs.filter(type='expense').values('category__name')
              .annotate(total=Sum('amount')).order_by('-total'))
    cat_labels = [r['category__name'] or 'Uncategorized' for r in by_cat]
    cat_values = [float(r['total']) for r in by_cat]

    # Bar chart data: last 6 months income vs expense
    monthly = (Transaction.objects.filter(user=request.user)
               .annotate(m=TruncMonth('date')).values('m', 'type')
               .annotate(total=Sum('amount')).order_by('m'))
    months = sorted({r['m'] for r in monthly})[-6:]
    trend_labels = [m.strftime('%b %Y') for m in months]
    trend_income = [float(next((r['total'] for r in monthly if r['m'] == m and r['type'] == 'income'), 0)) for m in months]
    trend_expense = [float(next((r['total'] for r in monthly if r['m'] == m and r['type'] == 'expense'), 0)) for m in months]

    context = {
        'month_start': month_start,
        'month_value': month_start.strftime('%Y-%m'),
        'income': income, 'expense': expense, 'savings': savings,
        'budget': budget_amount, 'budget_used': budget_used,
        'over_budget': bool(budget_amount and expense > budget_amount),
        'recent': qs[:5],
        'chart_data': {
            'cat_labels': cat_labels, 'cat_values': cat_values,
            'trend_labels': trend_labels,
            'trend_income': trend_income, 'trend_expense': trend_expense,
        },
    }
    return render(request, 'dashboard.html', context)


# ---------- Transactions ----------
@login_required
def transaction_list(request):
    qs = Transaction.objects.filter(user=request.user).select_related('category')

    start = request.GET.get('start')
    end = request.GET.get('end')
    category = request.GET.get('category')
    ttype = request.GET.get('type')

    if start:
        qs = qs.filter(date__gte=start)
    if end:
        qs = qs.filter(date__lte=end)
    if category:
        qs = qs.filter(category_id=category)
    if ttype in ('income', 'expense'):
        qs = qs.filter(type=ttype)

    context = {
        'transactions': qs,
        'categories': Category.objects.filter(user=request.user),
        'filters': {'start': start or '', 'end': end or '',
                    'category': category or '', 'type': ttype or ''},
    }
    return render(request, 'transactions.html', context)


@login_required
def transaction_add(request):
    form = TransactionForm(request.POST or None, user=request.user,
                           initial={'date': date.today()})
    if request.method == 'POST' and form.is_valid():
        t = form.save(commit=False)
        t.user = request.user
        t.save()
        messages.success(request, 'Transaction added.')
        return redirect('transactions')
    return render(request, 'transaction_form.html', {'form': form, 'title': 'Add Transaction'})


@login_required
def transaction_edit(request, pk):
    t = get_object_or_404(Transaction, pk=pk, user=request.user)
    form = TransactionForm(request.POST or None, instance=t, user=request.user)
    if request.method == 'POST' and form.is_valid():
        form.save()
        messages.success(request, 'Transaction updated.')
        return redirect('transactions')
    return render(request, 'transaction_form.html', {'form': form, 'title': 'Edit Transaction'})


@login_required
def transaction_delete(request, pk):
    t = get_object_or_404(Transaction, pk=pk, user=request.user)
    if request.method == 'POST':
        t.delete()
        messages.success(request, 'Transaction deleted.')
        return redirect('transactions')
    return render(request, 'confirm_delete.html', {'object': t, 'back': 'transactions'})


# ---------- Categories ----------
@login_required
def categories(request):
    form = CategoryForm(request.POST or None)
    if request.method == 'POST' and form.is_valid():
        name = form.cleaned_data['name'].strip()
        _, created = Category.objects.get_or_create(user=request.user, name=name)
        messages.success(request, 'Category added.' if created else 'Category already exists.')
        return redirect('categories')
    return render(request, 'categories.html',
                  {'form': form, 'categories': Category.objects.filter(user=request.user)})


@login_required
def category_delete(request, pk):
    c = get_object_or_404(Category, pk=pk, user=request.user)
    if request.method == 'POST':
        c.delete()
        messages.success(request, 'Category deleted.')
        return redirect('categories')
    return render(request, 'confirm_delete.html', {'object': c, 'back': 'categories'})


# ---------- Budget ----------
@login_required
def budget(request):
    form = BudgetForm(request.POST or None, initial={'month': date.today().replace(day=1)})
    if request.method == 'POST' and form.is_valid():
        month = form.cleaned_data['month'].replace(day=1)
        Budget.objects.update_or_create(user=request.user, month=month,
                                        defaults={'amount': form.cleaned_data['amount']})
        messages.success(request, f'Budget for {month:%B %Y} saved.')
        return redirect('budget')
    return render(request, 'budget.html',
                  {'form': form, 'budgets': Budget.objects.filter(user=request.user).order_by('-month')})


# ---------- Monthly report (CSV) ----------
@login_required
def download_report(request):
    month_start = parse_month(request.GET.get('month'))
    qs = month_transactions(request.user, month_start).select_related('category').order_by('date')

    response = HttpResponse(content_type='text/csv')
    response['Content-Disposition'] = f'attachment; filename="report_{month_start:%Y_%m}.csv"'
    writer = csv.writer(response)
    writer.writerow(['Date', 'Type', 'Category', 'Description', 'Amount'])
    total_income = total_expense = Decimal('0')
    for t in qs:
        writer.writerow([t.date, t.get_type_display(),
                         t.category.name if t.category else 'Uncategorized',
                         t.description, t.amount])
        if t.type == 'income':
            total_income += t.amount
        else:
            total_expense += t.amount
    writer.writerow([])
    writer.writerow(['', '', '', 'Total Income', total_income])
    writer.writerow(['', '', '', 'Total Expense', total_expense])
    writer.writerow(['', '', '', 'Savings', total_income - total_expense])
    return response
```

---

## STEP 12 — URLs

Create a **new file** `tracker/urls.py`:

**File: `tracker/urls.py`**

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.dashboard, name='dashboard'),
    path('register/', views.register, name='register'),
    path('transactions/', views.transaction_list, name='transactions'),
    path('transactions/add/', views.transaction_add, name='transaction_add'),
    path('transactions/<int:pk>/edit/', views.transaction_edit, name='transaction_edit'),
    path('transactions/<int:pk>/delete/', views.transaction_delete, name='transaction_delete'),
    path('categories/', views.categories, name='categories'),
    path('categories/<int:pk>/delete/', views.category_delete, name='category_delete'),
    path('budget/', views.budget, name='budget'),
    path('report/', views.download_report, name='report'),
]
```

Replace everything in `config/urls.py`:

**File: `config/urls.py`**

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('accounts/', include('django.contrib.auth.urls')),  # login, logout, password change
    path('', include('tracker.urls')),
]
```

---

## STEP 13 — Run migrations (creates tables in PostgreSQL)

```bash
python manage.py makemigrations tracker
python manage.py migrate
```

Create an admin user (optional, for `/admin/`):

```bash
python manage.py createsuperuser
```

---

## STEP 14 — Templates (HTML)

Create each file below inside the `templates` folder, exactly as named.

**File: `templates/base.html`**

```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{% block title %}Expense Tracker{% endblock %}</title>
  <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
  <nav class="navbar">
    <a class="brand" href="{% url 'dashboard' %}">💰 Expense Tracker</a>
    {% if user.is_authenticated %}
    <div class="nav-links">
      <a href="{% url 'dashboard' %}">Dashboard</a>
      <a href="{% url 'transactions' %}">Transactions</a>
      <a href="{% url 'categories' %}">Categories</a>
      <a href="{% url 'budget' %}">Budget</a>
      <form method="post" action="{% url 'logout' %}" class="inline">
        {% csrf_token %}
        <button type="submit" class="link-btn">Logout ({{ user.username }})</button>
      </form>
    </div>
    {% endif %}
  </nav>

  <main class="container">
    {% for message in messages %}
      <div class="alert {{ message.tags }}">{{ message }}</div>
    {% endfor %}
    {% block content %}{% endblock %}
  </main>

  <script src="{% static 'js/main.js' %}"></script>
  {% block scripts %}{% endblock %}
</body>
</html>
```

**File: `templates/registration/login.html`**

```html
{% extends 'base.html' %}
{% block title %}Login{% endblock %}
{% block content %}
<div class="card narrow">
  <h2>Login</h2>
  <form method="post" class="form">
    {% csrf_token %}
    {{ form.as_p }}
    <button class="btn" type="submit">Login</button>
  </form>
  <p>No account? <a href="{% url 'register' %}">Register here</a></p>
</div>
{% endblock %}
```

**File: `templates/registration/register.html`**

```html
{% extends 'base.html' %}
{% block title %}Register{% endblock %}
{% block content %}
<div class="card narrow">
  <h2>Create Account</h2>
  <form method="post" class="form" data-validate>
    {% csrf_token %}
    {{ form.as_p }}
    <button class="btn" type="submit">Register</button>
  </form>
  <p>Already registered? <a href="{% url 'login' %}">Login</a></p>
</div>
{% endblock %}
```

**File: `templates/dashboard.html`**

```html
{% extends 'base.html' %}
{% block title %}Dashboard{% endblock %}
{% block content %}
<div class="page-head">
  <h2>Dashboard — {{ month_start|date:"F Y" }}</h2>
  <form method="get" class="inline-form">
    <input type="month" name="month" value="{{ month_value }}" onchange="this.form.submit()">
    <a class="btn secondary" href="{% url 'report' %}?month={{ month_value }}">⬇ Download Report</a>
    <a class="btn" href="{% url 'transaction_add' %}">+ Add Transaction</a>
  </form>
</div>

<div class="stats">
  <div class="stat income"><span>Income</span><strong>₹{{ income }}</strong></div>
  <div class="stat expense"><span>Expenses</span><strong>₹{{ expense }}</strong></div>
  <div class="stat savings"><span>Savings</span><strong>₹{{ savings }}</strong></div>
</div>

<div class="card">
  <h3>Monthly Budget</h3>
  {% if budget %}
    <p>Spent ₹{{ expense }} of ₹{{ budget }}
      {% if over_budget %}<span class="badge danger">Over budget!</span>{% endif %}</p>
    <div class="progress"><div class="bar {% if over_budget %}danger{% endif %}" style="width: {{ budget_used }}%"></div></div>
  {% else %}
    <p>No budget set for this month. <a href="{% url 'budget' %}">Set one</a></p>
  {% endif %}
</div>

<div class="grid-2">
  <div class="card"><h3>Spending by Category</h3><canvas id="pieChart"></canvas></div>
  <div class="card"><h3>Last 6 Months</h3><canvas id="barChart"></canvas></div>
</div>

<div class="card">
  <h3>Recent Transactions</h3>
  {% include 'partials/transaction_table.html' with transactions=recent show_actions=False %}
</div>

{{ chart_data|json_script:"chart-data" }}
{% endblock %}

{% block scripts %}
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<script>
  const data = JSON.parse(document.getElementById('chart-data').textContent);

  if (data.cat_values.length) {
    new Chart(document.getElementById('pieChart'), {
      type: 'doughnut',
      data: { labels: data.cat_labels, datasets: [{ data: data.cat_values }] }
    });
  } else {
    document.getElementById('pieChart').replaceWith('No expenses this month.');
  }

  new Chart(document.getElementById('barChart'), {
    type: 'bar',
    data: {
      labels: data.trend_labels,
      datasets: [
        { label: 'Income', data: data.trend_income, backgroundColor: '#22c55e' },
        { label: 'Expense', data: data.trend_expense, backgroundColor: '#ef4444' }
      ]
    },
    options: { scales: { y: { beginAtZero: true } } }
  });
</script>
{% endblock %}
```

**File: `templates/partials/transaction_table.html`**

```html
{% if transactions %}
<div class="table-wrap">
<table>
  <thead>
    <tr><th>Date</th><th>Type</th><th>Category</th><th>Description</th><th class="right">Amount</th>{% if show_actions %}<th></th>{% endif %}</tr>
  </thead>
  <tbody>
  {% for t in transactions %}
    <tr>
      <td>{{ t.date|date:"d M Y" }}</td>
      <td><span class="badge {{ t.type }}">{{ t.get_type_display }}</span></td>
      <td>{{ t.category.name|default:"—" }}</td>
      <td>{{ t.description|default:"—" }}</td>
      <td class="right {{ t.type }}-text">{% if t.type == 'expense' %}-{% else %}+{% endif %}₹{{ t.amount }}</td>
      {% if show_actions %}
      <td class="right">
        <a href="{% url 'transaction_edit' t.pk %}">Edit</a> |
        <a href="{% url 'transaction_delete' t.pk %}">Delete</a>
      </td>
      {% endif %}
    </tr>
  {% endfor %}
  </tbody>
</table>
</div>
{% else %}
<p>No transactions found.</p>
{% endif %}
```

**File: `templates/transactions.html`**

```html
{% extends 'base.html' %}
{% block title %}Transactions{% endblock %}
{% block content %}
<div class="page-head">
  <h2>Transactions</h2>
  <a class="btn" href="{% url 'transaction_add' %}">+ Add Transaction</a>
</div>

<form method="get" class="card filters">
  <label>From <input type="date" name="start" value="{{ filters.start }}"></label>
  <label>To <input type="date" name="end" value="{{ filters.end }}"></label>
  <label>Category
    <select name="category">
      <option value="">All</option>
      {% for c in categories %}
        <option value="{{ c.id }}" {% if filters.category == c.id|stringformat:"s" %}selected{% endif %}>{{ c.name }}</option>
      {% endfor %}
    </select>
  </label>
  <label>Type
    <select name="type">
      <option value="">All</option>
      <option value="income" {% if filters.type == 'income' %}selected{% endif %}>Income</option>
      <option value="expense" {% if filters.type == 'expense' %}selected{% endif %}>Expense</option>
    </select>
  </label>
  <button class="btn" type="submit">Filter</button>
  <a class="btn secondary" href="{% url 'transactions' %}">Reset</a>
</form>

<div class="card">
  {% include 'partials/transaction_table.html' with show_actions=True %}
</div>
{% endblock %}
```

**File: `templates/transaction_form.html`**

```html
{% extends 'base.html' %}
{% block title %}{{ title }}{% endblock %}
{% block content %}
<div class="card narrow">
  <h2>{{ title }}</h2>
  <form method="post" class="form" data-validate>
    {% csrf_token %}
    {{ form.as_p }}
    <button class="btn" type="submit">Save</button>
    <a class="btn secondary" href="{% url 'transactions' %}">Cancel</a>
  </form>
  <p><small>Need a new category? <a href="{% url 'categories' %}">Add one here</a></small></p>
</div>
{% endblock %}
```

**File: `templates/confirm_delete.html`**

```html
{% extends 'base.html' %}
{% block content %}
<div class="card narrow">
  <h2>Confirm Delete</h2>
  <p>Are you sure you want to delete <strong>{{ object }}</strong>?</p>
  <form method="post">
    {% csrf_token %}
    <button class="btn danger-btn" type="submit">Yes, delete</button>
    <a class="btn secondary" href="{% url back %}">Cancel</a>
  </form>
</div>
{% endblock %}
```

**File: `templates/categories.html`**

```html
{% extends 'base.html' %}
{% block title %}Categories{% endblock %}
{% block content %}
<div class="card narrow">
  <h2>Categories</h2>
  <form method="post" class="inline-form">
    {% csrf_token %}
    {{ form.name }}
    <button class="btn" type="submit">Add</button>
  </form>
  <ul class="list">
    {% for c in categories %}
      <li>{{ c.name }} <a href="{% url 'category_delete' c.pk %}">Delete</a></li>
    {% endfor %}
  </ul>
</div>
{% endblock %}
```

**File: `templates/budget.html`**

```html
{% extends 'base.html' %}
{% block title %}Budget{% endblock %}
{% block content %}
<div class="card narrow">
  <h2>Set Monthly Budget</h2>
  <form method="post" class="form" data-validate>
    {% csrf_token %}
    {{ form.as_p }}
    <button class="btn" type="submit">Save Budget</button>
  </form>
</div>

<div class="card narrow">
  <h3>Your Budgets</h3>
  <ul class="list">
    {% for b in budgets %}
      <li>{{ b.month|date:"F Y" }} <strong>₹{{ b.amount }}</strong></li>
    {% empty %}
      <li>No budgets yet.</li>
    {% endfor %}
  </ul>
</div>
{% endblock %}
```

---

## STEP 15 — CSS

**File: `static/css/style.css`**

```css
* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif; background: #f3f4f6; color: #1f2937; }
a { color: #4f46e5; text-decoration: none; }
a:hover { text-decoration: underline; }

.navbar { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px;
          background: #4f46e5; padding: 12px 24px; }
.navbar a, .link-btn { color: #fff; }
.brand { font-weight: 700; font-size: 1.2rem; }
.nav-links { display: flex; gap: 16px; align-items: center; flex-wrap: wrap; }
.inline { display: inline; }
.link-btn { background: none; border: none; cursor: pointer; font: inherit; }

.container { max-width: 1100px; margin: 24px auto; padding: 0 16px; }
.card { background: #fff; border-radius: 12px; padding: 20px; margin-bottom: 20px; box-shadow: 0 1px 4px rgba(0,0,0,.08); }
.card.narrow { max-width: 480px; margin-left: auto; margin-right: auto; }
.page-head { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; margin-bottom: 16px; }
.inline-form { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }

.stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; margin-bottom: 20px; }
.stat { background: #fff; border-radius: 12px; padding: 20px; box-shadow: 0 1px 4px rgba(0,0,0,.08); border-left: 6px solid; }
.stat span { display: block; color: #6b7280; }
.stat strong { font-size: 1.6rem; }
.stat.income { border-color: #22c55e; } .stat.expense { border-color: #ef4444; } .stat.savings { border-color: #3b82f6; }

.grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 20px; }

.btn { display: inline-block; background: #4f46e5; color: #fff; border: none; padding: 9px 16px; border-radius: 8px; cursor: pointer; font-size: .95rem; }
.btn:hover { background: #4338ca; text-decoration: none; }
.btn.secondary { background: #e5e7eb; color: #111827; }
.btn.danger-btn { background: #ef4444; }

input, select { padding: 8px; border: 1px solid #d1d5db; border-radius: 6px; font: inherit; max-width: 100%; }
.form p { display: flex; flex-direction: column; gap: 4px; }
.form input, .form select { width: 100%; }
.helptext, .form ul { font-size: .8rem; color: #6b7280; }
.errorlist { color: #dc2626; list-style: none; padding: 0; margin: 0; font-size: .85rem; }
.filters { display: flex; gap: 12px; flex-wrap: wrap; align-items: flex-end; }
.filters label { display: flex; flex-direction: column; gap: 4px; font-size: .85rem; }

.table-wrap { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; }
th, td { padding: 10px; border-bottom: 1px solid #e5e7eb; text-align: left; }
.right { text-align: right; }
.income-text { color: #16a34a; } .expense-text { color: #dc2626; }

.badge { padding: 2px 8px; border-radius: 999px; font-size: .75rem; }
.badge.income { background: #dcfce7; color: #166534; } .badge.expense, .badge.danger { background: #fee2e2; color: #991b1b; }

.progress { background: #e5e7eb; border-radius: 999px; height: 14px; overflow: hidden; }
.progress .bar { background: #22c55e; height: 100%; }
.progress .bar.danger { background: #ef4444; }

.alert { padding: 12px 16px; border-radius: 8px; margin-bottom: 16px; background: #dbeafe; }
.alert.success { background: #dcfce7; } .alert.error { background: #fee2e2; }
.list { list-style: none; padding: 0; } .list li { display: flex; justify-content: space-between; padding: 8px 0; border-bottom: 1px solid #eee; }
canvas { max-height: 320px; }
```

---

## STEP 16 — JavaScript (form validation)

**File: `static/js/main.js`**

```javascript
// Client-side form validation for forms marked with data-validate
document.addEventListener('DOMContentLoaded', () => {
  document.querySelectorAll('form[data-validate]').forEach(form => {
    form.addEventListener('submit', e => {
      const amount = form.querySelector('input[name="amount"]');
      if (amount && parseFloat(amount.value) <= 0) {
        e.preventDefault();
        alert('Amount must be greater than zero.');
        return;
      }
      const email = form.querySelector('input[name="email"]');
      if (email && !/^\S+@\S+\.\S+$/.test(email.value)) {
        e.preventDefault();
        alert('Please enter a valid email address.');
        return;
      }
      const p1 = form.querySelector('input[name="password1"]');
      const p2 = form.querySelector('input[name="password2"]');
      if (p1 && p2 && p1.value !== p2.value) {
        e.preventDefault();
        alert('Passwords do not match.');
      }
    });
  });
});
```

(Charts are drawn with **Chart.js**, loaded from a CDN inside `dashboard.html` — needs internet.)

---

## STEP 17 — Run the project

```bash
python manage.py runserver
```

Open **http://127.0.0.1:8000/** in your browser.

**Try it:**
1. Click *Register* → create an account (default categories like Food, Travel, Shopping are created automatically).
2. *Budget* → set a budget for this month.
3. *Add Transaction* → add some income and expenses.
4. *Dashboard* → see totals, budget progress bar, and charts.
5. *Transactions* → filter by date, category, type.
6. *Dashboard → Download Report* → gets a CSV (opens in Excel).

---

## Running it again later

```bash
cd expense_tracker
venv\Scripts\activate        # Windows   (Mac/Linux: source venv/bin/activate)
python manage.py runserver
```

---

## Common errors & fixes

| Error | Fix |
|---|---|
| `password authentication failed for user "postgres"` | Wrong `DB_PASSWORD` in `.env` |
| `database "expense_tracker" does not exist` | Do Step 2 |
| `No module named 'dotenv'` / `psycopg2` | Activate venv, run `pip install -r requirements.txt` |
| `TemplateDoesNotExist` | Check `'DIRS': [BASE_DIR / 'templates']` and file names/folders |
| CSS not loading | Check `STATICFILES_DIRS` and that `static/css/style.css` exists; restart server |
| `no such table` / `relation does not exist` | Run `makemigrations tracker` then `migrate` |
| `python` not found | Reinstall Python with "Add to PATH" ticked |

---

## Push to GitHub (for your portfolio)

Create `.gitignore`:

```
venv/
.env
__pycache__/
*.pyc
db.sqlite3
```

```bash
git init
git add .
git commit -m "Personal Finance & Expense Tracker"
```

Add a README with screenshots — recruiters love that.

---

## Resume lines you can use

- Built a full-stack **Personal Finance & Expense Tracker** using Django, PostgreSQL, JavaScript and Chart.js.
- Implemented user authentication, CRUD operations, relational schema (users, categories, transactions, budgets) and SQL aggregations (SUM, GROUP BY) for dashboards.
- Added interactive charts, date/category filters, budget alerts and CSV report export.

## Ideas to extend later
- PDF report export, recurring transactions, REST API with Django REST Framework, deployment on Render/Railway.
