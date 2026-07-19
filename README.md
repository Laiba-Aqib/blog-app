# 📝 Blog App

A blogging platform where users write posts and comment on each other's posts (with one-level
reply threads).

## Tech Stack

- **Backend:** Node.js, Express, MongoDB (Mongoose), JWT authentication, bcrypt password hashing
- **Frontend:** HTML, CSS, vanilla JavaScript (fetch API)

## Features

- Register / log in with JWT-based auth
- Create, edit, delete your own posts (title, content, tags, cover image)
- Like / unlike posts
- Comment on posts, and reply to comments (one level deep)
- Edit/delete your own comments
- Search posts by title, filter by tag
- "My Posts" page to manage everything you've written

## Collections

- `Users` — username, email, password (hashed), bio
- `Posts` — title, content, tags, coverImageUrl, author (ref), likes
- `Comments` — post (ref), author (ref), text, parentComment (ref, null for top-level)

## Project Structure

```
blog-app/
├── backend/
│   ├── config/db.js
│   ├── middleware/authMiddleware.js
│   ├── models/{User,Post,Comment}.js
│   ├── routes/{authRoutes,postRoutes,commentRoutes}.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
└── frontend/
    ├── css/style.css
    ├── js/api.js
    ├── index.html          # browse posts
    ├── login.html / register.html
    ├── post.html           # post detail, likes, comments/replies
    ├── create-post.html    # write / edit post
    └── my-posts.html       # manage your own posts
```

## Getting Started

### 1. Backend setup

```bash
cd backend
npm install
cp .env.example .env
# edit .env and set MONGO_URI and JWT_SECRET
npm run dev
```

The API runs on `http://localhost:5000` by default.

### 2. Frontend setup

Plain static HTML/CSS/JS — no build step.

```bash
cd frontend
npx serve .
# or just open index.html in your browser
```

If your backend runs on a different host/port, update `API_BASE` in `frontend/js/api.js`.

## API Endpoints

### Auth
| Method | Endpoint          | Description                | Auth |
|--------|--------------------|------------------------------|------|
| POST   | /api/auth/register | Register a new user         | No   |
| POST   | /api/auth/login    | Log in, receive JWT         | No   |
| GET    | /api/auth/me       | Get current user            | Yes  |

### Posts
| Method | Endpoint             | Description                    | Auth |
|--------|------------------------|----------------------------------|------|
| GET    | /api/posts             | List posts (search/tag filter)  | No   |
| GET    | /api/posts/mine        | Get your own posts              | Yes  |
| GET    | /api/posts/:id         | Get single post                 | No   |
| POST   | /api/posts             | Create a post                   | Yes  |
| PUT    | /api/posts/:id         | Update own post                 | Yes  |
| DELETE | /api/posts/:id         | Delete own post                 | Yes  |
| PUT    | /api/posts/:id/like    | Like / unlike a post            | Yes  |

### Comments
| Method | Endpoint                      | Description                            | Auth |
|--------|----------------------------------|-------------------------------------------|------|
| GET    | /api/comments/post/:postId       | List comments for a post                  | No   |
| POST   | /api/comments/post/:postId       | Add a comment or reply (parentComment id) | Yes  |
| PUT    | /api/comments/:id                | Edit own comment                          | Yes  |
| DELETE | /api/comments/:id                | Delete own comment                        | Yes  |

## Environment Variables (backend/.env)

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/blog_app
JWT_SECRET=replace_this_with_a_long_random_secret
JWT_EXPIRES_IN=7d
```
