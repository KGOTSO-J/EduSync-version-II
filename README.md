# EduSync

EduSync is a Java web application that connects university students with tutors
through one shared academic-support platform. Students can request
consultations, ask academic questions, download learning resources, review
tutors, and monitor their activity. Tutors can manage consultation requests,
answer student questions, upload learning material, and review student
feedback.

The application uses role-based dashboards so that students and tutors see the
tools relevant to their work. It is built as a Java EE 7 web application using
Servlets, JSP, JDBC, MySQL/MariaDB, and Apache Tomcat.

## Project purpose

Academic support is often spread across email, messaging applications, file
shares, and informal conversations. This makes it difficult for students to
track their questions and consultation requests, and it makes it difficult for
tutors to organise resources and student needs.

EduSync brings these activities together in a single browser-based system. Its
main goals are to:

- give students a clear place to request and track academic support;
- help tutors organise bookings, questions, and learning materials;
- preserve a history of student and tutor activity;
- make shared learning resources easy to find and download;
- collect constructive student feedback; and
- provide a simple, responsive interface for the learning community.

## Main features

### Student features

- Create an account and sign in as a student.
- View a personalised student dashboard.
- Book a tutor consultation by selecting a date, time, and reason.
- View consultation history and the current status of every booking.
- Ask academic questions and view tutor answers.
- Browse and download learning resources uploaded by tutors.
- Submit a one-to-five-star tutor review with written feedback.
- View notifications.
- View and update profile details and password.
- Sign out securely by invalidating the current session.

### Tutor features

- Create an account and sign in as a tutor.
- View a personalised tutor dashboard.
- Review pending consultation requests.
- Confirm, reject, or complete consultation bookings.
- View unanswered student questions and publish answers.
- Upload learning resources to the shared library.
- View uploaded resources and previously published answers.
- View student ratings, comments, and the average rating.
- View notifications.
- View and update profile details and password.

## Technology stack

| Area | Technology |
|---|---|
| Language | Java 8 |
| Web platform | Java EE 7 Web / Servlet 3.1 |
| Server-side UI | JSP and JSP fragments |
| Backend | Java Servlets and JDBC |
| Database | MySQL or MariaDB |
| JDBC driver | MySQL Connector/J 9.3.0 |
| Application server | Apache Tomcat 9 |
| Build system | Apache Ant through a NetBeans project |
| Frontend | HTML5, CSS, and JavaScript |
| IDE metadata | Apache NetBeans |

## Application architecture

The runnable application follows a simple layered structure:

1. JSP pages render the interface and display database-backed information.
2. Java Servlets validate form submissions and control application actions.
3. `DBConnection` creates JDBC connections to MySQL/MariaDB.
4. The database stores accounts, bookings, resources, reviews, notifications,
   questions, and answers.
5. `AppUser` is stored in the HTTP session after a successful login and is used
   for role and ownership checks.

The primary deployable application is `EduSyncWebApp`. The repository also
contains `EduSyncEJB`, an EJB/JPA module configured for a JTA data source. The
current Tomcat WAR does not depend on that EJB module; it uses JDBC directly.
The EJB module is therefore optional and is more suitable for future deployment
to a full Jakarta/Java EE application server such as GlassFish or Payara.

## Database model

The `edusync_db` database contains these tables:

| Table | Purpose |
|---|---|
| `app_user` | Student and tutor accounts |
| `tutorial_booking` | Consultation requests and their statuses |
| `academic_content` | Metadata and paths for tutor-uploaded resources |
| `review` | Student ratings and written feedback |
| `notification` | Messages associated with a user |
| `question` | Questions submitted by students |
| `answer` | Answers published by tutors |

Important relationships include:

- a user can create many bookings;
- a tutor can upload many learning resources;
- a student can submit many reviews;
- a user can receive many notifications;
- a student can ask many questions; and
- a question can have tutor answers.

Foreign keys preserve these relationships. The supplied SQL script can be run
more than once: tables are created only when missing and development users are
inserted or updated.

## Repository structure

