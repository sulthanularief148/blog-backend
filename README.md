# Blog Backend

**Live:** API at [blog-backend-gamma-ten.vercel.app](https://blog-backend-gamma-ten.vercel.app)

**REST API for a personal developer blog: JWT-protected post management, SEO-friendly slugs, a newsletter list and automatic email notifications for new posts.**

![Node.js](https://img.shields.io/badge/Node.js-Express_4-339933?logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-mysql2-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel)

## Overview

This is the backend for Sulthanul Arief's personal blog. It is a small Express (ES modules) service on top of MySQL that serves published posts to the public site, lets a single admin create, edit and delete posts with a JWT, collects newsletter subscribers, and emails every subscriber when a new post goes live. It also writes and serves a `sitemap.xml` for search engines.

## Key features

- **Blog CRUD API**: public read endpoints (all posts, by id, by slug) and admin-only create, update and delete.
- **SEO slugs**: post slugs are generated from the title with `slugify` (lowercase, strict) and posts can be fetched by slug.
- **Rich post model**: title, description, long-form content, an array of image URLs (stored as JSON), author and category, with created / updated timestamps.
- **Single-admin authentication**: `POST /api/admin/login` checks credentials from environment variables and returns a JWT (2-hour expiry) used as a Bearer token.
- **Newsletter**: `POST /api/newsletter/subscribe` stores unique subscriber emails.
- **New-post email blast**: after a post is created, Nodemailer sends an HTML announcement to all subscribers (BCC, so addresses stay private) with the cover image, summary and a read-more link.
- **Sitemap**: generates `public/sitemap.xml` on start-up and serves it at `/sitemap.xml`, with `robots.txt` alongside.
- **Auto schema setup**: the `blogs` and `admin_users` tables are created on start-up if they do not exist.
- **Vercel-ready**: `vercel.json` routes all requests to `server.js` through `@vercel/node`.

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js (ES modules) |
| Framework | Express 4, CORS, body-parser |
| Database | MySQL via `mysql2/promise` connection pool |
| Auth | `jsonwebtoken` |
| Email | Nodemailer (SMTP, SSL) |
| Utilities | slugify, dotenv |
| Hosting | Vercel (`@vercel/node`) |

## Project structure

```
server.js                    # App entry: middleware, table init, sitemap, routes
config/
├── db.js                    # MySQL connection pool
└── initDB.js                # Creates blogs and admin_users tables
routes/
├── blogRoutes.js            # /api/blogs
├── adminRoutes.js           # /api/admin/login
├── newsletterRoutes.js      # /api/newsletter/subscribe
└── sitemap.js               # /sitemap.xml
controllers/                 # Blog and subscriber request handlers
models/                      # SQL queries for blogs and subscribers
middlewares/authMiddleware.js# Bearer JWT verification
utils/
├── generateSitemap.js       # Writes public/sitemap.xml
└── sendEmail.js             # New-post newsletter email
public/                      # sitemap.xml, robots.txt
vercel.json
```

## API reference

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| POST | `/api/admin/login` | No | Exchange admin username and password for a JWT |
| GET | `/api/blogs` | No | List all posts |
| GET | `/api/blogs/:id` | No | Get a post by id |
| GET | `/api/blogs/slug/:slug` | No | Get a post by slug |
| POST | `/api/blogs` | Bearer JWT | Create a post (single object or array) and notify subscribers |
| PUT | `/api/blogs/:id` | Bearer JWT | Update a post |
| DELETE | `/api/blogs/:id` | Bearer JWT | Delete a post |
| POST | `/api/newsletter/subscribe` | No | Subscribe an email address |
| GET | `/sitemap.xml` | No | XML sitemap |

## Getting started

### Prerequisites

- Node.js 18 or newer
- A MySQL database
- An SMTP mailbox for newsletter emails

### Install and run

```bash
git clone https://github.com/sulthanularief148/blog-backend.git
cd blog-backend
npm install
# create .env (see below)
npm start
```

The `blogs` and `admin_users` tables are created automatically. Two one-time additions are needed: the `subscribers` table, and the `date` column that the create and update queries write to (column type shown as an example):

```sql
CREATE TABLE IF NOT EXISTS subscribers (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

ALTER TABLE blogs ADD COLUMN date VARCHAR(50) NULL;
```

### Environment variables

| Variable | Description |
| --- | --- |
| `PORT` | Port the server listens on |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | MySQL connection |
| `JWT_SECRET` | Long random string used to sign admin tokens |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | The single admin login |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS` | SMTP server (SSL, e.g. port 465) for newsletter emails |

```env
PORT=5000
DB_HOST=localhost
DB_PORT=3306
DB_USER=blog_user
DB_PASSWORD=change-me
DB_NAME=blog
JWT_SECRET=replace-with-a-long-random-string
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change-me
EMAIL_HOST=smtp.example.com
EMAIL_PORT=465
EMAIL_USER=you@example.com
EMAIL_PASS=your-smtp-password
```

## Available scripts

| Command | What it does |
| --- | --- |
| `npm start` | Start the API (`node server.js`) |
| `npm run build` | No-op; there is no build step |

## Deployment

The repository includes `vercel.json`, which deploys `server.js` as a Vercel Node.js function and routes every path to it. Add the environment variables above in the Vercel project settings.

## License

ISC (as declared in `package.json`).

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
