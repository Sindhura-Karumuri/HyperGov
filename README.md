# 🏛️ HyperGov – Hyperlocal Governance Engine

### A Geofencing-Based Civic Transparency Platform for Smart and Connected Communities

HyperGov is a civic technology platform designed to improve transparency and citizen engagement in public infrastructure development. It uses geofencing and location-aware services to connect citizens with nearby development projects, providing access to project updates, budget information, progress tracking and government communication.

The platform combines geospatial technology, interactive data visualization and digital governance workflows to make public development information more accessible and transparent.

## 🎯 Problem Statement

Citizens often lack convenient access to information about public infrastructure projects in their neighbourhoods, including project progress, allocated budgets and ongoing development activities.

HyperGov addresses this challenge through a location-aware platform that helps citizens discover nearby development projects while enabling government administrators to manage project information, monitor progress and communicate updates.

## 🚀 Key Features

### 📍 1. Geofencing and Location-Aware Services
- Location-based identification of nearby development projects.
- Distance calculations using the Haversine formula.
- Location-aware project notifications.
- Access to relevant public infrastructure information.

### 📊 2. Interactive Citizen Dashboard
- Personalized civic engagement dashboard.
- Project progress and activity tracking.
- Interactive charts and visualizations.
- Location services and weather widget integration.
- Notification interface for project updates.

### 💰 3. Budget Transparency
- Project-wise budget information.
- Financial visibility into development activities.
- Interactive budget visualizations.
- Monitoring of project progress and financial data.

### 🏛️ 4. Government Administration
- Administrative dashboard for project management.
- Create, update and manage development projects.
- Budget management workflows.
- Citizen communication tools.
- Project progress monitoring.

### 📈 5. Analytics and Insights
- Six interactive charts covering budget, status, engagement, geographic distribution, response time and feedback.
- Project timeline tracking.
- Civic engagement metrics.
- Data-driven project monitoring.

## 🧠 AI and Governance Intelligence

The project repository also contains dedicated components for exploring AI/ML-powered governance workflows.

- `agent/` – Governance intelligence and agent-related components.
- `ml_service/` – Machine learning service integration.
- Backend integration for connecting intelligent components with application workflows.

These components provide a foundation for extending the platform with intelligent public-service applications.

*Refer to the source code and development documentation for the current implementation status of individual AI/ML capabilities.*

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| ORM | Prisma |
| Data Visualization | Chart.js |
| Authentication | bcryptjs, Session Management |
| Geospatial Computing | Geolocation API, Haversine Formula |
| AI/ML Integration | Python-based ML service, Governance Intelligence Components |

## 🏗️ System Architecture

```text
             CITIZEN / ADMIN
                    |
                    v
             FRONTEND APPLICATION
              HTML, CSS, JavaScript
                    |
                    v
              EXPRESS SERVER
               Node.js APIs
                    |
          +---------+----------+
          |         |          |
          v         v          v
      PostgreSQL Geofencing  AI/ML Services
      + Prisma   Service     & Agent Components
          |         |          |
          +---------+----------+
                    |
                    v
           ANALYTICS & INSIGHTS
```

## 📱 Application Modules

| Module | Description |
|---|---|
| Home | Platform overview and features |
| Authentication | Citizen and administrator authentication |
| Citizen Dashboard | Personalized civic engagement interface |
| Analytics | Project and budget visualizations |
| Geofencing | Location-based project proximity detection |
| Project Management | Development project administration |
| Admin Panel | Government project and budget management |

## 👩‍💻 My Contributions

As a contributor to HyperGov, I worked across multiple areas of the application:

- **Frontend Development:** Contributed to dashboard interfaces, interactive components and data visualization.
- **Backend Development:** Worked on backend APIs and application workflows.
- **Database Integration:** Contributed to database implementation and integration using PostgreSQL and Prisma ORM.
- **AI/ML Components:** Contributed to AI/ML-related components and governance intelligence development.

Working across these areas gave me practical experience in integrating frontend interfaces, backend services, databases, geospatial functionality and intelligent application components.

## 🌆 Relevance to Smart-City Development

HyperGov explores technology applications that are relevant to digital governance and smart-city initiatives:

- **Citizen-Centric Services:** Making public development information easier to access.
- **Geospatial Intelligence:** Connecting location data with infrastructure project information.
- **Digital Governance:** Supporting digital workflows for public project administration.
- **Data-Driven Monitoring:** Presenting project progress and budget information through analytics.
- **Public Transparency:** Improving visibility into local development activities.

These capabilities provide a foundation for exploring digital solutions relevant to Amaravati's smart-city ecosystem.

## 📸 Application Screenshots

### Citizen Dashboard

![HyperGov Dashboard](public/images/h1.png)

### Analytics Dashboard

![HyperGov Analytics](public/images/h2.png)

### Governance Interface

![HyperGov Governance Interface](public/images/h3.png)

## ⚙️ Installation and Setup

### Prerequisites
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Sindhura-Karumuri/HyperGov.git
cd HyperGov
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

Configure the required database connection and application settings.

### 4. Configure the Database

```bash
npx prisma generate
npx prisma db push
```

### 5. Start the Application

```bash
npm start
```

Access the application at:

- Home: http://localhost:3000
- Dashboard: http://localhost:3000/dashboard.html
- Analytics: http://localhost:3000/analytics.html

### Development Commands

```bash
# Development server
npm run dev

# Open Prisma Studio
npx prisma studio

# Run database migrations
npx