```text
Edusync-main/
|-- README.md
|-- database/
|   |-- README.md
|   |-- edusync_mysql.sql
|   `-- sample-learning-resource.txt
|-- EduSyncWebApp/
|   |-- build.xml
|   |-- dist/
|   |   `-- EduSyncWebApp.war
|   |-- nbproject/
|   |-- src/
|   |   |-- conf/
|   |   `-- java/za/ac/tut/
|   |       |-- bl/          # Servlets
|   |       |-- db/          # JDBC connection helper
|   |       |-- entities/    # Session user model
|   |       `-- util/        # HTML escaping helper
|   `-- web/
|       |-- assets/
|       |-- META-INF/
|       |-- WEB-INF/
|       `-- *.jsp
`-- EduSyncEJB/              # Optional EJB/JPA module
```

Files located at the repository root with names such as
`AnswerUpdateServlet.java` and `view_responses.jsp` are not part of the current
`EduSyncWebApp` build. The maintained application source is under
`EduSyncWebApp/src` and `EduSyncWebApp/web`.

## Requirements

Install or provide:

- JDK 8;
- Apache Tomcat 9;
- MySQL 8 or MariaDB 10.x;
- MySQL Connector/J 9.3.0; and
- Apache Ant and NetBeans if rebuilding from source.

Tomcat 10 or later uses the `jakarta.servlet` namespace and is not directly
compatible with this application's `javax.servlet` imports. Use Tomcat 9 unless
the source is migrated to Jakarta EE.

## Database setup

The default local database configuration is:

| Setting | Default |
|---|---|
| Host | `127.0.0.1` |
| Port | `3306` |
| Database | `edusync_db` |
| User | `root` |
| Password | blank |

### Option 1: phpMyAdmin

1. Start Apache and MySQL from the XAMPP Control Panel.
2. Open `http://localhost/phpmyadmin/`.
3. Select **Import**.
4. Choose `database/edusync_mysql.sql`.
5. Select **Go**.

### Option 2: command line

From the repository root in Command Prompt:

```bat
"C:\xampp\mysql\bin\mysql.exe" -u root -p < database\edusync_mysql.sql
```

If the local `root` account has no password, omit `-p`.

The connection can be changed without editing Java source by setting these
environment variables before starting Tomcat:

```powershell
$env:EDUSYNC_DB_URL = "jdbc:mysql://127.0.0.1:3306/edusync_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC"
$env:EDUSYNC_DB_USER = "root"
$env:EDUSYNC_DB_PASSWORD = "your-password"
```

## Running the application

### Run the existing WAR

A packaged WAR is included at `EduSyncWebApp/dist/EduSyncWebApp.war`.

1. Start MySQL or MariaDB.
2. Import `database/edusync_mysql.sql` if it has not been imported.
3. Stop Tomcat if it is already running.
4. Copy `EduSyncWebApp/dist/EduSyncWebApp.war` into Tomcat's `webapps`
   directory.
5. Start Tomcat with `bin/startup.bat`.
6. Open:

```text
http://localhost:8080/EduSyncWebApp/
```

Use the configured Tomcat port if it is not `8080`. The development machine
used for this repository currently uses port `8082`, giving:

```text
http://localhost:8082/EduSyncWebApp/
```

### Run from NetBeans

1. Open `EduSyncWebApp` as an existing NetBeans project.
2. Add an Apache Tomcat 9 server in NetBeans.
3. Ensure the project uses JDK 8.
4. Resolve the MySQL Connector/J reference if NetBeans reports a broken
   library.
5. Start MySQL and import the database schema.
6. Select **Run Project**.

The Connector/J location in `EduSyncWebApp/nbproject/project.properties` is an
absolute path from the original development computer. On another computer,
use **Resolve Project Problems** in NetBeans or update
`file.reference.mysql-connector-j-9.3.0.jar` to the location of the local JAR.

### Build with Ant

After Ant and the required NetBeans Java EE libraries are available:

```powershell
Set-Location EduSyncWebApp
ant clean dist
```

The generated deployable file will be:

```text
EduSyncWebApp/dist/EduSyncWebApp.war
```

This is a NetBeans-generated Ant project, so a standalone Ant installation may
also need access to NetBeans build libraries and the configured Tomcat server
properties.

## Development accounts

The database script creates these primary demonstration accounts:

| Role | Email | Password |
|---|---|---|
| Student | `student@edusync.local` | `Student123!` |
| Tutor | `tutor@edusync.local` | `Tutor123!` |

Additional sample users are included in the SQL script for demonstrations.

## Uploaded files

Tutor uploads are stored outside the WAR in:

