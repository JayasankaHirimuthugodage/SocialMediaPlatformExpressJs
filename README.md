# Social Media Platform Express.js
**SE3040 – Application Frameworks**  
**Practical: Lab 06**

A RESTful backend API for a social media platform built using Express.js. This project was developed step-by-step for a lab assignment and follows SOLID development principles using ES6 modules.

## Features Included

- **RESTful API**: Full CRUD (Create, Read, Update, Delete) capability for social media posts.
- **In-Memory Storage**: Uses variables to manage state without needing an external database.
- **JWT Authentication**: Secure login endpoint that generates JSON Web Tokens to protect modification routes.
- **Image Uploads**: Integrated Multer to handle multipart/form-data for uploading post images securely.
- **Server-Side Templating**: Uses `express-handlebars` to dynamically generate an HTML webpage to view posts.
- **Pagination**: Supports query parameters (`?page=1&limit=5`) to slice and limit the posts array.

## Prerequisites
- **Node.js**: Ensure Node.js is installed on your machine.
- **Postman**: Recommended for properly testing the API endpoints and image uploads.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/JayasankaHirimuthugodage/SocialMediaPlatformExpressJs.git
   ```
2. Navigate into the directory and install dependencies:
   ```bash
   cd SocialMediaPlatformExpressJs
   npm install
   ```

## Running the Server

To start the server with live-reloading (for development):
```bash
npm run dev
```

To start the server normally:
```bash
npm start
```
The server will be available at `http://localhost:3000`. If you visit it in your browser, you will see the Handlebars-rendered Home Page.

## API Documentation

### Public Endpoints
- `GET /api/posts` : Retrieve all posts. Supports pagination (`?page=1&limit=5`).
- `GET /api/posts/:id` : Retrieve a specific post by its ID.

### Authentication
- `POST /api/auth/login` : Login with username `admin` and password `password123` to receive a Bearer token.

### Protected Endpoints (Requires Headers -> `Authorization: Bearer <token>`)
- `POST /api/posts` : Create a new post. (Use `multipart/form-data` in Postman to upload an `image`).
- `PUT /api/posts/:id` : Update an existing post.
- `DELETE /api/posts/:id` : Delete a specific post.
