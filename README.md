 <div align="center">

# 🏛️ CivicTrack

### Local Government Grievance Tracker

**Report. Track. Resolve.**

A digital e-governance platform designed to make civic complaint management more **transparent, accessible, and accountable** — connecting citizens with local authorities through a centralized complaint reporting and tracking system.

<br/>

[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[![XAMPP](https://img.shields.io/badge/XAMPP-FB7A24?style=for-the-badge&logo=xampp&logoColor=white)](https://www.apachefriends.org/)
[![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)](https://httpd.apache.org/)
[![PDO](https://img.shields.io/badge/PHP_PDO-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/manual/en/book.pdo.php)

<br/>

**🌐 E-Governance** &nbsp; · &nbsp; **🏙️ Smart City** &nbsp; · &nbsp; **🤝 Citizen Engagement**

</div>

---

## 📌 Overview

**CivicTrack** is a web-based civic grievance management platform built to simplify how citizens report public infrastructure and municipal service-related issues.

It provides a centralized system where citizens can register complaints, upload supporting photographs, provide location details, and monitor complaint progress.

Administrators can access a dedicated management portal to review complaints, update statuses, and monitor grievance resolution.

The platform is built around three core principles:

| Principle | What it means |
|---|---|
| 🏛️ **Transparency** | Citizens can track complaints and monitor their progress. |
| 📍 **Accessibility** | Multilingual support and location-aware reporting make civic services easier to access. |
| 🤝 **Accountability** | Centralized administrative management encourages structured complaint resolution. |

> *"Every civic issue deserves to be heard, tracked, and addressed."*

---

## 🌍 Problem Statement

Urban communities frequently face civic issues that affect everyday life. However, traditional grievance mechanisms can involve fragmented reporting, delayed responses, limited communication, and insufficient visibility into complaint resolution.

| Challenge | Impact |
|---|---|
| 🕒 Delayed grievance handling | Citizens may wait without knowing the progress of their complaints. |
| 📄 Manual complaint processes | Reporting and managing complaints can become inefficient. |
| 🔍 Limited status visibility | Citizens may not know whether action has been taken. |
| 📍 Incomplete location information | Authorities may find it difficult to identify reported issues. |
| 🌐 Language barriers | Digital civic services may not be accessible to everyone. |
| 📊 Fragmented administration | Monitoring and organizing complaints becomes difficult. |

**CivicTrack aims to address these challenges** through a centralized digital grievance management system.

---

## ✨ Features

### 👤 Citizen Portal

| Feature | Description |
|---|---|
| 📱 **Phone Authentication** | Register and log in using a phone number with OTP verification. |
| 📝 **Complaint Registration** | Submit civic complaints with titles, descriptions, and categories. |
| 📸 **Image Uploads** | Attach photographs as supporting evidence. |
| 🚻 **Public Toilet Complaints** | Dedicated category for public toilet maintenance and sanitation issues. |
| 📍 **Location Reporting** | Provide location details for identifying reported issues. |
| 🔎 **Complaint Tracking** | Monitor complaint status and view submitted complaint details. |
| 📋 **Personal Dashboard** | Access previously submitted complaints in one place. |
| 🔔 **Notifications** | Complaint confirmation and SMS-ready notification structure. |

### 🛠️ Administrator Portal

| Feature | Description |
|---|---|
| 🔐 **Admin Authentication** | Dedicated administrator login. |
| 📊 **Dashboard Analytics** | View complaint statistics and management information. |
| 📂 **Complaint Management** | Access and review submitted complaints. |
| 🔄 **Status Updates** | Change complaint status as work progresses. |
| ⏳ **Pending Monitoring** | Identify complaints awaiting administrative action. |
| 🚨 **Escalation Monitoring** | Monitor delayed complaints where escalation is implemented. |
| 📈 **Resolution Tracking** | Monitor complaint progress and resolution information. |

### 🌐 Multilingual Support

CivicTrack supports three languages to improve accessibility across different communities.

| Language | Code |
|---|---|
| 🇬🇧 English | `en` |
| 🇮🇳 Hindi | `hi` |
| 🇮🇳 Telugu | `te` |

Users can switch between supported languages using the language selector.

### 📍 Location-Based Reporting

- Browser-based geolocation support, where configured.
- Latitude and longitude storage, where enabled.
- Location details for identifying civic issues.
- Potential integration with interactive maps.

### 🔄 Complaint Lifecycle

| Status | Meaning |
|---|---|
| 🟡 **Pending** | Complaint submitted and awaiting action. |
| 🔵 **In Progress** | Complaint is being reviewed or addressed. |
| 🟢 **Resolved** | Reported issue has been marked as resolved. |
| 🔴 **Escalated** | Complaint requires higher-level attention, where implemented. |

---

## 🏗️ System Architecture

CivicTrack follows a lightweight client-server architecture using PHP and MySQL.

```text
┌───────────────────────────────────────────────────────────┐
│                       USERS                               │
│                                                           │
│           👤 CITIZEN              🛠️ ADMIN                 │
└─────────────────────────┬─────────────────────────────────┘
                          │
                          ▼
┌───────────────────────────────────────────────────────────┐
│                    WEB BROWSER                            │
│                                                           │
│                 HTML · CSS · JavaScript                   │
│                                                           │
│       Citizen Portal          Admin Dashboard             │
└─────────────────────────┬─────────────────────────────────┘
                          │
                          │ HTTP Requests
                          ▼
┌───────────────────────────────────────────────────────────┐
│                  APACHE WEB SERVER                        │
│                       (XAMPP)                             │
└─────────────────────────┬─────────────────────────────────┘
                          │
                          ▼
┌───────────────────────────────────────────────────────────┐
│                    PHP BACKEND                            │
│                                                           │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │ Authentication│  │ Complaint    │  │ Language       │  │
│  │ & Sessions    │  │ Management   │  │ Management     │  │
│  └──────────────┘  └──────────────┘  └────────────────┘  │
│                                                           │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │ OTP          │  │ Image        │  │ Admin          │  │
│  │ Verification │  │ Uploads      │  │ Operations     │  │
│  └──────────────┘  └──────────────┘  └────────────────┘  │
└─────────────────────────┬─────────────────────────────────┘
                          │
                          │ PDO
                          ▼
┌───────────────────────────────────────────────────────────┐
│                    MYSQL DATABASE                         │
│                                                           │
│      Citizens · Complaints · Admins · OTP Records         │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### 📡 How a Complaint Is Processed

```mermaid
sequenceDiagram
    participant C as Citizen
    participant W as CivicTrack Website
    participant P as PHP Backend
    participant D as MySQL Database
    participant A as Administrator

    C->>W: Register / Login
    W->>P: OTP verification request
    P->>D: Verify citizen details
    D-->>P: Verification result
    P-->>C: Authentication response

    C->>W: Submit civic complaint
    W->>P: Complaint details and image
    P->>D: Validate and store complaint
    D-->>P: Complaint reference
    P-->>C: Submission confirmation

    A->>W: Access admin dashboard
    W->>P: Request complaint records
    P->>D: Retrieve complaints
    D-->>A: Complaint information

    A->>P: Update complaint status
    P->>D: Save status update
    D-->>C: Updated tracking information
```

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML5, CSS3, JavaScript |
| **Backend** | PHP |
| **Database** | MySQL |
| **Web Server** | Apache |
| **Development Environment** | XAMPP |
| **Database Connectivity** | PHP PDO |
| **Authentication** | PHP Sessions and OTP |
| **Location Services** | Browser Geolocation API, where configured |
| **Version Control** | Git and GitHub |

**Architecture philosophy:** Keep the application lightweight, modular, and easy to maintain without relying on complex frameworks.

---

## 🚀 Getting Started

### Prerequisites

Make sure the following are installed:

- XAMPP
- PHP
- MySQL
- Git (optional)
- Modern web browser

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CivicTrack.git
cd CivicTrack
```

Alternatively, download the repository as a ZIP and extract it.

### 2️⃣ Move the Project to XAMPP

Copy the project folder into:

```text
C:\xampp\htdocs\civictrack\
```

### 3️⃣ Start XAMPP

Open XAMPP Control Panel and start:

- Apache
- MySQL

### 4️⃣ Configure the Database

Open phpMyAdmin:

```text
http://localhost/phpmyadmin
```

For a fresh installation:

1. Create the CivicTrack database.
2. Select the database.
3. Open the Import tab.
4. Import `database.sql`.

For an existing CivicTrack v2 installation, back up the database and apply `database-upgrade.sql` instead of recreating the database.

### 5️⃣ Configure Database Credentials

Open:

```text
includes/config.php
```

Update the database configuration:

```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'civictrack');
define('DB_USER', 'root');
define('DB_PASS', '');

define('APP_URL', 'http://localhost/civictrack');
```

Adjust the values according to your local setup.

### 6️⃣ Configure OTP

CivicTrack includes demo OTP functionality for local development.

To enable actual SMS delivery, configure valid credentials for a supported SMS provider in the relevant configuration.

**Never publish private API keys in a public GitHub repository.**

### 7️⃣ Launch CivicTrack

Open:

```text
http://localhost/civictrack/
```

### 🔑 Application Portals

| Portal | Local URL |
|---|---|
| 🏠 Main Website | `http://localhost/civictrack/` |
| 👤 Citizen Registration | `/citizen/register.php` |
| 🔐 Citizen Login | `/citizen/login.php` |
| 🛠️ Admin Login | `/admin/login.php` |

---

## 🔄 User Workflows

### 👤 Citizen Journey

```text
        Visit CivicTrack
               |
               ▼
       Register / Login
               |
               ▼
       Verify Phone via OTP
               |
               ▼
        Citizen Dashboard
               |
               ▼
       Select Complaint Type
               |
               ▼
      Enter Complaint Details
               |
               ▼
      Upload Supporting Image
               |
               ▼
       Submit Civic Complaint
               |
               ▼
       Receive Confirmation
               |
               ▼
       Track Complaint Status
               |
               ▼
        View Resolution
```

### 🛠️ Administrator Journey

```text
        Admin Login
             |
             ▼
       Admin Dashboard
             |
             ▼
      View All Complaints
             |
             ▼
       Review Complaint
             |
             ▼
       Update Its Status
             |
             ▼
     Monitor Resolution
             |
             ▼
       Manage Records
```

---

## 🔒 Security & Reliability

CivicTrack uses fundamental security practices to protect application data and restrict unauthorized access.

| Security Measure | Purpose |
|---|---|
| 🔐 Password Hashing | Protect administrator passwords. |
| 🛡️ Session Management | Maintain authenticated citizen and admin sessions. |
| 🔎 Server-side Validation | Validate submitted information on the backend. |
| 🗄️ Prepared SQL Statements | Reduce SQL injection risks through PDO. |
| 📱 OTP Verification | Verify citizen phone numbers. |
| 📂 Upload Validation | Validate uploaded files before storage. |
| 🚧 Access Control | Restrict administrative functionality to authorized users. |

Production deployment should additionally enforce HTTPS, CSRF protection, secure cookies, OTP rate limiting, and secure file-storage permissions.

---

## 📁 Project Structure

```text
CivicTrack/
│
├── admin/                      # Administrator portal
│   ├── login.php
│   ├── dashboard.php
│   ├── complaints.php
│   └── ...
│
├── citizen/                    # Citizen authentication and dashboard
│   ├── login.php
│   ├── register.php
│   ├── verify-otp.php
│   ├── logout.php
│   └── dashboard.php
│
├── includes/                   # Shared backend functionality
│   ├── config.php
│   ├── db.php
│   ├── auth.php
│   ├── functions.php
│   ├── header.php
│   ├── footer.php
│   ├── lang.php
│   └── otp.php
│
├── lang/                       # Language translation files
│   ├── en.php
│   ├── hi.php
│   └── te.php
│
├── cron/                       # Scheduled task scripts
│   └── escalate.php
│
├── index.php                   # Homepage
├── submit.php                  # Complaint submission
├── track.php                   # Complaint tracking
├── view.php                    # Complaint details
├── style.css                   # Application styling
│
├── database.sql                # Database schema
├── database-upgrade.sql        # Database migration
└── README.md
```

*Directory structure is representative; refer to the actual repository for the complete implementation.*

---

## 🔮 Future Enhancements

- [ ] 📩 Real-time SMS notifications through government-approved gateways.
- [ ] 📍 Advanced GPS-based complaint prioritization.
- [ ] 🗺️ Interactive complaint location maps.
- [ ] 🚨 Automated escalation and overdue complaint alerts.
- [ ] ⭐ Mandatory citizen feedback before complaint closure.
- [ ] 📊 Advanced administrative analytics and reporting.
- [ ] 🤖 AI-assisted civic complaint categorization.
- [ ] 📱 Dedicated mobile application.
- [ ] 🏙️ Integration with municipal grievance management systems.

---

## 🌱 Expected Impact

CivicTrack aims to create a more organized and accessible civic grievance management process.

| Beneficiary | Expected Impact |
|---|---|
| 👥 **Citizens** | Easier complaint registration and transparent tracking. |
| 🏛️ **Local Authorities** | Centralized complaint management and monitoring. |
| 🌆 **Communities** | Better visibility of local infrastructure issues. |
| 🤝 **Public Administration** | Improved accountability and citizen engagement. |

---

## 🎯 Project Vision

To build a digitally accessible civic ecosystem where every citizen can report local issues, follow their progress, and participate in improving their community.

CivicTrack envisions a future where civic grievance management is not just about submitting complaints, but about creating a transparent connection between citizens and the authorities responsible for resolving their issues.

---

## 📄 Project Information

| Attribute | Details |
|---|---|
| **Project Name** | CivicTrack |
| **Project Domain** | E-Governance / Smart City |
| **Project Type** | Web-Based Application |
| **Primary Technologies** | HTML, CSS, JavaScript, PHP, MySQL |
| **Development Environment** | XAMPP |
| **Supported Languages** | English, Hindi, Telugu |
| **Target Users** | Citizens and Administrators |

---

<div align="center">

### 🏛️ Built for Better Communities.

**Every report matters. Every issue deserves attention.**

*Developed as an academic project.*

⭐ **Star this repository if CivicTrack inspires you!**

</div>
