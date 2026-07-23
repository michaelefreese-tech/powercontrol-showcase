# Power Control

A secure operational reporting dashboard designed to automate report collection, organize key performance metrics, and present business data through a modern web application.

After spending more than fourteen years managing Domino's Pizza stores, I became increasingly frustrated by the amount of time managers were expected to spend manually opening reports, locating operational data, copying values, comparing performance, and rebuilding the same information into more useful formats.

Power Control began as an attempt to reduce that repetitive workload through browser automation, structured data parsing, and a centralized reporting dashboard.

This repository documents the project's purpose, architecture, development progress, and technical challenges while the operational source code remains private.

---

> **⚠️ Note**
>
> Power Control is a private proof-of-concept that integrates with a proprietary employer reporting platform.
> This public repository intentionally focuses on architecture, design decisions, screenshots, development progress, and technical implementation concepts while excluding operational source code, credentials, internal URLs, selectors, and proprietary report data.

## 🚀 Project Vision

Power Control is designed to turn repetitive browser-based reporting into a structured, secure, and reusable workflow.

Rather than requiring a manager to manually open several reports, locate the correct business period, copy individual values, organize the results, and repeat the process every day, Power Control automates the collection process and presents the information through a centralized dashboard.

The system combines browser automation, authentication, parsing, caching, cloud deployment, and frontend presentation into a single reporting workflow.

**The goal is not simply to automate clicks—it is to transform scattered operational reports into a practical management tool.**

---

## 📊 Current Development

| Module | Status |
|---------|--------|
| Web Dashboard | ✅ |
| Power Authentication | ✅ |
| Protected User Sessions | ✅ |
| Automated Report Collection | ✅ |
| Structured Report Parsing | ✅ |
| Persistent Report Cache | ✅ |
| Page Reload Restoration | ✅ |
| Azure Backend Deployment | ✅ |
| Firebase Frontend Deployment | ✅ |
| GitHub Actions CI/CD | ✅ |
| Additional Reports | 🚧 |
| Scheduled Automation | 📋 |
| Historical Analytics | 📋 |

---

## 📖 The Story

Power Control began with a recurring operational problem.

Restaurant managers are expected to monitor sales, labor, service, food usage, waste, phone performance, and numerous other measurements. Much of that information already exists inside reporting systems, but accessing it often requires opening several separate reports and manually extracting the values that matter.

The information was available, but it was not organized around the way a manager actually uses it.

I initially began experimenting with Python and Playwright to determine whether the reporting process could be automated. The first successful prototype opened the reporting platform, signed in, navigated through its menus, loaded a report, and returned the page text.

From there, the project expanded into a modular reporting system capable of:

- Authenticating through a protected web interface
- Launching browser automation on the backend
- Navigating multiple report paths
- Extracting raw report content
- Parsing store-level metrics
- Returning structured JSON
- Displaying results in a web dashboard
- Preserving authenticated sessions
- Caching completed report data
- Restoring the dashboard after a browser refresh
- Deploying through automated cloud workflows

What began as a browser automation experiment became a complete frontend-and-backend application.

Power Control represents the process of taking a real management problem, proving that automation was possible, and then building the surrounding infrastructure needed to make that automation secure, persistent, and usable.

---

## 💭 The Philosophy

Traditional reporting workflows often look like this:

- Open the reporting website
- Sign in
- Navigate to the first report
- Select the correct reporting period
- Locate the store row
- Copy the important values
- Open the next report
- Repeat the same process
- Reformat the information somewhere else
- Start over after the page closes or refreshes

Power Control asks a different question:

> **"Why should a manager repeatedly retrieve information that software can collect and organize automatically?"**

The project is designed around a simple philosophy:

**Managers should spend their time acting on information—not repeatedly collecting it.**

---

## ❌ Problems With Existing Reporting Workflows

Through years of restaurant management, several recurring reporting problems became clear:

- Important information spread across multiple reports
- Repetitive navigation through browser menus
- Significant time spent copying values manually
- Reports organized for data access rather than practical decision-making
- No centralized view of the most useful daily metrics
- Manual comparison between actual and expected performance
- Repeated work every time a page is closed or refreshed
- High risk of transcription mistakes
- Limited ability to reuse report data in other tools
- Little persistence between reporting sessions

