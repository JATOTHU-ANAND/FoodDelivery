# FoodDelivery - Django Food Delivery Platform

A Django-based food delivery web application with support for customer orders, restaurant management, and delivery tracking.

## 🚀 Features

- **Customer Portal**: Browse restaurants, place orders, track delivery
- **Restaurant Management**: Manage menu, view orders, update status
- **Admin Panel**: Comprehensive admin interface for platform management
- **Order Management**: Complete order processing and tracking system

## 📋 Project Structure

```
FoodDelivery/
├── food_delivery/       # Main project settings
├── accounts/            # User authentication and accounts
├── restaurants/         # Restaurant management app
├── restaurant_panel/    # Restaurant owner interface
├── orders/             # Order processing
├── admin_panel/        # Admin interface
└── myapp/              # Core application
```

## 🛠️ Technology Stack

- **Framework**: Django 5.2.6
- **Database**: SQLite3 (Development)
- **Python**: 3.x

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/JATOTHU-ANAND/FoodDelivery.git
   cd FoodDelivery
   ```

2. **Create virtual environment**
   ```bash
   python -m venv .venv
   ```

3. **Activate virtual environment**
   - Windows PowerShell:
     ```powershell
     .\.venv\Scripts\Activate.ps1
     ```
   - Windows CMD:
     ```cmd
     .\.venv\Scripts\activate.bat
     ```
   - Linux/Mac:
     ```bash
     source .venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Run migrations**
   ```bash
   python manage.py migrate
   ```

6. **Create superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Run development server**
   ```bash
   python manage.py runserver
   ```

8. **Access the application**
   - Open browser: http://127.0.0.1:8000/
   - Admin panel: http://127.0.0.1:8000/admin/

## 📝 Development

This project is in active development. Future features planned:
- Payment gateway integration
- Real-time order tracking
- Email notifications
- Restaurant reviews and ratings
- Mobile responsive design

## 👤 Author

**JATOTHU ANAND**
- Email: 23r91a1250@tkrec.ac.in
- GitHub: [@JATOTHU-ANAND](https://github.com/JATOTHU-ANAND)

## 📄 License

This project is open source and available for educational purposes.

---

**Note**: This is a learning project created as part of EDUNET training program.
