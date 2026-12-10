# Library Management System (Java)

A course project modelling a university library: books held on shelves or out on loan, student and employee library cards with different borrowing limits, reservations, and fine rules. Data is stored in MySQL and accessed through JDBC DAO classes. A small servlet/JSP login page is in `WebLibrary/`.

## Layout

| Folder | Contents |
|---|---|
| `Entity/` | Domain objects: books (inside/outside), shelf, borrowed and reserved books, students, employees, librarian, manager, library cards |
| `class/` | Library-card and book classes with borrowing rules (max number, max time, remaining quota) |
| `interface/` | Interfaces for books, library cards, library users and fine rules |
| `DAO/` | JDBC data-access classes (MySQL) for books, cards, students, employees, librarians and fine rules |
| `mapping/` | Table-to-object mapping classes |
| `Execute/` | Console entry points that exercise borrowing, returning and reserving for each user type |
| `WebLibrary/` | Servlet (`LoginServlet`) and `login.jsp` web front end |

## Setup

1. Create a MySQL database named `my_library`.
2. Set the JDBC URL, user and password in the `DBUtil` / DAO connection code.
3. Add the MySQL Connector/J jar to the classpath, compile, and run one of the `Execute/*` classes.

## Known limitations

- No build file (Maven/Gradle); some public class names differ from their file names and package declarations are mixed (`my_library`, `my_library.DAO`, `DAO`), so the sources need tidying before they compile as one project.
- Naming mixes `snake_case` and `PascalCase`.
