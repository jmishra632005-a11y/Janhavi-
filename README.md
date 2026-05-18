# 📝 CareerCoded Blog Management Platform

A full-stack Blog Management System built for the CareerCoded platform, where **Admins** can create and manage blog content, and **Users** can read, search, and like blogs.

---

## 🎯 Project Objective

The CareerCoded Blog Management Platform is a full-stack web application that streamlines the creation, management, and consumption of technical blog content. The platform serves two distinct types of users — administrators who manage content, and readers who consume and engage with it.

The system demonstrates real-world software engineering practices including:
- Role-Based Access Control (RBAC)
- RESTful API Design
- JWT Authentication
- Responsive UI Development
- MongoDB Database Modeling

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React.js | Component-based UI library for building dynamic single-page application |
| Tailwind CSS | Utility-first CSS framework for rapid, responsive styling |
| Axios | Promise-based HTTP client for API communication with JWT interceptors |
| React Router v6 | Client-side routing with support for protected/private routes |

### Backend
| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime environment for the server |
| Express.js | Minimal web framework for building REST API endpoints |
| MongoDB | NoSQL database storing users and blogs as JSON-like documents |
| Mongoose | Schema-based ODM for MongoDB with validation and query helpers |

### Authentication & Security
| Technology | Purpose |
|---|---|
| JWT (JSON Web Tokens) | Stateless authentication — token signed on login, verified on each request |
| bcrypt | Password hashing with salt rounds before storing in the database |

---

## 👤 User Roles

### Admin
Admins are privileged users with full control over platform content. They are created manually or via a database seed — they cannot self-register through the public flow. Upon login, an admin receives a JWT token containing `role: "admin"`, which is verified on every protected admin route.

**Admin Capabilities:**
- Secure login with JWT authentication
- Create new blogs (title, thumbnail, content, category, tags)
- Edit existing blogs to update any field
- Delete blogs that are outdated or irrelevant
- Publish / Unpublish blogs (controls public visibility)
- View admin dashboard with total blog count, total likes, and recent blogs

### User
Regular users interact with the public-facing side of the platform. Passwords are hashed with bcrypt before storage. After login, users receive a JWT token enabling like/unlike functionality.

**User Capabilities:**
- Register and login securely
- Browse all published blogs on the listings page
- Search blogs by keyword in titles or descriptions
- Filter blogs by category (e.g., JavaScript, Python, Career Tips)
- Read full blog articles on the single blog page
- Like / Unlike individual blogs (tracked per user)
- View liked blogs on their profile page

---

## 🔐 Authentication Module

The system uses **stateless JWT-based authentication**.

**How it works:**
1. User/Admin submits credentials (email + password)
2. Server validates credentials and signs a JWT with a secret key (expires in 7 days)
3. Token is returned to the client and stored in `localStorage`
4. Token is attached to every request via `Authorization: Bearer <token>` header
5. Server middleware decodes and verifies the token on protected routes

**Backend Middleware:**
- `authMiddleware` — Verifies JWT and attaches decoded user to `req.user`
- `adminMiddleware` — Checks `req.user.role === "admin"` before allowing admin routes

**Password Security:** bcrypt with 10 salt rounds — stored passwords are computationally infeasible to reverse-engineer even if the database is compromised.

---

## 📄 Blog Structure

Each blog document stored in MongoDB contains the following fields:

| Field | Type | Description |
|---|---|---|
| `title` | String | Concise headline for the blog post (required, max 150 chars) |
| `thumbnail` | String | URL to the blog's cover image shown on cards and detail page |
| `description` | String | Short summary (150–250 chars) shown on listing cards |
| `content` | String | Full article body (HTML format if rich text editor is used) |
| `author` | String | Display name of the blog writer (pulled from admin profile) |
| `category` | String | Classification label for filtering (e.g., "Web Development") |
| `tags` | Array | Keywords for discoverability (e.g., `["React", "Hooks"]`) |
| `likes` | Array | Array of User ObjectIds who liked the blog |
| `isPublished` | Boolean | Admin-controlled visibility toggle (default: `false`) |
| `createdAt` | Date | Auto-set by Mongoose `timestamps: true` |

---

## 🗂️ Pages

### Public / User Pages

**1. Home Page**
Displays a hero section with a platform tagline, featured/latest blogs section, and a CTA button to the full blog listing. Also shows top categories for quick filtering.

**2. Blogs Listing Page**
Responsive grid of blog cards with thumbnail, category badge, title, short description, like count, and a "Read More" button. Includes a search bar and category filter tabs. Supports pagination.

**3. Single Blog Page**
Renders the full blog including thumbnail, title, author name, creation date, category, tags, and complete article body. Authenticated users see a Like button with the current count. Unauthenticated users see a login prompt.

