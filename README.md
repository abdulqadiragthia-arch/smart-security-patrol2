# Smart Security Patrol System

A modern, production-ready cloud-based patrol monitoring system for security guards that uses GPS geofencing, QR codes, and NFC tags to verify patrol checkpoints and generate automated reports.

---

## Technical Stack
* **Frontend**: React.js, Tailwind CSS, Vite, Leaflet.js (OpenStreetMap), IndexedDB for offline queue.
* **Backend**: Node.js, Express.js, JWT Authentication, Multer file uploads, PDFKit report generation, XLSX spreadsheet exporter.
* **Database**: PostgreSQL (UUID Primary Keys, performance indexing).
* **Orchestration**: Docker & Docker Compose.

---

## Getting Started

### Method A: Docker Compose Orchestration (Recommended)
This runs the database, backend API, and compiled frontend production bundle together immediately.

1. Ensure **Docker Desktop** is running on your machine.
2. Open terminal in the project directory:
   ```bash
   cd C:\Users\Agthia\.gemini\antigravity\scratch\smart-security-patrol
   ```
3. Boot the environment:
   ```bash
   docker-compose up --build
   ```
4. Once running:
   * **Frontend Client**: Access at `http://localhost:3000`
   * **Backend REST API**: Access at `http://localhost:5000`
   * **Database**: Automatically runs on `localhost:5432` and imports `schema.sql` migrations.

---

### Method B: Local Node.js Development Setup
Requires a local PostgreSQL instance running.

#### 1. Database Setup
1. Create a database named `patrol_db` in PostgreSQL.
2. Run the migration script located in `backend/src/db/schema.sql` to generate the 12 tables and roles.

#### 2. Backend Config & Run
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install npm dependencies:
   ```bash
   npm install
   ```
3. Set environment parameters in `backend/.env` (default template provided).
4. Run in development mode (launches hot-reload server at `http://localhost:5000`):
   ```bash
   npm run dev
   ```

#### 3. Frontend Config & Run
1. Open a new terminal in the frontend directory:
   ```bash
   cd frontend
   ```
2. Install client dependencies:
   ```bash
   npm install
   ```
3. Start the Vite React client (runs at `http://localhost:3000` with hot module reloading):
   ```bash
   npm run dev
   ```

---

## System Credentials (Seeded Demo Accounts)

On application boot, the backend check-seeder automatically populates the database with default accounts if empty:

| Role | Username | Password | Purpose |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` | Full access, CRUD guards/checkpoints/schedules, PDF exports |
| **Supervisor** | `supervisor` | `supervisor123` | Watch active pings on map, review incidents, export data |
| **Security Guard**| `guard` | `guard123` | Perform active patrol tours, verify NFC/QR/GPS, upload logs |

---

## REST API Documentation

All API endpoints are prefixed with `/api/v1`.

### 1. Authentication Module (`/api/v1/auth`)

#### User Login
* **URL**: `/login`
* **Method**: `POST`
* **Request Payload**:
  ```json
  { "username": "admin", "password": "admin123" }
  ```
* **Success Response**: `200 OK`
  ```json
  {
    "success": true,
    "token": "eyJhbGciOi...",
    "user": { "id": "uuid", "username": "admin", "role": "admin", "fullName": "System Admin" }
  }
  ```

#### Get Current User Profile
* **URL**: `/me`
* **Method**: `GET`
* **Headers**: `Authorization: Bearer <token>`
* **Success Response**: `200 OK`
  ```json
  {
    "success": true,
    "user": { "id": "uuid", "username": "admin", "email": "admin@patrol.com", "role": "admin" }
  }
  ```

#### Create Security Guard User
* **URL**: `/users`
* **Method**: `POST`
* **Headers**: `Authorization: Bearer <token>` (Admin only)
* **Request Payload**:
  ```json
  {
    "username": "guard2",
    "email": "guard2@patrol.com",
    "password": "password123",
    "roleName": "guard",
    "fullName": "Sarah Smith",
    "phone": "+971501234567"
  }
  ```

---

### 2. Patrol Routes & Checkpoints Module (`/api/v1/routes`)

#### Create Patrol Route
* **URL**: `/`
* **Method**: `POST`
* **Headers**: `Authorization: Bearer <token>` (Admin only)
* **Payload**:
  ```json
  { "name": "Warehouse Sector A", "description": "Weekly perimeter checkpoints" }
  ```

#### Create Patrol Checkpoint (Location)
* **URL**: `/checkpoints/create`
* **Method**: `POST`
* **Headers**: `Authorization: Bearer <token>` (Admin only)
* **Payload**:
  ```json
  {
    "routeId": "route-uuid",
    "name": "Cargo Loading Dock 4",
    "latitude": 24.4539,
    "longitude": 54.3773,
    "geofenceRadius": 20,
    "patrolFrequencyMinutes": 120,
    "sequenceOrder": 1
  }
  ```
  *(Note: QR Hash and NFC UID are cryptographically auto-generated on submission if custom strings are omitted).*

---

### 3. Patrol Logs & GPS tracking (`/api/v1/patrols`)

#### Check-In Checkpoint (Online Verification)
* **URL**: `/check-in`
* **Method**: `POST`
* **Headers**: `Authorization: Bearer <token>` (Guard only)
* **Payload**:
  ```json
  {
    "checkpointId": "checkpoint-uuid",
    "routeId": "route-uuid",
    "latitude": 24.4539,
    "longitude": 54.3773,
    "qrCodeHash": "QR_XYZ123",
    "nfcTagUid": "NFC_ABC987",
    "notes": "Gate locked, no anomalies."
  }
  ```
  *Calculates Haversine distance. Rejects check-in with `400 Bad Request` if distance exceeds geofence radius.*

#### Sync Offline logs
* **URL**: `/sync-offline`
* **Method**: `POST`
* **Payload**:
  ```json
  {
    "logs": [
      {
        "checkpointId": "uuid",
        "routeId": "uuid",
        "latitude": 24.4539,
        "longitude": 54.3773,
        "checkedInAt": "2026-06-19T18:00:00.000Z",
        "notes": "Offline checkin"
      }
    ]
  }
  ```

---

### 4. Incident Reports Module (`/api/v1/incidents`)

#### Submit Incident
* **URL**: `/`
* **Method**: `POST`
* **Headers**: `Authorization: Bearer <token>`
* **Content-Type**: `multipart/form-data`
* **Parameters**:
  * `checkpointId` (optional)
  * `category` (`Security`, `Safety`, `Maintenance`, `Emergency`, `Visitor`)
  * `description` (text)
  * `latitude` (decimal)
  * `longitude` (decimal)
  * `photo` (binary image upload)
* **Behavior**: If category is `Emergency`, an automated high-priority alert is saved for supervisors and admins.

---

### 5. Statistics & Report Exports (`/api/v1/stats`)

#### Export History Report
* **URL**: `/export?format=pdf|excel|csv&startDate=yyyy-mm-dd&endDate=yyyy-mm-dd&guardId=uuid`
* **Method**: `GET`
* **Headers**: `Authorization: Bearer <token>` (Admin/Supervisor)
* **Behavior**: Stream/download the report file directly.
