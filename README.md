# CSE Motors | Full-Stack Automotive Web Application

CSE Motors is a full-stack automotive dealership web application built using Node.js, Express, EJS and PostgreSQL.

Originally developed as part of the CSE340 Backend Development course at BYU–Idaho, the application has been enhanced with a modern, responsive user interface and provides vehicle inventory management, user authentication, account management and customer review functionality.

## Live Application

https://cse340-fmql.onrender.com/

## Key Features

### Vehicle Inventory
- Dynamic vehicle classifications.
- Vehicle browsing by category.
- Detailed vehicle information, images, specifications and pricing.
- Inventory creation, modification and deletion functionality.
- Vehicle classification management.

### User Authentication and Account Management
- User registration and login.
- JWT-based authentication.
- Password hashing using bcrypt.
- Session management.
- Client, Employee and Administrator account roles.
- Account information and password management.

### Customer Reviews
- View vehicle reviews.
- Submit customer reviews.
- Edit and delete personal reviews.

### User Interface
- Modern automotive dealership design.
- Responsive layouts for desktop, tablet and mobile devices.
- Reusable EJS templates and partials.
- Dynamic navigation.
- Consistent form styling.
- Accessible navigation and keyboard focus indicators.

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | Backend web framework |
| EJS | Server-side template rendering |
| PostgreSQL | Relational database |
| HTML5 | Page structure |
| CSS3 | Responsive design and styling |
| JavaScript | Client-side functionality |
| JSON Web Tokens | User authentication |
| bcrypt | Password hashing |
| Express Validator | Input validation |
| PNPM | Package management |
| Git and GitHub | Version control |
| Render | Application and database hosting |

## Application Architecture

The application follows the Model-View-Controller (MVC) architectural pattern, separating database operations, business logic and user interface rendering.

| Directory | Responsibility |
|---|---|
| controllers/ | Application logic and request handling |
| models/ | PostgreSQL database operations |
| views/ | EJS page templates |
| views/partials/ | Reusable interface components |
| views/layouts/ | Shared application layout |
| routes/ | Express application routing |
| utilities/ | Shared functions, validation and middleware |
| database/ | Database connection and SQL scripts |
| public/ | Stylesheets, images and client-side JavaScript |
| server.js | Application entry point |

## Frontend Design

The frontend uses native CSS and server-rendered EJS templates without requiring additional frontend frameworks.

The original stylesheet is retained in `public/css/styles.css`, with the modernized design implemented in `public/css/redesign.css`.

The redesign focuses on responsive layouts, improved typography, visual consistency, accessibility and the reuse of existing application assets.

## Local Installation

### Prerequisites

- Node.js
- PNPM
- Git
- PostgreSQL database

### Clone the repository

    git clone https://github.com/LuthandoNgombane/cse340.git
    cd cse340

### Install dependencies

    pnpm install

### Configure environment variables

Create a `.env` file in the project root with the following variables:

    PORT=5500
    HOST=localhost
    NODE_ENV=production
    DATABASE_URL=your_postgresql_connection_string
    SESSION_SECRET=your_session_secret
    ACCESS_TOKEN_SECRET=your_access_token_secret

Use a PostgreSQL database initialized with the required application tables.

When connecting to a Render-hosted database from a local computer, use the external database connection URL.

Never commit environment variables or database credentials to version control.

### Start the development server

    pnpm run dev

Open the application at:

http://localhost:5500

### Start the production server

    pnpm start

## Deployment

The application is hosted on Render using a PostgreSQL database.

- Build command: `pnpm install`
- Start command: `pnpm start`
- Deployment branch: `main`

Environment variables are configured through the Render dashboard. A Render-hosted application can use the internal database connection URL when the database is accessible through Render's private network.

## Skills Demonstrated

- Full-stack web application development.
- Model-View-Controller architecture.
- Relational database design and integration.
- Server-side rendering.
- HTTP routing and middleware.
- Authentication and authorization.
- CRUD operations.
- Asynchronous JavaScript.
- Server-side input validation.
- Responsive web design.
- Git branching and pull request workflows.
- Cloud application deployment.

## Future Improvements

- Automated unit and integration testing.
- Enhanced vehicle search and filtering.
- Further security and authorization hardening.
- Improved database connection configuration.
- Performance and accessibility auditing.

## Developer

**Luthando Ngombane**

Software Development — BYU–Idaho

GitHub: https://github.com/LuthandoNgombane
