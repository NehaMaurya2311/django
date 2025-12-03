# Food Delivery & Restaurant Management System

A Django-based web application that enables restaurants to manage food items and customers to browse and order food. The system supports multiple user roles (Admin, Restaurant Owner, Customer) with role-based access control.

## 📋 Features

- **Multi-User Support**: Three distinct user roles with different permissions
  - **Admin**: Full access to all food items and operations
  - **Restaurant Owner**: Can add, update, and delete their own food items
  - **Customer**: Can browse and view available food items
  
- **Food Management**:
  - Add new food items with details (name, description, price, image)
  - Update existing food items
  - Delete food items
  - View food item details
  - Product code tracking

- **User Management**:
  - User registration with email and password
  - User authentication (login/logout)
  - User profile management
  - Location-based profile information
  - Profile picture upload support

- **Activity Logging**:
  - Track all operations (add, update, delete) on food items
  - Maintain operation history for audit purposes
  - Log username, product code, item name, and operation type

## 🛠️ Technology Stack

- **Framework**: Django 5.2.3
- **Database**: SQLite3
- **Python**: 3.x
- **Frontend**: HTML5, CSS3, Django Templates
- **Authentication**: Django built-in authentication system

## 📁 Project Structure

```
mysite/
├── manage.py                 # Django management script
├── db.sqlite3               # SQLite database
├── mysite/                  # Main project configuration
│   ├── settings.py          # Django settings
│   ├── urls.py              # URL routing configuration
│   ├── wsgi.py              # WSGI application
│   └── asgi.py              # ASGI application
├── food/                    # Food management app
│   ├── models.py            # Food models (FoodItemsModel, LogHistoryModel)
│   ├── views.py             # Food views (list, detail, create, update, delete)
│   ├── urls.py              # Food app URL patterns
│   ├── forms.py             # Food forms
│   ├── admin.py             # Django admin configuration
│   ├── templates/food/      # Food app templates
│   │   ├── home.html        # Food list view
│   │   ├── detail.html      # Food item detail view
│   │   ├── food-items-form.html  # Add/edit form
│   │   └── item-delete.html # Delete confirmation
│   └── static/food/         # Static files (CSS, JS, images)
├── users/                   # User management app
│   ├── models.py            # User profile model
│   ├── views.py             # User views (register, login, logout, profile)
│   ├── forms.py             # User forms
│   ├── templates/users/     # User app templates
│   │   ├── register.html    # Registration page
│   │   ├── login.html       # Login page
│   │   ├── logout.html      # Logout confirmation
│   │   └── profile.html     # User profile page
│   └── signals.py           # Django signals for profile creation
└── pictures/
    └── profile_pictures/    # User profile pictures storage
```

## 🚀 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Step 1: Clone/Download the Project
```bash
cd c:\Users\vidhi\OneDrive\Desktop\wb\django
```

### Step 2: Create Virtual Environment (Optional but Recommended)
```bash
python -m venv venv
venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
pip install django==5.2.3
pip install pillow  # For image handling
```

### Step 4: Navigate to Project Directory
```bash
cd mysite
```

### Step 5: Run Migrations
```bash
python manage.py migrate
```

### Step 6: Create Superuser (Admin Account)
```bash
python manage.py createsuperuser
```
Follow the prompts to create an admin user.

### Step 7: Run Development Server
```bash
python manage.py runserver
```

The application will be available at: `http://localhost:8000/`

## 📖 Usage Guide

### URL Routes

#### Food Management
- `http://localhost:8000/food/home/` - View all food items
- `http://localhost:8000/food/detail/<item_id>/` - View food item details
- `http://localhost:8000/food/add/` - Add new food item (Restaurant Owner/Admin only)
- `http://localhost:8000/food/update/<item_id>/` - Update food item
- `http://localhost:8000/food/delete/<item_id>/` - Delete food item

#### User Management
- `http://localhost:8000/register/` - User registration
- `http://localhost:8000/login/` - User login
- `http://localhost:8000/logout/` - User logout
- `http://localhost:8000/profile/` - View/edit user profile
- `http://localhost:8000/admin/` - Django admin panel

### User Roles & Permissions

**Admin**:
- View all food items from all restaurants
- Add, update, and delete any food item
- Access admin panel

**Restaurant Owner**:
- View only their own food items
- Add new food items
- Update their own food items
- Delete their own food items

**Customer**:
- View all available food items
- View food item details
- Cannot add, update, or delete items

### Registration & Login

1. Visit `http://localhost:8000/register/`
2. Fill in username, email, password, and select user type
3. Submit the form
4. Login with your credentials at `http://localhost:8000/login/`
5. Complete your profile with location and profile picture

## 🗄️ Database Models

### FoodItemsModel
```python
- prod_code: Integer (Product code)
- restaurant_owner: ForeignKey (Linked to User)
- admin: CharField
- item_name: CharField (Food name)
- item_description: CharField (Food description)
- item_price: Integer (Price)
- item_image: CharField (Image URL)
```

### ProfileModel
```python
- profile_username: OneToOneField (Linked to User)
- image: ImageField (Profile picture)
- location: CharField
- user_types: CharField (SELECT, RESTAURANT, CUSTOMER, ADMIN)
```

### LogHistoryModel
```python
- log_username: CharField (Username performing action)
- log_prod_code: Integer (Product code)
- log_item_name: CharField (Food item name)
- log_opration_type: CharField (CREATE, UPDATE, DELETE)
```

## 🔧 Admin Panel

Access the Django admin panel at `http://localhost:8000/admin/` with your superuser credentials to:
- Manage users and their profiles
- View and manage food items
- View operation logs
- Manage permissions and groups

## 🐛 Troubleshooting

### Issue: Port 8000 already in use
```bash
python manage.py runserver 8001
```

### Issue: Database errors
```bash
python manage.py migrate --run-syncdb
```

### Issue: Static files not loading
```bash
python manage.py collectstatic
```

### Issue: Image uploads not working
Ensure the `pictures/profile_pictures/` directory exists and has proper permissions.

## 📝 Development Notes

- The project uses both function-based and class-based views
- Django ORM is used for database operations
- User authentication is handled by Django's built-in authentication system
- Signals are used to automatically create user profiles on registration
- Images are stored locally in the project directory

## 🔒 Security Notes

⚠️ **Important**: The current `settings.py` has `DEBUG = True` and an insecure SECRET_KEY. Before deploying to production:
1. Set `DEBUG = False`
2. Generate a new SECRET_KEY
3. Add specific hosts to `ALLOWED_HOSTS`
4. Use environment variables for sensitive data
5. Set up proper HTTPS

## 📧 Support

For issues or questions, refer to the Django documentation: https://docs.djangoproject.com/

## 📄 License

This project is for educational purposes.

---

**Last Updated**: December 3, 2025
**Django Version**: 5.2.3
