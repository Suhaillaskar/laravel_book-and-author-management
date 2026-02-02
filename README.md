# Book and Author Management System

A comprehensive Laravel-based application for managing books and authors with a clean, modern interface.

## Features

- **Author Management**
  - Create, read, update, and delete authors
  - Store author information including name, email, biography, birth date, and nationality
  - View all books by a specific author
  - Author listing with book count

- **Book Management**
  - Create, read, update, and delete books
  - Store detailed book information (title, ISBN, published date, pages, language, description, price)
  - Associate books with authors
  - Card-based book listing with search and filter options

- **Relationships**
  - One-to-many relationship between authors and books
  - Cascade deletion (deleting an author deletes their books)

- **User Interface**
  - Responsive Bootstrap 5 design
  - Clean and modern interface
  - Mobile-friendly layout
  - Success/error message notifications
  - Form validation with error displays

## Requirements

- PHP >= 8.1
- Composer
- MySQL >= 5.7 or MariaDB >= 10.3
- Node.js & NPM (optional, for asset compilation)

## Installation

1. **Clone or extract the project**
   ```bash
   cd book-management-system
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Create environment file**
   ```bash
   cp .env.example .env
   ```

4. **Generate application key**
   ```bash
   php artisan key:generate
   ```

5. **Configure database**
   
   Edit the `.env` file and update the database credentials:
   ```
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=book_management
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

6. **Create the database**
   
   Create a MySQL database named `book_management`:
   ```sql
   CREATE DATABASE book_management;
   ```

7. **Run migrations**
   ```bash
   php artisan migrate
   ```

8. **Seed the database (optional)**
   
   If you want to populate the database with sample data:
   ```bash
   php artisan db:seed
   ```

9. **Start the development server**
   ```bash
   php artisan serve
   ```

10. **Access the application**
    
    Open your browser and visit: `http://localhost:8000`

## Project Structure

```
book-management-system/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       ├── AuthorController.php
│   │       └── BookController.php
│   └── Models/
│       ├── Author.php
│       └── Book.php
├── database/
│   └── migrations/
│       ├── 2024_01_01_000001_create_authors_table.php
│       └── 2024_01_01_000002_create_books_table.php
├── resources/
│   └── views/
│       ├── layouts/
│       │   └── app.blade.php
│       ├── authors/
│       │   ├── index.blade.php
│       │   ├── create.blade.php
│       │   ├── edit.blade.php
│       │   └── show.blade.php
│       └── books/
│           ├── index.blade.php
│           ├── create.blade.php
│           ├── edit.blade.php
│           └── show.blade.php
└── routes/
    └── web.php
```

## Database Schema

### Authors Table
- `id` - Primary key
- `name` - Author's full name
- `email` - Author's email (unique)
- `bio` - Author's biography (text)
- `birth_date` - Author's birth date
- `nationality` - Author's nationality
- `timestamps` - Created at, Updated at

### Books Table
- `id` - Primary key
- `title` - Book title
- `author_id` - Foreign key to authors table
- `isbn` - International Standard Book Number (unique)
- `published_date` - Publication date
- `pages` - Number of pages
- `language` - Book language
- `description` - Book description (text)
- `price` - Book price (decimal)
- `timestamps` - Created at, Updated at

## Usage

### Managing Authors

1. Navigate to "Authors" in the navigation menu
2. Click "Add New Author" to create a new author
3. Fill in the author details and click "Create Author"
4. View author details by clicking on their name
5. Edit or delete authors using the action buttons

### Managing Books

1. Navigate to "Books" in the navigation menu
2. Click "Add New Book" to create a new book
3. Select an author from the dropdown (or create a new one)
4. Fill in the book details and click "Create Book"
5. View book details by clicking on the book title
6. Edit or delete books using the action buttons

## Features in Detail

### Validation
- All forms include comprehensive validation
- Required fields are marked with an asterisk (*)
- Real-time error messages display below form fields
- Prevents duplicate emails for authors
- Prevents duplicate ISBNs for books

### Relationships
- Authors can have multiple books
- Books belong to one author
- Deleting an author cascades to their books
- Author profile shows all their books

### Responsive Design
- Works on desktop, tablet, and mobile devices
- Bootstrap 5 grid system
- Touch-friendly buttons and navigation
- Optimized card layouts

## Technologies Used

- **Backend**: Laravel 10.x
- **Frontend**: Bootstrap 5, Bootstrap Icons
- **Database**: MySQL
- **Template Engine**: Blade
- **Architecture**: MVC (Model-View-Controller)

## Development

### Running Tests
```bash
php artisan test
```

### Clearing Cache
```bash
php artisan cache:clear
php artisan config:clear
php artisan view:clear
```

### Database Reset
```bash
php artisan migrate:fresh --seed
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a pull request

## License

This project is open-source and available under the MIT License.

## Support

For issues, questions, or contributions, please create an issue in the repository.

## Screenshots

### Books List
Displays all books in a card-based layout with quick access to view, edit, and delete options.

### Author Profile
Shows author details along with all their published books.

### Add/Edit Forms
Clean, validated forms for creating and updating authors and books.

## Future Enhancements

- Search and filter functionality
- Book cover image uploads
- Export data to PDF/Excel
- Advanced reporting and statistics
- User authentication and roles
- Book categories/genres
- Reviews and ratings system
- Inventory tracking
