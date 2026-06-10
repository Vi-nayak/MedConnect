# MediConnect 🏥

MediConnect is a smart clinical patient flow, scheduling, and dynamic queue management platform. It uses a modern tech stack to connect patients with clinics, optimize queue times via an AI Triage engine, and provide real-time updates through WebSockets.

---

## 🚀 Key Features

*   **Smart Appointment Booking**: Schedule appointments based on real-time doctor availability and specialization.
*   **Dynamic Queue Management**: Automated check-ins and real-time patient queue updates.
*   **AI-Powered Triage**: Classify patient symptoms using a machine learning model to estimate triage levels and optimize waiting lists.
*   **Interactive Maps**: Locate nearby clinics and view real-time traffic/distance metrics (using Leaflet and Google Maps API).
*   **Real-time Notifications**: Direct system-to-patient updates via WebSocket connections for queue updates and schedule changes.
*   **Secure Healthcare Records**: Role-based access control (RBAC), JWT authentication, and AES-256 encryption for Patient Health Information (PHI).

---

## 🛠️ Technology Stack

### Backend
*   **Framework**: Spring Boot 3.2.2 (Java 17+)
*   **Security**: Spring Security & JSON Web Tokens (JWT)
*   **Database**: PostgreSQL (Production) / H2 in-memory (Development)
*   **Messaging**: Apache Kafka (Optional event-streaming)
*   **APIs**: REST APIs & WebSockets (`spring-websocket`)

### Frontend
*   **Framework**: React 18 (Vite)
*   **Routing**: React Router DOM v6
*   **Maps**: Leaflet & React Leaflet (OpenStreetMap)
*   **Real-time**: `@stomp/stompjs` & `sockjs-client`
*   **Styling**: Vanilla CSS with custom modern themes

---

## 🏗️ Project Structure

```text
MediConnect/
├── backend/                  # Spring Boot backend application
│   ├── src/main/java/        # Java source code
│   └── src/main/resources/   # Application configuration (application.yml)
├── frontend/                 # Vite + React frontend application
│   ├── src/components/       # Reusable React components
│   ├── src/pages/            # Dashboard, booking, and map views
│   └── public/               # Static assets
└── docker-compose.yml        # Docker composition for database, backend, frontend, and Kafka
```

---

## 🏃 Getting Started

### Prerequisites
*   **Java**: JDK 17 or newer
*   **Maven**: 3.8+
*   **Node.js**: v18+ & npm

### Running the Services Locally

#### 1. Backend Server
Navigate to the `backend` directory and run:
```bash
cd backend
mvn spring-boot:run
```
The server will start at `http://localhost:8080` with H2 console enabled at `http://localhost:8080/h2-console`.

#### 2. Frontend Server
Navigate to the `frontend` directory, install dependencies, and start the development server:
```bash
cd frontend
npm install
npm run dev
```
The development server will run at `http://localhost:5173/`.
