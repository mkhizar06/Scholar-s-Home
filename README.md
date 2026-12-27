<h1 align="center">🎓 ScholarsHome</h1>


A desktop scholarship management system built with Java Swing and MySQL. Students find scholarships, apply with supporting documents and track the outcome. Administrators publish scholarships, review applications and award them through a merit ranking.

<p align="center">
  <a href="#-overview"><img src="https://img.shields.io/badge/📖_Overview-1f6feb?style=for-the-badge" alt="Overview"></a>
  <a href="#-features"><img src="https://img.shields.io/badge/✨_Features-8957e5?style=for-the-badge" alt="Features"></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/🧰_Tech_Stack-bf8700?style=for-the-badge" alt="Tech Stack"></a>
  <a href="#-architecture"><img src="https://img.shields.io/badge/🧱_Architecture-da3633?style=for-the-badge" alt="Architecture"></a>
  <a href="#-running-locally"><img src="https://img.shields.io/badge/🚀_Run_Locally-238636?style=for-the-badge" alt="Run Locally"></a>
</p>

## 📖 Overview

ScholarsHome replaces a manual scholarship process with one application that has two roles:

| Role | What they do |
|---|---|
| **Student** | Sign up, browse scholarships, apply, save drafts, follow status, feedback and notifications |
| **Admin** | Manage scholarships, review applications, rank shortlisted candidates, publish decisions |

Accounts are restricted to university email addresses ending in `.qau.edu.pk`.

## ✨ Features

<details>
<summary><b>🔐 Accounts and security</b></summary>

- Student sign-up, plus a one-time setup for the first administrator
- Role-based login
- Passwords stored as salted PBKDF2-HMAC-SHA256 hashes (120,000 iterations)
- Login locks after 3 failed attempts until the application is restarted

</details>

<details>
<summary><b>🧑‍🎓 Student</b></summary>

- Dashboard summarising the student's activity
- Scholarship browser with an apply action
- Application form with autosaved drafts
- PDF, DOCX, JPG and PNG attachments
- "My Applications" view with status and admin feedback
- Notifications

</details>

<details>
<summary><b>🛠️ Administrator</b></summary>

- Overview dashboard
- Create and edit scholarships (Need or Merit; BS, MS/MPhil or PhD)
- Review applications and set a status: `Submitted`, `Under Review`, `Shortlisted`, `Approved` or `Rejected`
- One approved award per student
- Merit calculation with preview before publishing

</details>

<details>
<summary><b>🏆 How merit ranking works</b></summary>

1. Only **shortlisted** applications are ranked.
2. They are sorted by CGPA (highest first), with ties broken by lower family income.
3. The admin sets the number of awards. For need-based scholarships, a monthly family income ceiling can also be set.
4. Eligible candidates are proposed as `Approved` until the awards run out. The rest are proposed as `Rejected`.
5. Nothing is saved until the admin confirms the results.

</details>

## 🧰 Tech stack

<p align="center">
  <a href="https://dev.java"><img src="https://skillicons.dev/icons?i=java" alt="Java" title="Java"></a>
  <a href="https://www.mysql.com"><img src="https://skillicons.dev/icons?i=mysql" alt="MySQL" title="MySQL"></a>
  <a href="https://react.dev"><img src="https://skillicons.dev/icons?i=react" alt="React" title="React"></a>
  <a href="https://www.typescriptlang.org"><img src="https://skillicons.dev/icons?i=ts" alt="TypeScript" title="TypeScript"></a>
  <a href="https://vite.dev"><img src="https://skillicons.dev/icons?i=vite" alt="Vite" title="Vite"></a>
  <a href="https://tailwindcss.com"><img src="https://skillicons.dev/icons?i=tailwind" alt="Tailwind CSS" title="Tailwind CSS"></a>
</p>

| Layer | Technology |
|---|---|
| Language | Java (JDK 11 or newer recommended) |
| UI | Java Swing with a custom theme |
| Database | MySQL |
| Data access | JDBC, MySQL Connector/J (bundled in `lib/`) |
| Build | Shell and batch scripts (no Maven or Gradle) |
| Tests | Plain Java black-box test classes |
| UI reference | React, TypeScript, Vite, Tailwind CSS |

