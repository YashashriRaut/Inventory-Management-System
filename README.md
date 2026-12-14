# Inventory Management System

A lightweight web application for tracking and managing inventory items with a dashboard, category quantity chart, low-stock highlighting, and JSON-backed CRUD operations.

## Features

- **Session-Based Authentication**: Login and logout handled via PHP sessions (`newmen/login.php`, `newmen/logout.php`)
- **Inventory Dashboard**: Summary cards for total items, low-stock count (`quantity < 10`), and total inventory value
- **Category Visualization**: Bar chart showing item quantities grouped by category using Chart.js
- **CRUD Operations**: Add, edit, and delete inventory items via modals and JSON API endpoints (`newmen/api/`)
- **Search & Highlighting**: Real-time client-side search by name, category, or supplier, with low-stock color indicators (`< 5` in red, `< 10` in yellow) and automatic 30-second data refresh

## Tech Stack

### Frontend
- **HTML5**
- **Tailwind CSS** (via CDN)
- **JavaScript (ES6+)** (Fetch API & DOM manipulation)
- **Chart.js** (via CDN)

### Backend & Storage
- **PHP** (server-side pages, session management, and JSON API endpoints)
- **JSON** (`newmen/data.json` for storing inventory items and user credentials)

## Project Structure

```text
├── README.md
└── newmen/
    ├── index.php        # Home page
    ├── about.php        # About & tech stack page
    ├── login.php        # Login page
    ├── logout.php       # Session logout handler
    ├── dashboard.php    # Protected inventory dashboard & Chart.js UI
    ├── data.json        # Flat-file JSON data store (inventory & users)
    └── api/
        ├── fetch.php    # GET: Return all inventory items
        ├── add.php      # POST: Add a new inventory item
        ├── update.php   # POST: Update an existing item by ID
        └── delete.php   # GET: Delete an item by ID (?id=...)
```

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/YashashriRaut/Inventory-Management-System.git
   cd Inventory-Management-System/newmen
   ```

2. Start PHP's built-in development server (PHP 7.4+ / 8.x):
   ```bash
   php -S localhost:8000
   ```
   *(Alternatively, place the `newmen` folder inside your XAMPP/WAMP/Apache `htdocs` directory.)*

3. Open `http://localhost:8000` in your browser. Ensure `newmen/data.json` is writable by the web server so add/update/delete operations can save changes.
