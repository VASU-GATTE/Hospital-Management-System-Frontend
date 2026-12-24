# Hospital Management System – Frontend

A web-based Hospital Management System interface built using **HTML, CSS, JavaScript, Bootstrap, and Fetch API**. It provides interfaces for managing doctors, patients, and hospital visits through REST API integration with a Spring Boot backend.

## Features

### Dashboard
- Central navigation interface.
- Access to doctor, patient, and appointment modules.

### Doctor Management
- Add doctor information.
- Display doctor records.
- Search doctors using their ID.
- Edit doctor information.
- Delete doctor records.

### Patient Management
- Register patients.
- Display patient records.
- Search patients by ID.
- Edit patient information.
- Delete patient records.

### Appointment / Visit Interface
- Select doctors and patients.
- Enter appointment details.
- Capture visit date, symptoms, weight, temperature, blood pressure, and payment mode.
- Connect to the backend visit API.

*Note: The appointment creation and listing flow needs further frontend integration fixes before all appointment operations can be considered complete.*

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling |
| JavaScript | Application logic |
| Bootstrap 5 | Responsive UI components |
| Fetch API | Backend communication |
| Axios | HTTP requests |
| Vercel | Frontend hosting configuration |

## Application Structure

```text
Hospital-Management-System-Frontend/
│
├── index.html
├── doctors.html
├── patients.html
├── Appointments.html
│
├── css/
│   └── style.css
│
├── js/
│   ├── doctors.js
│   ├── patients.js
│   └── Appointments.js
│
└── vercel.json
```

## Backend Integration

The frontend communicates with the Spring Boot backend using REST APIs.

| Module | API Endpoint |
|---|---|
| Doctors | `/doctors` |
| Patients | `/patients` |
| Visits | `/visits` |

The frontend uses JavaScript Fetch API for most requests and Axios for a patient lookup in the appointment module.

## Getting Started

### Prerequisites
- A modern web browser.
- Visual Studio Code.
- VS Code Live Server extension.
- Java and MySQL for running the backend.

### 1. Clone the repository

```bash
git clone https://github.com/VASU-GATTE/Hospital-Management-System-Frontend.git
cd Hospital-Management-System-Frontend
```

### 2. Start the backend

Clone and run the [Hospital Management System Backend](https://github.com/VASU-GATTE/Hospital-Management-System-Backend).

The backend should be available at:

`http://localhost:8080`

### 3. Configure the frontend API URLs for local development

The committed frontend currently uses `/api` routes, which are forwarded by the Vercel rewrite configuration.

For local development, change the API constants in the JavaScript files to point directly to the local backend.

In `js/doctors.js`:

```javascript
const API = "http://localhost:8080/doctors";
```

In `js/patients.js`:

```javascript
const API = "http://localhost:8080/patients";
```

In `js/Appointments.js`:

```javascript
const DOC_API = "http://localhost:8080/doctors";
const PAT_API = "http://localhost:8080/patients";
const API = "http://localhost:8080/visits";
```

### 4. Run the frontend

Open the project folder in VS Code.

Right-click `index.html` and select **Open with Live Server**.

The frontend will open in your browser.

## Deployment Configuration

The repository contains a `vercel.json` rewrite configuration that forwards frontend requests beginning with `/api/` to the configured backend host.

The backend host must remain available for the deployed frontend to communicate with the APIs.

## Related Repository

**Backend:** [Hospital Management System – Backend](https://github.com/VASU-GATTE/Hospital-Management-System-Backend)

## Developer

**Vasu Krishna Gatte**

- [GitHub Profile](https://github.com/VASU-GATTE)
- [Portfolio](https://vasukrishnadev.vercel.app/)

---

*Frontend interface for a Java Spring Boot Hospital Management System.*
