# SkillSwap

**Learn something new. Share what you know.**

SkillSwap is a peer-to-peer learning platform where people can offer skills, find others to learn from, and arrange skill-swapping sessions.

> **Project status:** Local development project — not deployed yet.

## Demo and Screenshots

SkillSwap is not deployed yet, so there is no live demo link. These screenshots are from the project walkthrough video; member names have been anonymized.

### Member Dashboard

![SkillSwap member dashboard with suggested skill matches](docs/images/dashboard.jpg)

### Active Skill Swaps

![Active teaching and learning swaps with scheduling and messaging actions](docs/images/active-swaps.jpg)

### Skill Moderation

![Moderator queue for reviewing and approving submitted skills](docs/images/skill-moderation.jpg)

### How It Works

```mermaid
flowchart LR
    A[Create a profile] --> B[Add skills to teach and learn]
    B --> C[Find people and matching skills]
    C --> D[Request a skill swap]
    D --> E[Chat and schedule a session]
    E --> F[Complete the swap and leave a review]
```

## What You Can Do

- Create an account and list skills you can teach or want to learn.
- Discover suggested matches and browse other members.
- Request, manage, and schedule skill-swap sessions.
- Message other members and review completed sessions.
- Use moderator tools to review skills, with separate admin features for user management.

## Built With

- PHP and MySQL (using MySQLi)
- Bootstrap 5 and custom CSS
- JavaScript and Font Awesome

## Run Locally

### Requirements

- [XAMPP](https://www.apachefriends.org/) or another local PHP and MySQL environment
- A web browser

### Setup

1. Place the project in your web server's document root as `projecttrial3` (for XAMPP, this is usually `C:\xampp\htdocs\projecttrial3`).
2. Start Apache and MySQL from the XAMPP Control Panel.
3. In phpMyAdmin, create an empty database named `skillswap_db`.
4. If your local MySQL credentials differ from the defaults, update the connection settings in [`config/db.php`](config/db.php).
5. Open `http://localhost/projecttrial3/setup_database.php` once to create the tables, views, and sample skill categories.
6. Visit `http://localhost/projecttrial3/` and register an account to get started.

> **Important:** The database schema drops existing SkillSwap tables before creating them. Run setup only against a new or disposable database; running it again can erase existing data. Keep setup scripts local and never expose them on a public server. The optional `create_accounts.php` helper creates development admin and moderator accounts with hard-coded credentials, so do not run it in production.

## Main Areas

| Area | Purpose |
| --- | --- |
| `auth/` | Registration, login, and logout |
| `user/` | Member dashboard, profiles, skills, browsing, and messages |
| `sessions/` | Swap requests, session management, scheduling, and reviews |
| `moderator/` | Skill approval tools |
| `admin/` | Admin dashboard and user management |
| `database_schema.sql` | Database tables and sample categories |
| `database_queries.sql` | Database views and procedures |

## Contributing

For changes or bug reports, open an issue or pull request with a short description of the problem and how you tested the change.
