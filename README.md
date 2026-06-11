<div align="center">

<img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white" />
<img src="https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" />
<img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />
<img src="https://img.shields.io/badge/AWS-EC2%20%7C%20RDS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
<img src="https://img.shields.io/badge/License-Educational-green?style=for-the-badge" />

# 🩸 BloodBridge

### Blood Donation Management System

**Connecting donors, hospitals, and blood banks — when every second counts.**

[Features](#features) • [Tech Stack](#tech-stack) • [Getting Started](#getting-started) • [Project Structure](#project-structure) • [Deployment](#deployment) • [Roadmap](#roadmap)

</div>

---

## Overview

BloodBridge is a full-stack web application that centralizes blood donation management across donors, hospitals, and blood banks. The platform addresses a critical gap in healthcare logistics — the inability to quickly match blood supply with emergency demand — by providing real-time inventory visibility, emergency request workflows, and organized blood drive coordination.

> Built with Flask and SQLAlchemy, deployable on AWS EC2 with RDS, and designed to scale from a single hospital to a regional network.

---

## Features

### 🧑‍🤝‍🧑 Donor Management
- Secure registration and session-based authentication via Flask-Login
- Persistent donor profiles with donation history
- Eligibility tracking based on donation intervals and health criteria

### 🏥 Blood Inventory Management
- Real-time visibility into blood stock per blood group (A+, A−, B+, B−, O+, O−, AB+, AB−)
- Inventory availability flags with low-stock indicators
- Audit trail for all inventory changes

### 🚨 Emergency Blood Requests
- Create and broadcast urgent blood requests with priority levels
- Live dashboard showing active emergency requirements
- Status tracking from request creation through fulfillment

### 📅 Blood Drive Management
- Schedule and publish community blood donation drives
- Event listing with participation management
- Admin controls for drive lifecycle (create → active → closed)

### 🏨 Hospital Dashboard
- Request specific blood units with quantity and urgency
- Track request status in real-time
- View available inventory across connected blood banks

### 🔐 Administrative Controls
- User management (activate, deactivate, role assignment)
- Centralized blood inventory monitoring
- Blood drive scheduling and emergency request oversight

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Python 3.10+ |
| **Web Framework** | Flask 2.x |
| **ORM** | SQLAlchemy |
| **Auth** | Flask-Login |
| **DB Migrations** | Flask-Migrate (Alembic) |
| **Frontend** | HTML5, CSS3, Bootstrap 5, Jinja2 |
| **Database (Dev)** | SQLite |
| **Database (Prod)** | MySQL / AWS RDS |
| **Hosting** | AWS EC2 |

---

## Getting Started

### Prerequisites

- Python 3.10+
- `pip` and `virtualenv`
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/SiddharthMadake/bloodbridge-blood-donation-system.git
cd bloodbridge-blood-donation-system
```

**2. Create and activate a virtual environment**

```bash
python -m venv bloodbridge_env

# macOS / Linux
source bloodbridge_env/bin/activate

# Windows
bloodbridge_env\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the project root:

```env
FLASK_APP=run.py
FLASK_ENV=development
SECRET_KEY=your-secret-key-here
DATABASE_URL=sqlite:///bloodbridge.db
```

> ⚠️ Never commit your `.env` file. It is already included in `.gitignore`.

**5. Initialize the database**

```bash
python init_db.py
```

**6. Run the development server**

```bash
python run.py
```

The application will be available at **http://127.0.0.1:5000**

---

## Project Structure

```
BloodBridge/
│
├── app/
│   ├── models/               # SQLAlchemy ORM models
│   │   ├── user.py
│   │   ├── blood_inventory.py
│   │   ├── blood_request.py
│   │   └── blood_drive.py
│   │
│   ├── routes/               # Flask Blueprints (one per feature domain)
│   │   ├── auth.py
│   │   ├── donor.py
│   │   ├── inventory.py
│   │   ├── requests.py
│   │   └── admin.py
│   │
│   ├── templates/            # Jinja2 HTML templates
│   └── forms.py              # WTForms form definitions
│
├── migrations/               # Alembic migration scripts
├── config.py                 # Environment-aware configuration
├── init_db.py                # Database seeding script
├── run.py                    # Application entry point
└── requirements.txt
```

---

## Deployment

### AWS EC2 + RDS (Production)

**1. Update `config.py` for production:**

```python
SQLALCHEMY_DATABASE_URI = os.environ.get("DATABASE_URL")  # Points to RDS
SECRET_KEY = os.environ.get("SECRET_KEY")
DEBUG = False
```

**2. Provision AWS resources:**
- Launch an EC2 instance (Ubuntu 22.04 LTS recommended)
- Create an RDS instance (MySQL 8.x)
- Configure security groups to allow port 80/443 inbound, restrict RDS access to EC2 only

**3. On the EC2 instance:**

```bash
# Install dependencies
sudo apt update && sudo apt install python3-pip nginx -y

# Clone and set up the app
git clone https://github.com/SiddharthMadake/bloodbridge-blood-donation-system.git
cd bloodbridge-blood-donation-system
pip install -r requirements.txt gunicorn

# Run with Gunicorn
gunicorn -w 4 -b 0.0.0.0:8000 run:app
```

**4. Configure Nginx as a reverse proxy** pointing to `localhost:8000`.

> For SSL, use [Certbot](https://certbot.eff.org/) with Let's Encrypt.

---

## Environment Configuration

| Variable | Description | Default |
|---|---|---|
| `SECRET_KEY` | Flask session secret | Required |
| `DATABASE_URL` | SQLAlchemy connection string | `sqlite:///bloodbridge.db` |
| `FLASK_ENV` | `development` or `production` | `development` |

---

## Roadmap

| Priority | Feature |
|---|---|
| 🔴 High | SMS and email alerts for emergency requests |
| 🔴 High | Real-time donor notifications (WebSocket / SSE) |
| 🟡 Medium | Geolocation-based donor discovery |
| 🟡 Medium | AI-assisted donor-to-request matching |
| 🟢 Low | Predictive blood demand forecasting (ML) |
| 🟢 Low | Mobile application (React Native / Flutter) |

---

## Key Learning Outcomes

This project covers the following engineering concepts in a production-relevant context:

- Full-stack web development with Flask Blueprints and application factory pattern
- Relational database design and ORM integration (SQLAlchemy)
- Session-based authentication and role-based access control (Flask-Login)
- Database schema versioning and migrations (Flask-Migrate / Alembic)
- Cloud infrastructure basics: EC2 compute, RDS managed databases
- Environment-based configuration management

---

## Contributing

This project is in active development. If you'd like to contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature-name`)
3. Commit your changes with descriptive messages
4. Push to your fork and open a Pull Request

Please follow PEP 8 for Python code style.

---

## License

This project is developed for **educational and academic purposes**.
Free to use, modify, and learn from. Not intended for production medical use without appropriate validation and compliance review.

---

<div align="center">

Built with by [Siddharth Madake](https://github.com/SiddharthMadake)

*"Every drop counts. Every second matters."*

</div>