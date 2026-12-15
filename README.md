# 🏟️ CampusBook – Smart Campus Sports Facility Booking System

**CampusBook** is a full-stack web application designed to simplify the management and reservation of sports facilities within a college campus. It provides students with an easy-to-use platform to discover sports facilities, check real-time slot availability, book sessions, and manage their reservations.

The platform also provides administrators with tools to manage sports facilities, configure time slots, control booking capacities, and monitor reservations through a centralized dashboard.

Built with **React.js, Node.js, Express.js, and MongoDB**, CampusBook focuses on secure authentication, role-based access control, real-time availability, and reliable booking operations.

---

## ✨ Key Features

### 👨‍🎓 Student Features

- **Secure Authentication:** Register and log in using securely hashed passwords.
- **Browse Sports Facilities:** Explore available sports facilities across the campus.
- **Slot Booking:** Select and reserve available time slots.
- **Real-Time Availability:** Check current slot occupancy before confirming a booking.
- **Booking Management:** View active, upcoming, and previous bookings.
- **Booking Cancellation:** Cancel eligible reservations.
- **Gender-Based Access:** Access facilities and slots according to their gender restrictions.
- **Responsive Interface:** Access the application from desktops, tablets, and mobile devices.

### 🛡️ Admin Features

- **Admin Authentication:** Dedicated administrator login and access.
- **Facility Management:** Create, update, and manage sports facilities.
- **Slot Management:** Create and manage facility-specific time slots.
- **Capacity Management:** Define maximum booking capacity for each slot.
- **Booking Monitoring:** Monitor reservations and slot occupancy.
- **Administrative Control:** Manage facility availability and existing bookings.

### 🔐 Security & Reliability

- JWT-based authentication.
- Password hashing using bcrypt.
- Role-based authorization (Student/Admin).
- Protected API endpoints.
- Server-side input validation.
- MongoDB transactions for concurrent booking operations.
- Prevention of overbooking when multiple users attempt to reserve the last available capacity.
- Gender-based booking restrictions.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Token (JWT) |
| Password Security | bcrypt |
| API Architecture | RESTful APIs |
| Package Manager | npm |
| Development Tools | VS Code, Git, GitHub |

---

## 🏗️ System Architecture

CampusBook follows a three-tier architecture that separates the presentation layer, application logic, and database layer.

```text
                ┌──────────────────────────┐
                │       USERS              │
                │    Students / Admins     │
                └────────────┬─────────────┘
                             │
                             ▼
                ┌──────────────────────────┐
                │     REACT FRONTEND       │
                │                          │
                │  Pages / Components      │
                │  Context / UI            │
                └────────────┬─────────────┘
                             │
                        REST API
                             │
                             ▼
                ┌──────────────────────────┐
                │    NODE.JS + EXPRESS     │
                │                          │
                │ Authentication           │
                │ Authorization            │
                │ Routes / Controllers     │
                │ Business Logic / Services│
                └────────────┬─────────────┘
                             │
                          Mongoose
                             │
                             ▼
                ┌──────────────────────────┐
                │        MONGODB           │
                │                          │
                │ Users                    │
                │ Sports / Facilities      │
                │ Slots                    │
                │ Bookings                 │
                └──────────────────────────┘
```

### Request Processing Flow

1. A student or administrator interacts with the React frontend.
2. The frontend sends an HTTP request to the Express backend.
3. Authentication middleware verifies the JWT token.
4. Authorization middleware checks the user's role and permissions.
5. Controllers process the incoming request.
6. Service-layer logic handles booking rules and business operations.
7. Mongoose communicates with MongoDB.
8. The backend returns the appropriate response to the frontend.

---

## 📂 Project Structure

```text
Campus-book/
│
├── backend/
│   ├── src/
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Slot.js
│   │   │   ├── Booking.js
│   │   │   └── Sport.js
│   │   │
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── bookingRoutes.js
│   │   │   ├── slotRoutes.js
│   │   │   └── sportRoutes.js
│   │   │
│   │   ├── controllers/
│   │   ├── middleware/
│   │   │   ├── authentication
│   │   │   └── authorization
│   │   │
│   │   └── services/
│   │
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── contexts/
│   │   └── assets/
│   │
│   └── package.json
│
├── setup.js
├── package.json
└── README.md
```

---

## 🗄️ Database Design

CampusBook uses MongoDB as its database and Mongoose as its Object Data Modeling (ODM) library.

### 1. Users Collection

Stores student and administrator account information.

| Field | Description |
|---|---|
| name | User's full name |
| email | Unique email address |
| password | Hashed password |
| role | Student or Admin |

**Supported roles:**
- `student`
- `admin`

### 2. Sports / Facilities Collection

Stores information about sports facilities available on campus.

| Field | Description |
|---|---|
| name | Facility name |
| description | Facility details |
| capacity | Facility capacity |
| other fields | Additional facility information |

### 3. Slots Collection

Stores available booking time slots for each facility.

Typical information includes:
- Associated facility ID.
- Booking date.
- Start and end time.
- Maximum capacity.
- Current occupancy.
- Gender restrictions.
- Slot availability.

### 4. Bookings Collection

Stores student booking information.

Typical information includes:
- Student ID.
- Slot ID.
- Facility ID.
- Booking status.
- Booking timestamp.

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Node.js 18 or higher.
- MongoDB (local installation or MongoDB Atlas).
- npm.
- Git.

### Step 1: Clone the Repository

```bash
git clone https://github.com/tarun11845/Campus-book.git

cd Campus-book
```