## 🧱 Architecture

The application follows a layered Model-View-Controller design with a repository layer for persistence.

```mermaid
flowchart TD
    U[Student / Admin] --> V[View: Swing screens]
    V --> C[Controller: validation and rules]
    C --> M[Model: domain objects]
    C --> R[Repository: JDBC and file storage]
    R --> DB[(MySQL database: Login)]
    R --> FS[uploads/application-documents]
```

`Main` opens `MainFrame`, which shows the login screen. After login, `ScholarshipSystemController` handles student navigation and builds the workspace for the user's role.

<details>
<summary><b>📁 Project structure</b></summary>

```
.
├── src/
│   ├── Main.java          # Entry point
│   ├── controller/        # Application logic
│   ├── model/             # Domain objects and password hashing
│   ├── repository/        # Database and document storage
│   ├── view/              # Swing screens
│   ├── database/          # Compatibility connection wrapper
│   └── Theme/             # Swing theme and React UI reference
├── database/              # Schema, migrations and seed data
├── test/                  # Black-box tests and test reports
├── lib/                   # MySQL JDBC driver
├── run.sh / run.bat       # Build and run
├── compile.bat            # Windows build
└── test.sh                # Run the tests
```

</details>

<details>
<summary><b>🗄️ Database tables</b></summary>

| Table | Purpose |
|---|---|
| `Login` | User accounts and roles |
| `scholarship` | Scholarship listings |
| `scholarship_application` | Submitted applications, status and feedback |
| `application_document` | Files attached to applications |
| `scholarship_application_draft` | One saved draft per student |
| `application_draft_document` | Files attached to drafts |

</details>

## 🚀 Running locally

### Prerequisites
- JDK 11 or newer (`java` and `javac` on your PATH)
- A running MySQL server
- Git

### 1. Clone

```bash
git clone https://github.com/mkhizar06/Group7-SC-ProjectFall26.git
cd Group7-SC-ProjectFall26
```

### 2. Create the database

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p < database/seed_scholarship_ads.sql   # optional sample data
```

On Windows, run these in Command Prompt, because PowerShell does not support `<`.

The `migrate_*.sql` files are for upgrading older databases. A fresh install does not need them.

### 3. Configure the connection

| Variable | Default |
|---|---|
| `APP_DB_URL` | `jdbc:mysql://localhost:3306/Login` |
| `APP_DB_USER` | `root` |
| `APP_DB_PASSWORD` | empty |
| `APP_UPLOAD_DIR` | `uploads/application-documents` |

Linux or macOS:

```bash
export APP_DB_USER=root
export APP_DB_PASSWORD='your_password'
```

Windows (open a new terminal afterwards):

```bat
setx APP_DB_USER "root"
setx APP_DB_PASSWORD "your_password"
```

`run.bat` reads the three `APP_DB_*` values from your Windows **user** environment variables, so use `setx` and not `set`.

### 4. Build and run

```bash
./run.sh      # Linux / macOS
run.bat       # Windows
```

`run.sh` needs Bash 4 or newer. The Bash bundled with macOS is older, so install a newer one or run:

```bash
mkdir -p bin
javac -cp "lib/*" -d bin $(find src -name '*.java')
java -cp "bin:lib/*" Main
```

### 5. First use
1. Use the initial administrator setup on the login screen. It is offered only while no admin exists.
2. Sign in as Admin and add a scholarship, or use the seeded ones.
3. Sign up as a student with a `.qau.edu.pk` email and apply.

## 🧪 Tests

```bash
./test.sh
```

Results recorded by the team are in the `test/*.md` files.

## 🎨 UI reference (optional)

`src/Theme/scholarshome` is a React prototype used as the visual reference for the Swing screens. It is not the production application and does not connect to MySQL. It requires Node.js.

```bash
cd src/Theme/scholarshome
npm install
npm run dev     # http://127.0.0.1:3000
```

<p align="right"><a href="#-overview">🔝 Back to top</a></p>
