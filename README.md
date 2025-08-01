# Product Management System

A comprehensive Product Management System built with PHP, designed to streamline product cataloging, inventory management, and workflow for businesses of all sizes.

## 🚀 Features

- Product catalog creation and management
- Inventory tracking and reporting
- User authentication and management
- Category and supplier management
- Order processing and status updates
- Responsive, user-friendly web interface

## 🛠️ Tech Stack

- **Backend:** PHP (Core PHP)
- **Database:** MySQL
- **Server:** XAMPP (Apache + MySQL)
- **Frontend:** HTML, CSS, JavaScript, Bootstrap

## 📦 Installation & Setup

### Prerequisites

- XAMPP installed (includes Apache, MySQL, PHP)
- Web browser (Chrome, Firefox, etc.)

### Steps

1. **Clone or Download the Repository**
   ```bash
   git clone https://github.com/Adarsh01302/Product-Management-System.git
   ```
2. **Move Project to XAMPP Directory**
   - Copy the project folder to `C:\xampp\htdocs\` (Windows) or `/opt/lampp/htdocs/` (Linux/Mac).

3. **Create the Database**
   - Start XAMPP and run Apache & MySQL.
   - Open phpMyAdmin (`http://localhost/phpmyadmin`).
   - Create a new database (e.g., `product_management`).
   - Import the included SQL file (if provided) to set up tables.

4. **Configure Database Connection**
   - Open the project.
   - Update database credentials in the config file (e.g., `config.php`):
     ```php
     $db_host = "localhost";
     $db_user = "root";
     $db_pass = "";
     $db_name = "product_management";
     ```

5. **Access the App**
   - Open your browser and go to:  
     `http://localhost/Product-Management-System/`

## 💻 Usage

- Log in as admin or user.
- Add, edit, or delete products, categories, and suppliers.
- Track inventory and manage stock levels.
- Process orders and update statuses.
- Generate reports and analytics.

## 🤝 Contributing

Contributions are welcome!  
Fork the repo, make changes, and create a pull request.

## 📄 License

Open-source project.  
Feel free to use, modify, and distribute for personal or commercial purposes.

## 📬 Contact

- **Author:** [Adarsh01302](https://github.com/Adarsh01302)

---

Enjoy efficient product management with this PHP-based system!