Power Control addresses these problems by collecting the information once, converting it into structured data, and presenting it through a consistent dashboard.

---

## 🛠️ Built With

- Python
- FastAPI
- Playwright
- JavaScript
- HTML
- CSS
- REST APIs
- Azure Container Apps
- Firebase Hosting
- Docker
- GitHub Actions
- Git / GitHub
- Visual Studio Code
- PyCharm

---

## 💡 Why Power Control Exists

Power Control was never intended to bypass authentication or create public access to a private reporting system.

It was designed to work as a secure automation layer for users who already possess valid access.

The application does not replace the reporting platform itself. Instead, it improves how authorized users retrieve and interact with the information available to them.

Power Control exists to provide:

- Faster report collection
- Consistent data parsing
- Centralized presentation
- Reduced repetitive work
- Persistent dashboard state
- A foundation for future analytics and automation

The larger goal is to demonstrate how browser automation, backend services, and frontend design can be combined to modernize a time-consuming operational workflow.

---

## 🏗️ System Architecture

Power Control uses a separated frontend-and-backend architecture.

The frontend manages authentication screens, report navigation, dashboard rendering, and user interaction.

The backend manages protected sessions, browser automation, report parsing, caching, and communication with the proprietary reporting platform.

```text
Power Control

                         User
                           │
                           ▼
                Firebase Web Frontend
                           │
                           ▼
                 FastAPI REST Backend
                           │
          ┌────────────────┼────────────────┐
          │                │                │
   Authentication     Report Cache     API Routes
          │                │                │
          └────────────────┼────────────────┘
                           │
                           ▼
                  Playwright Automation
                           │
                           ▼
             Proprietary Reporting Platform
                           │
                           ▼
                  Raw Report Information
                           │
                           ▼
                  Parsing and Validation
                           │
                           ▼
                   Structured JSON Data
                           │
                           ▼
                  Dashboard Presentation
```

Current Technology Stack

JavaScript Web Frontend
FastAPI Backend
Playwright Browser Automation
Session-Based Authentication
Server-Side Report Caching
Azure Container Apps
Firebase Hosting
Docker Containerization
GitHub Actions Deployment
REST-Based Frontend/Backend Communication

---

## 🧩 Core Modules
Current Power Control modules include:

Login Interface
Credential Verification
Protected Sessions
Session Restoration
Dashboard
Report Tabs
Report Refresh Controls
Browser Automation
Report Navigation
Labor Report Parsing
Service Report Parsing
Food Detail Parsing
Food Waste Parsing
Weekly Food Analysis
Server-Side Caching
Page Reload Restoration
Backend Health Monitoring
Cloud Deployment

Each module performs a separate responsibility while contributing to one reporting workflow.

---

## 📑 Automated Reporting System

The central feature of Power Control is its automated reporting engine.
The backend launches a Playwright browser session, authenticates using credentials supplied through the protected frontend, navigates to the required reports, extracts the available information, and converts the results into structured data.
Current report categories include:

Labor Performance
Answered-On-Time Service Metrics
Food Cost Details
Daily Inventory Variance
Weekly Inventory Variance

The automation layer is designed so that additional reports can be added as independent functions without rebuilding the entire application.

```text

Each report follows the same general workflow:
Open Report
    │
    ▼
Wait for Content
    │
    ▼
Capture Page Text
    │
    ▼
Locate the Correct Store Data
    │
    ▼
Validate Expected Columns
    │
    ▼
Convert Values Into Structured Fields
    │
    ▼
Return JSON to the Dashboard

```

---

## 🔐 Authentication and Session Protection

Power Control includes its own 
authentication layer in front of the reporting automation.
The system requires the user to provide valid reporting credentials before protected report routes can be accessed.
Current authentication features include:

Protected Login Endpoint
Credential Verification
Secure Session Cookie
Authenticated Report Routes
Session Restoration After Page Reload
Explicit Sign-Out
Rejection of Unauthenticated Report Requests
Separation Between Frontend State and Backend Credentials

