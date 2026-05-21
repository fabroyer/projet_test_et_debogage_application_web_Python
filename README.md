# Booking App Automated Testing

## Overview

This project is based on the original "gudlift-registration" application, a lightweight competition booking platform prototype.
The purpose of this project was to implement automated testing, including unit and integration tests.

The project was completed as part of the OpenClassrooms Python Developer program.

## Features

- Unit testing with Pytest
- Integration testing of user workflows
- Test coverage reporting
- Validation of booking and authentication features

## Tech Stack

- Python
- Flask
- Pytest
- HTML / CSS

## Installation

### Clone the Repository

- `git clone https://github.com/fabroyer/python-web-app-testing.git`
- `cd python-web-app-testing`

### Create and Activate Virtual Environment

Windows:

```bash
python -m venv env
env\Scripts\activate
```

Mac/Linux:

```bash
python -m venv env
source env/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Set Flask Environment Variable

Windows (PowerShell):

```powershell
$env:FLASK_APP = "server.py"
```

Windows (Command Prompt):

```bash
set FLASK_APP=server.py
```

Mac/Linux:
```bash
export FLASK_APP=server.py
```

## Usage

### Run the Application

```bash
flask run
```

Open in browser: `http://127.0.0.1:5000/`

### Run Tests

```bash
pytest
```

### Run Test Coverage

Generate a coverage report:
```bash
pytest --cov=.
```

Generate an HTML report:
```bash
pytest --cov=. --cov-report=html
```

The HTML report will be generated in the `htmlcov/` directory.
To view it, open: htmlcov/index.html

## Data Storage

The application currently uses JSON files instead of a database.

Main files:

- `competitions.json` — stores competition data
- `clubs.json` — stores club information and login email addresses

## Application Overview

The application allows users to book competitions and manage club registrations.