### Step 2: Install Dependencies

Install root dependencies:

```bash
npm install
```

Install backend dependencies:

```bash
cd backend
npm install
```

Install frontend dependencies:

```bash
cd ../frontend
npm install
```

Return to the root directory:

```bash
cd ..
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the `backend` directory.

```env
MONGODB_URI=mongodb://localhost:27017/campusbook

JWT_SECRET=your-super-secret-jwt-key

PORT=4000

NODE_ENV=development

FRONTEND_URL=http://localhost:5173
```

**Note:** Replace the MongoDB connection string if you are using MongoDB Atlas. Use a strong, private JWT secret and never commit your `.env` file to GitHub.

### Step 4: Start the Backend

Open a terminal in the project root and execute:

```bash
cd backend
npm start
```

Backend server:

```text
http://localhost:4000
```

### Step 5: Start the Frontend

Open another terminal:

```bash
npm run dev --prefix frontend
```

Frontend application:

```text
http://localhost:5173
```

### Step 6: Run Both Together

If the root `package.json` is configured with the appropriate development scripts:

```bash
npm run dev
```

---

## 🌐 Application Access

| Application | URL |
|---|---|
| Student Application | http://localhost:5173 |
| Backend API | http://localhost:4000 |
| Admin Dashboard | http://localhost:5173/admin |

---

## 🔄 How CampusBook Works

### Student Workflow

1. Register for a new account or log in.
2. Browse available sports facilities.
3. Select a preferred sports facility.
4. View available time slots.
5. Check current slot occupancy and capacity.
6. Select an eligible time slot.
7. Confirm the booking.
8. View the reservation in the My Bookings section.
9. Cancel the booking when permitted.

### Admin Workflow

1. Log in using administrator credentials.
2. Navigate to the Admin Dashboard.
3. Select or create a sports facility.
4. Create and configure time slots.
5. Define slot capacity and access restrictions.
6. Monitor bookings and current occupancy.
7. Manage facilities and slots when required.

---

## ⚡ Concurrent Booking and Overbooking Prevention

One of the important challenges in a sports facility booking system is handling multiple users attempting to book the same slot simultaneously.

For example:

- A slot has a maximum capacity of 10 students.
- Currently, 9 students have booked the slot.
- Two students attempt to book the final available position simultaneously.

Without proper concurrency control, both requests could incorrectly succeed, resulting in overbooking.

CampusBook uses MongoDB transactions to maintain booking consistency.

**Expected booking behavior:**

```text
           Available Capacity = 1
                    |
          ┌─────────┴─────────┐
          ▼                   ▼
       Student A           Student B
          |                   |
          └─────────┬─────────┘
                    ▼
             Booking Request
                    |
                    ▼
          Database Transaction
                    |
             Capacity Check
                    |
          ┌─────────┴─────────┐
          ▼                   ▼
     First Valid          Second Request
       Booking             Rejected
          |                   |
          ▼                   ▼
      Success            Slot Full
```

The transaction ensures that concurrent booking operations are handled consistently, provided all booking and capacity updates participate in the same transaction.

---

## 🔑 Authentication and Authorization

CampusBook implements JWT-based authentication to secure communication between the frontend and backend.

**Authentication Process:**

1. User submits login credentials.
2. Backend validates the credentials.
3. Password is compared using bcrypt.
4. A JWT token is generated after successful authentication.
5. The frontend uses the token for protected API requests.
6. Backend middleware verifies the token before granting access.

**Role-Based Access Control:**

| Operation | Student | Admin |
|---|:---:|:---:|
| Register / Login | ✅ | ✅ |
| Browse Facilities | ✅ | ✅ |
| Book Slots | ✅ | ❌ |
| View Own Bookings | ✅ | ❌ |
| Cancel Eligible Booking | ✅ | ❌ |
| Create Facilities | ❌ | ✅ |
| Manage Slots | ❌ | ✅ |
| Monitor Bookings | ❌ | ✅ |

*The permissions shown represent the intended role separation and should match the actual backend implementation.*

---

## 📸 Screenshots

Add screenshots of your application here to demonstrate its functionality.

Suggested screenshots:

- Student Login and Registration.
- Student Dashboard.
- Sports Facilities Page.
- Available Time Slots.
- Booking Confirmation.
- My Bookings Page.
- Admin Dashboard.
- Facility and Slot Management.

Example:

```markdown
![Student Dashboard](screenshots/student-dashboard.png)

![Admin Dashboard](screenshots/admin-dashboard.png)
```

---

## 🚀 Future Enhancements

Potential improvements for future versions include:

- Email and notification integration for booking confirmations.
- QR-code-based booking verification.
- Payment integration for paid sports facilities.
- Advanced analytics for facility utilization.
- Booking history and downloadable reports.
- Automated waitlist management for fully booked slots.
- Calendar integration for booking schedules.
- Automated testing and deployment using CI/CD.
- Cloud deployment with production monitoring.

---

## 🎯 Project Objectives

CampusBook aims to:

- Digitize the campus sports facility booking process.
- Reduce manual booking and administrative workload.
- Improve transparency in slot availability.
- Prevent overbooking through reliable database operations.
- Provide secure access based on user roles.
- Improve the overall student experience.

---

## 👨‍💻 Author

**Tarun Kumar**

GitHub: [@tarun11845](https://github.com/tarun11845)

---

## 📄 License

This project is available under the license specified in the repository.

---

⭐ If you find this project useful, consider giving the repository a star!