The application does not grant access to users who do not already possess valid credentials for the underlying reporting platform.
Credentials are retained only within the authenticated backend session required to perform report automation.

---

## 💾 Persistent Report Caching

One of the most important recent additions to Power Control is persistent report caching.
Initially, authentication survived a browser refresh, but the loaded report data existed only inside the frontend's JavaScript memory. Refreshing or reopening the page cleared the preview window even though the user remained signed in.
The caching system now saves the completed structured report payload on the backend.
The restored workflow is:

```text

User Refreshes Reports
        │
        ▼
Backend Collects Fresh Report Data
        │
        ▼
Reports Are Parsed Into Structured JSON
        │
        ▼
Completed Payload Is Saved to the Session Cache
        │
        ▼
Frontend Displays the Reports
        │
        ▼
Browser Page Is Refreshed
        │
        ▼
Authenticated Session Is Restored
        │
        ▼
Frontend Requests Existing Reports
        │
        ▼
Backend Returns the Cached Payload
        │
        ▼
Dashboard Is Rebuilt Without Rerunning Automation

```

This provides:

Faster Page Restoration
Reduced Unnecessary Browser Automation
Persistent Preview Information
Separation Between Fresh Refreshes and Cached Retrieval
Better Protection Against Duplicate Report Runs

A manual refresh still forces the backend to collect new information and replace the saved cache.

---

## 🧠 Technical Challenges

Power Control has required solving a variety of architectural and technical problems, including:

Automating a browser-based reporting platform
Navigating menus containing duplicate text labels
Identifying the correct visible menu elements
Parsing reports with inconsistent text formatting
Reconstructing rows split across multiple lines
Detecting report pagination dynamically
Collecting every page of a multi-page report
Parsing currency, percentages, and negative values
Sorting operational variances
Separating authentication from automation
Preserving authenticated browser sessions
Protecting API routes
Managing cross-origin cookies
Connecting Firebase Hosting to an Azure backend
Restoring report data after browser reloads
Preventing duplicate automation runs
Creating persistent server-side report caching
Containerizing Playwright for cloud deployment
Coordinating separate frontend and backend deployments

This repository documents those design decisions and technical milestones as the project evolves.

---

## 🗺️ Roadmap

### ✅ Completed

Initial Playwright Automation
Reporting-Platform Login
Modular Report Navigation
Labor Report Extraction
Service Report Extraction
Food Detail Extraction
Daily Food Variance Extraction
Weekly Food Variance Extraction
Structured Report Parsing
FastAPI Backend
JavaScript Dashboard
Protected Authentication
Session Persistence
Firebase Frontend Deployment
Azure Backend Deployment
Docker Containerization
GitHub Actions Workflows
Persistent Report Caching
Report Restoration After Page Reload


---

### 🚧 In Progress

Expanding Available Report Modules
Improving Report Load Validation
Replacing Fixed Delays With Content-Based Waits
Improving Cache Metadata
Displaying Report Retrieval Timestamps
Expanding Error Reporting
Refining Mobile and Tablet Layouts
Sanitized Project Screenshots
Public Architecture Documentation


---

### 📋 Planned

Scheduled Report Collection
Historical Report Storage
Daily Performance Comparisons
Trend Analysis
Export Tools
Configurable Store Selection
Role-Based Report Access
Multi-Store Support
Report Freshness Indicators
Automatic Stale-Cache Detection
Additional Operational Dashboards
Notification and Alert Systems


---

### 🌎 Future Vision

Daily Scheduled Reporting
Multi-Store Dashboard
Historical Analytics
Automated Performance Alerts
Configurable Report Packages
Management Summaries
Integration With Additional Operational Tools
Reusable Automation Framework for Other Browser-Based Systems


---

## 📈 Development Timeline

