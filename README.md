# User Management System

A Spring Boot REST API with JWT login and role-based access control. Users register and log in to get a token, and what they can do after that depends on their role: USER, MANAGER or ADMIN.

## What it does

- Register and log in. Passwords are hashed with BCrypt.
- Every request is checked by a JWT filter. There are no server-side sessions.
- Managers can assign tasks to users, and users can only see their own tasks.
- Admins can create, view, update and delete users.
- The three roles are created automatically the first time the app starts.

## Tech stack

Java, Spring Boot, Spring Security, JWT, JPA and Hibernate, MySQL, Maven. Endpoints were tested with Postman.

## Running it locally

You need JDK 21 and a MySQL server. XAMPP works fine.

1. Start MySQL and create an empty database:
   ```sql
   CREATE DATABASE user_management;
   ```
2. `src/main/resources/application.properties` assumes MySQL on `localhost:3306` with user `root` and no password, which is the XAMPP default. Change it if yours is different.
3. Start the app:
   ```bash
   ./mvnw spring-boot:run
   ```
   On Windows use `mvnw.cmd spring-boot:run`. The tables are created for you.
4. The API is now running at `http://localhost:8080`.

The JWT secret in the properties file is only a placeholder for local use. To use your own, set a `JWT_SECRET` environment variable before starting the app. It should be at least 64 characters.

## Trying it in Postman

Register a user:

```
POST http://localhost:8080/api/auth/register
{
  "name": "Test User",
  "email": "test@example.com",
  "password": "123456"
}
```

Log in:

```
POST http://localhost:8080/api/auth/login
{
  "email": "test@example.com",
  "password": "123456"
}
```

The response contains a JWT. For every other request, add it as a header:

```
Authorization: Bearer <your token>
```

## Endpoints

| Method | Endpoint | Who can call it | What it does |
|--------|----------|-----------------|--------------|
| POST | `/api/auth/register` | Anyone | Creates an account with the USER role |
| POST | `/api/auth/login` | Anyone | Returns a JWT |
| GET | `/api/user/profile` | USER | Your own profile |
| GET | `/api/user/tasks` | USER | Tasks assigned to you |
| GET | `/api/manager/users` | MANAGER | Lists all users |
| GET | `/api/manager/tasks` | MANAGER | Lists all tasks |
| POST | `/api/manager/assign-task/{userId}` | MANAGER | Assigns a task to a user |
| GET | `/api/admin/users` | ADMIN | Lists all users |
| GET | `/api/admin/users/{id}` | ADMIN | Gets one user |
| POST | `/api/admin/users` | ADMIN | Creates a user |
| PUT | `/api/admin/users/{id}` | ADMIN | Updates a user's name and email |
| DELETE | `/api/admin/users/{id}` | ADMIN | Deletes a user |

To assign a task, send a body like this:

```
{ "description": "Prepare the weekly report" }
```

## Trying the manager and admin endpoints

Everyone who registers gets the USER role. To test the other two, give a user another role by adding a row to the `user_roles` table. Run `SELECT * FROM role;` first to see the exact role names, then:

```sql
INSERT INTO user_roles (user_id, role_id)
SELECT u.id, r.id FROM users u JOIN role r ON r.name = 'ADMIN'
WHERE u.email = 'test@example.com';
```

Log in again afterwards so the new token includes the new role.

## Project layout

```
src/main/java/com/example/usermanagement
  controller   REST endpoints (auth, user, manager, admin)
  dto          request and response objects
  entity       User, Role and Task
  repository   Spring Data JPA repositories
  security     JWT filter, token provider and security config
```
