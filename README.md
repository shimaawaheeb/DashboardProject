# Enterprise Projects & Workforce Dashboard

A full-stack web dashboard for tracking projects, employees, and governance in
one place. It reads its data from Excel workbooks and includes an optional
AI assistant that answers questions about that data. Built as an internship project.

## Features

- **Portfolio overview:** project status, investment, health, and risks.
- **Project delivery:** tasks, deadlines, blockers, and workload.
- **Workforce:** employees, capacity, and assignments.
- **Governance:** weekly updates, meetings, and outcomes.
- **My dashboard:** each employee's own projects, tasks, and meetings.
- **Admin panel:** add, edit, and delete records, with undo and redo.
- **AI assistant:** answers questions using the dashboard's data (Gemini API).
- **Accounts:** local signup with email verification, plus Google sign-in.

## Tech Stack

| Part | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Python (standard library HTTP server) |
| Data | Excel workbooks, read with openpyxl |
| Authentication | SQLite, bcrypt, Google OAuth |
| AI assistant | Gemini API |
| Container | Docker |

## Run Locally

```bash
git clone https://github.com/shimaawaheeb/DashboardProject.git
cd DashboardProject
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
./start_dev.sh
```

Then open <http://127.0.0.1:8000>.

Or run it with Docker:

```bash
docker build -t dashboard-project .
docker run -p 8000:8000 -v dashboard-data:/data dashboard-project
```

## Try the Demo

1. Select **Sign up** and use the demo email `employee1001@example.com`, which
   gets admin access.
2. Choose a username and password.
3. Enter the verification code. If Gmail is not configured, the code is printed
   in the server output.

All employee data in the demo is anonymized.

## Optional Settings

The dashboard works without these. To turn on a feature, add its values to a
`.env` file in the project folder:

| Feature | Variables |
| --- | --- |
| AI assistant | `GEMINI_API_KEY`, `GEMINI_MODEL` |
| Google sign-in | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` |
| Verification emails | `GMAIL_USER`, `GMAIL_APP_PASSWORD` |

With Docker, also add `--env-file .env` to the `docker run` command.

## Update the Data

Edit `sample_data.xlsx`, run the command below, then select **Refresh data** in
the dashboard:

```bash
.venv/bin/python clean_workbook.py
```

## Run the Tests

```bash
.venv/bin/python -m unittest discover -v
```