**4. Login / Register Page**
Tabbed form for new user registration (name, email, password) or existing user login. Shows real-time validation feedback. On success, stores JWT and redirects to the home page.

**5. User Profile Page**
Displays the logged-in user's name, email, and a grid of their liked blogs for easy revisit.

---

### Admin Pages

**1. Admin Login (`/admin/login`)**
Separate login form that authenticates against the admin role. Redirects non-admin tokens back to the user portal.

**2. Admin Dashboard**
Landing page after admin login showing stat cards: Total Blogs, Total Likes, Published vs. Unpublished count, and the 5 most recently created blogs with quick action buttons.

**3. Create Blog Page**
Form with inputs for all blog fields. Content field uses a rich text editor (React Quill / TipTap). Thumbnail URL input previews the image in real-time. On submit, sends `POST /api/blogs` with JWT token attached.

**4. Edit Blog Page**
Pre-populated with existing blog data fetched by ID. Allows the admin to modify any field. On save, sends `PUT /api/blogs/:id`.

**5. Manage Blogs Page**
Data table listing all blogs (published and unpublished) with columns for title, category, status, likes, and date. Each row has Edit, Delete, and Publish/Unpublish action buttons.

---

## 🔌 API Documentation

All API responses follow a consistent JSON structure:
```json
{
  "success": true,
  "data": { },
  "message": "Operation successful"
}
```

### Authentication APIs

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register a new user. Accepts `{ name, email, password }`. Validates email uniqueness, hashes password, returns JWT. |
| POST | `/api/auth/login` | Public | Login existing user. Accepts `{ email, password }`. Returns JWT with user role. |
| POST | `/api/admin/login` | Public | Login admin. Same as user login but additionally verifies `role === "admin"`. |

### Blog APIs

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/blogs` | Public | Returns all published blogs. Supports query params: `?category=React`, `?search=hooks`, `?page=1&limit=10` |
| GET | `/api/blogs/:id` | Public | Returns a single blog by its MongoDB ObjectId. |
| POST | `/api/blogs` | Admin Only | Creates a new blog document. Accepts all blog fields in request body. |
| PUT | `/api/blogs/:id` | Admin Only | Updates an existing blog's fields. |
| DELETE | `/api/blogs/:id` | Admin Only | Permanently removes the blog document. |

### Like APIs

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/blogs/:id/like` | User Auth Required | Adds the authenticated user's ID to the blog's `likes` array and the blog's ID to the user's `likedBlogs` array. Prevents duplicate likes. |
| DELETE | `/api/blogs/:id/unlike` | User Auth Required | Removes the user's ID from both the blog's `likes` array and the user's `likedBlogs` array. |

---

## 🗄️ Database Design

### User Schema
```js
const userSchema = new mongoose.Schema({
  name:       { type: String, required: true, trim: true },
  email:      { type: String, required: true, unique: true, lowercase: true },
  password:   { type: String, required: true, minlength: 6 },
  role:       { type: String, enum: ["user", "admin"], default: "user" },
  likedBlogs: [{ type: mongoose.Schema.Types.ObjectId, ref: "Blog" }]
}, { timestamps: true });
```

### Blog Schema
```js
const blogSchema = new mongoose.Schema({
  title:       { type: String, required: true, trim: true },
  thumbnail:   { type: String, required: true },
  description: { type: String, required: true, maxlength: 300 },
  content:     { type: String, required: true },
  author:      { type: String, required: true },
  category:    { type: String, required: true },
  tags:        [{ type: String }],
  likes:       [{ type: mongoose.Schema.Types.ObjectId, ref: "User" }],
  isPublished: { type: Boolean, default: false }
}, { timestamps: true });
```

**Relationship Design:** The `likes` field on Blog stores User ObjectIds, and `likedBlogs` on User stores Blog ObjectIds — a bidirectional reference that efficiently supports both "who liked this blog" and "what blogs did this user like" queries without additional joins.

---

## 📁 Folder Structure

