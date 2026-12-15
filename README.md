CampusBook
A full-stack web application for managing and booking sports facilities at a college campus. CampusBook allows students to view available facilities, book time slots, manage their bookings, and cancel bookings when required. Admins can create and manage slots and monitor bookings.

The system is designed to provide secure authentication, role-based access, real-time slot availability, capacity management, and safe concurrent booking.

Features
Student Features
User Authentication – Secure student registration and login
Browse Facilities – View available sports facilities and their slots
Slot Booking – Book an available slot for a selected facility
Real-time Availability – View current slot occupancy before booking
Booking Management – View all active and previous bookings
Booking Cancellation – Cancel eligible bookings
Gender-based Access – Access slots according to facility/slot gender restrictions
Responsive UI – Works across desktop, tablet, and mobile devices
Admin Features
Admin Authentication – Separate admin access
Slot Management – Create and manage facility slots
Booking Monitoring – Monitor bookings and slot occupancy
Facility Management – Manage sports facilities and their availability
Capacity Management – Set and monitor the maximum capacity of slots
Security & Reliability
JWT-based authentication
Password hashing using bcrypt
Role-based authorization
Protected API routes
Input validation
MongoDB transactions for concurrent bookings
Prevention of overbooking when multiple users try to book the last available slot
Quick Start
Prerequisites
Make sure you have the following installed:

Node.js 18 or higher
MongoDB
npm
Installation
1. Clone the Repository
git clone https://github.com/bharath-h/Campus-book-main/tree/main/Campus-book-main
cd Campus-book
2. Install Dependencies
Install the root, backend, and frontend dependencies:

npm install
cd backend
npm install
cd ..
cd frontend
npm install
cd ..
3. Configure Environment Variables
Create a .env file inside the backend folder.

MONGODB_URI=mongodb://localhost:27017/campusbook

JWT_SECRET=your-super-secret-jwt-key

PORT=4000
NODE_ENV=development

FRONTEND_URL=http://localhost:5173
If you are using a MongoDB Atlas database, replace the MONGODB_URI with your Atlas connection string.

Running the Application
Start Backend
npm start
The backend will run on:

http://localhost:4000
Start Frontend
Open another terminal:

npm run dev --prefix frontend
The frontend will run on:

http://localhost:5173
Run Both Together
If the root project is configured with the required scripts:

npm run dev
Access Points
Service	URL
Frontend	http://localhost:5173
Backend API	http://localhost:4000
Admin Panel	http://localhost:5173/admin
How CampusBook Works
For Students
Create an account or log in.
Browse available sports facilities.
Select a facility.
View available time slots.
Check the current slot capacity.
Select an available slot.
Confirm the booking.
View the booking under My Bookings.
Cancel the booking when permitted.
For Admins
Log in using an admin account.
Open the Admin Panel.
Select the required sports facility.
Create or manage available time slots.
Set slot capacity and other restrictions.
Monitor bookings and occupancy.
Manage existing slots when required.
System Architecture
CampusBook follows a three-tier architecture:

┌─────────────────────────────┐
│        React Frontend       │
│                             │
│  Components / Pages /       │
│  Contexts / UI              │
└──────────────┬──────────────┘
               │
               │ HTTP / REST API
               ▼
┌─────────────────────────────┐
│      Node.js + Express      │
│                             │
│ Routes → Controllers →      │
│ Services → Models           │
└──────────────┬──────────────┘
               │
               │ Mongoose
               ▼
┌─────────────────────────────┐
│          MongoDB            │
│                             │
│ Users / Facilities / Slots  │
│ Bookings                    │
└─────────────────────────────┘
Request Flow
User
 ↓
React Frontend
 ↓
Express API
 ↓
Authentication / Authorization
 ↓
Controller
 ↓
Service / Business Logic
 ↓
Mongoose Models
 ↓
MongoDB
Project Structure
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
│   │   │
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
Database Design
CampusBook uses MongoDB with Mongoose.

Users
Stores student and administrator information.

User
├── name
├── email
├── password
└── role
Possible roles:

student
admin
Passwords are securely hashed before being stored.

Sports / Facilities
Stores information about the sports facilities available in the campus.

Sport
├── name
├── description
├── capacity
└── other fac