```text

2000–2003
│
├── Began learning programming
├── Explored software development fundamentals
├── Built early personal projects
│
2004–2019
│
├── Continued programming as a personal hobby
├── Expanded problem-solving and application design skills
├── Developed software alongside a full-time management career
│
2020–2024
│
├── Focused heavily on Python development
├── Learned Google Apps Script
├── Integrated Google APIs with Python
├── Built operational tools using Google Sheets
├── Developed modular business management systems
│
2025
│
├── Built Domino's Management Excel Suite (DMES)
├── Developed Python and Google Apps Script integrations
├── Explored operational dashboard design
├── Public GitHub portfolio launched
│
2026
│
├── Began Power Control as a Playwright experiment
├── Automated reporting-platform authentication
├── Built modular report navigation
├── Parsed labor, service, and food reports
├── Created FastAPI backend
├── Created JavaScript frontend dashboard
├── Added protected user sessions
├── Deployed backend through Azure
├── Deployed frontend through Firebase
├── Added Docker and GitHub Actions workflows
├── Added persistent report caching
├── Added automatic dashboard restoration
│
Future
│
├── Scheduled reporting
├── Historical analytics
├── Multi-store support
├── Automated alerts
└── Expanded operational automation


```

---

## 💼 Why This Repository Exists

The operational source code for Power Control remains private because the application integrates with a proprietary employer reporting system.
This public repository exists to document the project's development and provide insight into the engineering process behind it without exposing private implementation details.
It serves as a public showcase of:

Project Purpose
System Architecture
Development Progress
Authentication Design
Browser Automation
Data Parsing
Caching Strategy
Cloud Deployment
CI/CD Workflow
Technical Challenges
Screenshots
Future Roadmap

Rather than focusing only on source code, this repository highlights the complete process of identifying a real operational problem and building a deployed software system to address it.

---

## 🎯 Design Goals

Every feature in Power Control is guided by the same core principles:

Reduce repetitive report collection.
Require valid authorization before accessing reports.
Never bypass the underlying platform's authentication.
Convert unstructured report content into useful data.
Present information through a clear centralized dashboard.
Preserve report state across browser refreshes.
Avoid unnecessary automation when cached data is available.
Keep frontend, backend, automation, and parsing responsibilities separated.
Build report modules that can be expanded independently.
Keep managers focused on decisions rather than manual data entry.
Protect proprietary implementation details.
Maintain a clear deployment and testing workflow.

Power Control is designed not as a collection of isolated scripts, but as a complete reporting pipeline.

---

## 🔄 Development Workflow
Power Control uses separate private repositories for its operational frontend and backend.
Changes follow a complete development and deployment cycle:
Edit Locally
    │
    ▼
Run Local Validation
    │
    ▼
Commit Changes
    │
    ▼
Push to GitHub
    │
    ▼
GitHub Actions Workflow
    │
    ▼
Build and Deploy
    │
    ▼
Verify Cloud Deployment
    │
    ▼
Test the Live Application
    │
    ▼
Inspect Logs and Correct Issues

The frontend is deployed through Firebase Hosting.
The backend is containerized with Docker and deployed through Azure Container Apps.
This workflow has made Power Control an important project not only for browser automation, but also for learning version control, cloud infrastructure, CI/CD, debugging, and production-style deployment practices.

---

## ⚠️ Notes

Power Control is a private operational proof-of-concept.
This repository intentionally excludes production source code.
No credentials, authentication secrets, internal URLs, browser selectors, or proprietary report results are included.
Screenshots will be reviewed and sanitized before being added.
The application requires valid authorization for the underlying reporting platform.
The project does not bypass or weaken the platform's existing authentication.
The public repository documents engineering concepts rather than distributing the operational application.
Additional architecture documentation and development milestones will be added over time.


---

## 🚀 Looking Ahead

Power Control has reached an important milestone.
The application can authenticate an authorized user, automate multiple reports, parse the returned information, present it through a deployed dashboard, cache the results, and restore the dashboard after the browser page is refreshed.
What began as a small attempt to automate repetitive reporting has grown into a complete web application with:

A Cloud-Hosted Frontend
A Containerized Backend
Protected Authentication
Browser Automation
Structured Parsing
Persistent Caching
Automated Deployment

Future development will focus on expanding the number of reports, improving validation, adding historical data, and turning individual report snapshots into longer-term operational analysis.
The goal is not simply to automate a website.
The goal is to build software that gives managers their time back.

---

## 📫 Contact

📧 **Email:** <michael.e.freese.tech@gmail.com>

Open to feedback, collaboration, and software development opportunities.