```
careercoded-blog/
│
├── client/                         # React Frontend
│   └── src/
│       ├── components/             # Reusable UI components
│       │   ├── Navbar.jsx
│       │   ├── BlogCard.jsx
│       │   ├── Footer.jsx
│       │   ├── Spinner.jsx
│       │   └── ProtectedRoute.jsx
│       │
│       ├── pages/                  # Full page components
│       │   ├── Home.jsx
│       │   ├── BlogList.jsx
│       │   ├── BlogDetail.jsx
│       │   ├── Login.jsx
│       │   ├── Register.jsx
│       │   ├── UserProfile.jsx
│       │   ├── AdminDashboard.jsx
│       │   ├── CreateBlog.jsx
│       │   ├── EditBlog.jsx
│       │   └── ManageBlogs.jsx
│       │
│       ├── services/               # Axios API call functions
│       │   ├── authService.js
│       │   └── blogService.js
│       │
│       ├── hooks/                  # Custom React hooks
│       └── context/
│           └── AuthContext.jsx     # Global auth state (user, token, login/logout)
│
├── server/                         # Node.js + Express Backend
│   ├── models/
│   │   ├── User.js                 # Mongoose User schema
│   │   └── Blog.js                 # Mongoose Blog schema
│   │
│   ├── controllers/
│   │   ├── authController.js       # Register, login logic
│   │   └── blogController.js       # CRUD + like/unlike logic
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── adminRoutes.js
│   │   └── blogRoutes.js
│   │
│   ├── middleware/
│   │   ├── authMiddleware.js       # Verify JWT token
│   │   └── adminMiddleware.js      # Check admin role
│   │
│   ├── config/
│   │   └── db.js                   # MongoDB connection via Mongoose
│   │
│   └── utils/                      # Helper functions
│
├── .env                            # Environment variables (never commit this)
├── .gitignore
└── README.md
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Node.js v18+
- MongoDB (local or MongoDB Atlas)
- npm or yarn

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/careercoded-blog.git
cd careercoded-blog
```

### 2. Setup Backend
```bash
cd server
npm install
```

Create a `.env` file in the `server/` directory:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
```

Start the backend server:
```bash
npm run dev
```

### 3. Setup Frontend
```bash
cd client
npm install
npm run dev
```

### 4. Seed Admin User
To create an admin account, run the seed script (or manually insert into MongoDB):
```bash
node server/utils/seedAdmin.js
```

---

## 🌍 Environment Variables

| Variable | Description | Example |
|---|---|---|
| `PORT` | Backend server port | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb+srv://user:pass@cluster.mongodb.net/careercoded` |
| `JWT_SECRET` | Secret key for signing JWT tokens | `my_super_secret_key_123` |

> ⚠️ Never commit your `.env` file. It is listed in `.gitignore`.

---

## ✅ Validation & Security

### Frontend Validation
- Required fields show error messages if submitted empty
- Email fields validated with regex pattern
- Password fields enforce a minimum length of 6 characters
- Duplicate email caught from API response and shown as a field-level error

### Backend Validation
- Mongoose schema validators enforce `required`, `minlength`, `maxlength`, and `enum` at the database layer
- Acts as a second line of defense even if frontend is bypassed

### Security Measures
- Passwords hashed with bcrypt (10 salt rounds)
- JWTs signed with a secret key stored in `.env` (never hardcoded)
- All admin routes protected by both `authMiddleware` and `adminMiddleware`
- `.env` file listed in `.gitignore`
- Sensitive fields excluded from API responses using `.select("-password")`

---

## 🎨 UI Design Principles

- **Blog Cards** — Rounded card with fixed-height thumbnail, category badge (colored pill), bold title, 2-line truncated description, like count, and "Read More" button
- **Admin Dashboard** — Fixed sidebar navigation with stat cards and blog management table with inline action buttons
- **Responsive Layout** — Tailwind's `sm:`, `md:`, `lg:` prefixes used throughout; navbar collapses to hamburger menu on mobile; forms are full-width on small screens and centered cards on large screens
- **Grid Layout** — 3 columns on desktop, 2 on tablet, 1 on mobile

---

## 🚀 Deployment

- **Frontend:** Deploy on [Vercel](https://vercel.com) or [Netlify](https://netlify.com)
- **Backend:** Deploy on [Render](https://render.com) or [Railway](https://railway.app)
- **Database:** Use [MongoDB Atlas](https://www.mongodb.com/atlas) for cloud database

> Deploy frontend and backend separately. Update the Axios base URL in `client/src/services/` to point to your deployed backend URL.

---

## ✨ Bonus Features Implemented

- [ ] Rich Text Editor (React Quill / TipTap)
- [ ] Dark Mode
- [ ] Comments Section
- [ ] Bookmark Feature
- [ ] Blog Recommendations
- [ ] Image Upload with Cloudinary
- [ ] Pagination / Infinite Scrolling
- [ ] Draft Saving

---

## 📊 Evaluation Criteria

| Criteria | Marks |
|---|---|
| UI/UX Design | 15 |
| Authentication | 15 |
| CRUD Functionality | 25 |
| Database Design | 10 |
| API Structure | 10 |
| Code Quality | 10 |
| Responsiveness | 5 |
| Bonus Features | 10 |
| **Total** | **100** |

---

## 📚 Learning Outcomes

By completing this project, you will learn:
- Full Stack Development (React + Node + MongoDB)
- REST API Design and Implementation
- JWT Authentication & Authorization
- Role-Based Access Control (RBAC)
- Database Modeling with Mongoose
- State Management using React Context
- Deployment of frontend and backend separately

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📃 License

This project is built as part of the CareerCoded Full Stack Development assignment.

---

> Built with ❤️ for CareerCoded
