# NestJS Boilerplate

This is a robust and scalable boilerplate for building server-side applications with [NestJS](https://nestjs.com/). It comes pre-configured with essential tools and best practices to jumpstart your development.

## 🚀 Features

- **Database**: Integrated with [Prisma ORM](https://www.prisma.io/) for type-safe database access (MySQL by default).
- **API Documentation**: Auto-generated API documentation using [Swagger](https://swagger.io/).
- **Validation**: Global request validation using `class-validator` and `class-transformer`.
- **Standardized Responses**: Global interceptor to ensure consistent API response structure.
- **Error Handling**: Global exception filter for centralized error management.
- **Configuration**: Environment variable management using `@nestjs/config`.
- **Linting & Formatting**: Pre-configured with ESLint and Prettier.

## 🛠 Tech Stack

- [NestJS](https://nestjs.com/) - A progressive Node.js framework.
- [Prisma](https://www.prisma.io/) - Next-generation Node.js and TypeScript ORM.
- [MySQL](https://www.mysql.com/) - Relational database management system.
- [Swagger](https://swagger.io/) - API documentation tool.

## 📋 Prerequisites

Before you begin, ensure you have met the following requirements:

- Node.js (v18 or later)
- npm or yarn or pnpm
- MySQL Database

## ⚙️ Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd nestjs-boilerplate
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Environment Setup:**
    Copy the example environment file and update it with your configuration:
    ```bash
    cp .env.example .env
    ```
    
    Open `.env` and configure your database connection:
    ```env
    PORT=3000
    DATABASE_URL="mysql://user:password@localhost:3306/dbname"
    ```

4.  **Database Setup:**
    Run the Prisma migrations to create tables in your database:
    ```bash
    npx prisma migrate dev --name init
    ```

## ▶️ Running the App

```bash
# development
npm run start

# watch mode (recommended for development)
npm run start:dev

# production mode
npm run start:prod
```

## 📚 API Documentation

Once the application is running, you can access the Swagger API documentation at:

http://localhost:3000/docs

## 🧪 Tests

```bash
# unit tests
npm run test

# e2e tests
npm run test:e2e

# test coverage
npm run test:cov
```

## 📂 Project Structure

```
src/
├── common/             # Shared resources
│   ├── constants/      # Constant values
│   ├── filters/        # Exception filters (Global error handling)
│   └── interceptors/   # Interceptors (Response formatting)
├── modules/            # Feature modules
│   └── users/          # Users module (Example CRUD)
├── prisma/             # Prisma configuration and service
└── main.ts             # Application entry point
```

## 📝 License

This project is private and unlicensed.
