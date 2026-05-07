# 📚 Bookshelf API

A RESTful API for managing a bookshelf collection. Built with **Express.js** and uses in-memory storage for book data.

## 🚀 Features

- **Create** — Add a new book with validation
- **Read** — Get all books or a specific book by ID
- **Update** — Edit book details with validation
- **Delete** — Remove a book by ID
- **Filter** — Query books by name, reading status, or finished status

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Node.js** | Runtime environment |
| **Express.js** | Web framework |
| **nanoid** | Unique ID generation |
| **nodemon** | Development auto-reload |
| **ESLint** | Code linting |

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/USERNAME/bookshelf-api.git

# Navigate to project directory
cd bookshelf-api

# Install dependencies
npm install
```

## ▶️ Usage

```bash
# Development (with auto-reload)
npm run start-dev

# Production
npm start
```

The server will run at `http://localhost:9000`

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/books` | Add a new book |
| `GET` | `/books` | Get all books |
| `GET` | `/books/:bookId` | Get a book by ID |
| `PUT` | `/books/:bookId` | Update a book by ID |
| `DELETE` | `/books/:bookId` | Delete a book by ID |

### Query Parameters (GET /books)

| Parameter | Value | Description |
|---|---|---|
| `name` | string | Filter books by name (case-insensitive) |
| `reading` | `0` or `1` | Filter by reading status |
| `finished` | `0` or `1` | Filter by finished status |

### Request Body (POST & PUT)

```json
{
  "name": "Book Title",
  "year": 2026,
  "author": "Author Name",
  "summary": "Book summary",
  "publisher": "Publisher Name",
  "pageCount": 300,
  "readPage": 150,
  "reading": true
}
```

## 📂 Project Structure

```
bookshelf-api/
├── src/
│   ├── server.js      # Server entry point
│   ├── routes.js      # API route definitions
│   ├── handler.js     # Request handlers (CRUD logic)
│   └── books.js       # In-memory book storage
├── package.json
├── eslint.config.mjs
└── README.md
```