```text
%USERPROFILE%\EduSyncUploads
```

Only the file metadata and absolute path are saved in the
`academic_content` table. Keep this directory when redeploying the WAR. A file
will no longer be downloadable if it is moved or deleted from this directory.

## Main routes

| Route | Description |
|---|---|
| `/index.html` | Public landing page |
| `/login.jsp` | Account login |
| `/signup.jsp` | Account registration |
| `/students_dashboard.jsp` | Student workspace |
| `/tutor_dashboard.jsp` | Tutor workspace |
| `/book_consultation.jsp` | Create a consultation request |
| `/confirm_bookings.jsp` | Tutor booking management |
| `/questions.jsp` | Student questions and received answers |
| `/answer_questions.jsp` | Tutor question queue |
| `/view_materials.jsp` | Shared learning library |
| `/upload_content.jsp` | Tutor resource upload |
| `/review.jsp` | Student feedback form |
| `/ratings.jsp` | Tutor feedback overview |
| `/notification.jsp` | User notifications |
| `/profile.jsp` | Account profile |
| `/settings.jsp` | Profile and password settings |

Servlet actions use paths ending in `.do`, such as
`LoginServlet.do`, `BookConsultationServlet.do`, and
`UploadContentServlet.do`.

## Troubleshooting

### The site does not open

- Confirm that Tomcat is running.
- Confirm the configured HTTP port in Tomcat's `conf/server.xml`.
- Check that `EduSyncWebApp.war` exists in `webapps`.
- Review the files in Tomcat's `logs` directory.

On Windows, check the common development ports with:

```powershell
netstat -ano | Select-String ":3306|:8080|:8082"
```

### Login produces a database error

- Confirm MySQL/MariaDB is running on port `3306`.
- Confirm `edusync_db` exists.
- Import `database/edusync_mysql.sql`.
- Check `EDUSYNC_DB_URL`, `EDUSYNC_DB_USER`, and
  `EDUSYNC_DB_PASSWORD`.
- Confirm the Connector/J JAR is present in `WEB-INF/lib` inside the WAR.

### Tomcat reports "Address already in use"

Another Tomcat or application is already using the configured HTTP or shutdown
port. Stop the duplicate process or change the ports in Tomcat's
`conf/server.xml`.

### The project does not build

- Install Ant or build through NetBeans.
- Use a JDK, not only a JRE.
- Use JDK 8 for the current project configuration.
- Resolve the machine-specific Connector/J path.
- Ensure NetBeans knows which Tomcat 9 installation the project uses.

### Uploaded content cannot be downloaded

Confirm the file still exists in `%USERPROFILE%\EduSyncUploads` and that the
account running Tomcat can read it.

## Security and production limitations

EduSync is currently configured as a local educational/development project. It
should not be exposed to the public internet without additional work.

Known limitations include:

- passwords are stored and compared as plain text;
- the development database uses a blank `root` password by default;
- password reset identifies an account by email without sending a secure,
  expiring reset token;
- more consistent server-side role checks should be added to every protected
  tutor and student action;
- CSRF protection is not implemented;
- upload file types and maximum sizes need stricter validation;
- JSP pages contain some direct SQL queries that would be better moved into a
  service or repository layer; and
- automated tests are not currently included.

Before production use, hash passwords with a modern password-hashing algorithm,
use a least-privileged database account, require HTTPS, add CSRF protection,
validate uploads, implement secure password recovery, centralise authorization,
and add automated tests.

## Possible future improvements

- Secure password hashing and token-based password recovery.
- Email or in-app alerts when booking statuses change.
- Tutor selection and availability calendars.
- Search, filtering, subjects, and categories for learning resources.
- Pagination for questions, bookings, reviews, and notifications.
- File storage that is independent of one server's user directory.
- Administrative moderation and account management.
- REST endpoints or a separated frontend.
- A repository/service layer instead of SQL inside JSP pages.
- Unit, integration, and browser-based end-to-end tests.
- Migration of the optional EJB/JPA work into a consistent deployment model.

## Current status

The included WAR has been tested locally with:

- Apache Tomcat 9.0.104;
- Java 8;
- MariaDB 10.4 through XAMPP; and
- the supplied `edusync_db` schema.

The landing page, login page, database connection, and student dashboard login
flow have been verified successfully.
