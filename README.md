# Blog API Task

## 📦 Tech Stack
- PHP (Core)
- MySQL
- Postman (for API testing)

## 🚀 How to Run
1. Import `blog_api.sql` into phpMyAdmin or MySQL.
2. Place the `api` folder inside your server root (`htdocs` for XAMPP).
3. Test endpoints using Postman:
   - `GET /posts`
   - `GET /posts/{id}`
   - `POST /posts`
   - `PUT /posts/{id}`
   - `DELETE /posts/{id}`

## 🔐 Security
- Uses prepared statements
- Input data sanitized

## ✅ Features
- Basic CRUD operations
- Returns proper HTTP response codes
