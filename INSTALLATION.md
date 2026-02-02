# Quick Installation Guide

## Prerequisites
- PHP 8.1 or higher
- Composer
- MySQL 5.7 or higher
- Web server (Apache/Nginx) or use Laravel's built-in server

## Step-by-Step Installation

### 1. Install Dependencies
```bash
composer install
```

### 2. Environment Setup
```bash
# Copy the example environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### 3. Database Configuration
Edit the `.env` file and configure your database:
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=book_management
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### 4. Create Database
Create a new MySQL database:
```sql
CREATE DATABASE book_management CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5. Run Migrations
```bash
php artisan migrate
```

### 6. Seed Database (Optional)
To populate with sample data:
```bash
php artisan db:seed
```

### 7. Start the Server
```bash
php artisan serve
```

### 8. Access the Application
Open your browser and navigate to:
```
http://localhost:8000
```

## Default Sample Data
After seeding, you'll have:
- 4 Authors (J.K. Rowling, George R.R. Martin, J.R.R. Tolkien, Stephen King)
- 8 Books (2 books per author)

## Common Issues

### Issue: "Base table or view not found"
**Solution**: Make sure you've run the migrations:
```bash
php artisan migrate
```

### Issue: "Access denied for user"
**Solution**: Check your database credentials in the `.env` file

### Issue: "Key too long error"
**Solution**: This is usually a MySQL version issue. Make sure you're using MySQL 5.7.7 or higher

## Production Deployment

For production deployment, additional steps are required:

1. Set `APP_ENV=production` in `.env`
2. Set `APP_DEBUG=false` in `.env`
3. Run `php artisan config:cache`
4. Run `php artisan route:cache`
5. Run `php artisan view:cache`
6. Set proper file permissions
7. Configure your web server (Apache/Nginx)

## Support
For issues or questions, please refer to the main README.md file.
