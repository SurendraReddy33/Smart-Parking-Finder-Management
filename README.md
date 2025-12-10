# 🅿️ Smart Parking Finder

Smart Parking Finder is a real-time parking management system built using **FastAPI**, **MongoDB**, and **JWT authentication**.  
It helps users **search, locate, and reserve available parking slots** in a city, while admins can manage parking areas and slots efficiently.

---

## 🚀 Features

- 🔐 **User Authentication**
  - Register, login using JWT-based authentication
  - Secure access to user-specific operations

- 📍 **Real-Time Slot Availability**
  - View available / occupied slots in a selected parking area
  - Search by **city / area / parking lot**

- 🅿️ **Parking Slot Management**
  - Book a slot
  - Cancel a booking
  - Release a slot when the vehicle exits

- 🧑‍💼 **Role-Based Access**
  - **User**: search & book parking slots
  - **Admin**: manage parking lots and slots (create, update, delete)

- 🗺️ **Location Integration (Pluggable)**
  - Support for integrating external **location / city lookup APIs**
  - Flexible design for future integration with Google Maps or similar APIs

- 📊 **Scalable Design**
  - MongoDB schema designed for easy scaling across multiple cities and parking locations

---

## 🛠️ Tech Stack

- **Backend:** FastAPI
- **Database:** MongoDB
- **Auth:** JWT (JSON Web Token)
- **ORM / Driver:** `motor` / `pymongo` (based on your implementation)
- **Server:** Uvicorn
- **Others:** Pydantic for models, Python 3.x

---

## 🧱 High-Level Architecture

1. **FastAPI Backend**
   - Exposes REST APIs for auth, parking lots, slots, and bookings

2. **MongoDB**
   - Stores users, parking lots, slots, and booking information

3. **JWT Authentication**
   - Used to protect private endpoints and identify user roles

4. **External City / Location API (Optional)**
   - Used to validate or fetch city/area information when searching for parking

---

## 📂 Project Structure (Example)

> Adjust this section according to your actual project folders.

```bash
smart-parking-finder/
├── app/
│   ├── main.py
│   ├── config.py
│   ├── models/          # Pydantic models
│   ├── schemas/         # Request/response schemas
│   ├── routes/          # API routes (auth, parking, booking)
│   ├── services/        # Business logic
│   ├── db/              # DB connection and collections
│   └── utils/           # Helper functions (JWT, hashing, etc.)
├── requirements.txt
├── .env.example
└── README.md
