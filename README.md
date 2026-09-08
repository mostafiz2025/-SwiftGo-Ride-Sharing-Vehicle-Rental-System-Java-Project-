# 🚗 SwiftGo - Ride-Sharing & Vehicle Rental Management System

**SwiftGo** is a full-featured desktop application built using **Java Swing and AWT**. The system provides an all-in-one solution for on-demand ride booking, multi-tier vehicle rentals (bicycles, motorcycles, scooters, cars), multi-role account management, simulated digital payment processing (bKash, Nagad, Rocket), and persistent file-based data handling.

Although developed as an academic group assignment, I led the system concept, software architecture design, core implementation, and overall team management.

---

## 📌 Table of Contents
- [Key Features](#-key-features)
- [System Architecture & Class Modules](#-system-architecture--class-modules)
- [Database & Data Persistence](#-database--data-persistence)
- [Project Directory Structure](#-project-directory-structure)
- [Technology Stack](#-technology-stack)
- [Installation & Setup](#-installation--setup)
- [Role & Contributions](#-role--contributions)

---

## 🌟 Key Features

### 1. Multi-Role Authentication & Access Control
* **Three Dedicated User Portals:** Independent login and registration modules for **Customers**, **Drivers**, and **Employees** (`Account.java`, `AccountDriver.java`, `AccountEmployee.java`, `Registration.java`).
* **Admin Verification Modules:** Verification panels to inspect, approve, and manage registered drivers and staff records (`Admin2.java`, `DriverChecking.java`, `EmployeChecking.java`).

### 2. Smart Ride-Sharing & Driver Selection
* Real-time ride request flow allowing riders to choose pick-up/drop-off destinations.
* Dedicated driver inspection screen displaying driver profile pictures, ratings, and vehicle information (`DriverSelection.java`, `DriverInfo.java`).

### 3. Multi-Category Vehicle Rentals
Comprehensive rental options tailored to different commuting needs:
* **Bicycle Rental:** Eco-friendly commuting option for short city trips (`BicycleChoose.java`).
* **Motorcycle / Bike Rental:** Commuter and sports models including Honda Livo, Yamaha R15, and more (`BikeChoose.java`)[cite: 1].
* **Scooter Rental:** Convenient, flexible two-wheeler rentals for city transport (`ScooterChoose.java`)[cite: 1].
* **Car / 4-Wheeler Rental:** Full vehicle rental service for longer trips or family travel (`VehicleChoose.java`)[cite: 1].

### 4. Integrated Digital Payment Gateway (MFS Simulation)
Full interactive payment simulation replicating Bangladesh's leading mobile financial services:
* **bKash Checkout:** Custom UI with mobile number, OTP/PIN validation, and transaction handling (`PaymentBkash.java`)[cite: 1].
* **Nagad Checkout:** Instant merchant payment interface (`PaymentNagad.java`)[cite: 1].
* **Rocket Checkout:** DBBL Rocket mobile wallet payment simulation (`PaymentRocket.java`)[cite: 1].
* **Invoice & Thanksgiving Screen:** Generates a clean digital receipt and confirmation summary (`ThanksGiving.java`)[cite: 1].

### 5. Service Review & Rating System
* Post-trip customer feedback form to rate driver quality and submit written service reviews (`ServiceReview.java`)[cite: 1].

---

## 🏗️ System Architecture & Class Modules

The project is structured according to Object-Oriented Programming (OOP) principles with decoupled responsibilities[cite: 1]:

| Module Category | Java Source Files | Functionality Overview |
| :--- | :--- | :--- |
| **App Entry & Navigation** | `Start.java`, `Frame1.java`[cite: 1] | Application entry point and interactive welcome/landing frame[cite: 1]. |
| **Authentication** | `Account.java`, `AccountDriver.java`, `AccountEmployee.java`, `Registration.java`[cite: 1] | Sign-in, sign-up, and credential verification across customer/driver/employee roles[cite: 1]. |
| **Administration** | `Admin2.java`, `DriverChecking.java`, `EmployeChecking.java`[cite: 1] | Back-office verification for driver documentation and staff profiles[cite: 1]. |
| **Rides & Rentals** | `ChooseRide.java`, `BicycleChoose.java`, `BikeChoose.java`, `ScooterChoose.java`, `VehicleChoose.java`[cite: 1] | Vehicle catalogue browsing and ride type selection[cite: 1]. |
| **Driver Operations** | `DriverSelection.java`, `DriverInfo.java`[cite: 1] | Driver assignment, details display, and ride dispatching[cite: 1]. |
| **Payment Gateways** | `PaymentMethod.java`, `PaymentBkash.java`, `PaymentNagad.java`, `PaymentRocket.java`[cite: 1] | Gateway selector and individual MFS transaction interfaces[cite: 1]. |
| **Post-Trip & Receipt** | `ServiceReview.java`, `ThanksGiving.java`[cite: 1] | User rating sub-system and booking confirmation receipt[cite: 1]. |

---

## 💾 Database & Data Persistence

Rather than requiring an external SQL database server, the application uses a lightweight, self-contained **Java File I/O (`BufferedReader` / `BufferedWriter`)** architecture[cite: 1]:
* `Frame1/Data/Customer.txt`: Persists customer credentials and profile records[cite: 1].
* `Frame1/Data/Driver.txt`: Persists registered and verified driver records[cite: 1].
* `Frame1/Data/Employe.txt`: Persists administrative and operational employee data[cite: 1].

---

## 📂 Project Directory Structure

```text
SwiftGo/
└── Frame1/
    ├── Start.java                   # Main Application Entry Point
    ├── Classes/                     # Business Logic and GUI Frames
    │   ├── Frame1.java              # Home Landing Screen
    │   ├── Account.java             # Customer Account Portal
    │   ├── AccountDriver.java       # Driver Account Portal
    │   ├── AccountEmployee.java     # Employee Account Portal
    │   ├── Registration.java        # User Sign-Up Form
    │   ├── ChooseRide.java          # Ride Category Selection
    │   ├── VehicleChoose.java       # Car Rental Screen
    │   ├── BikeChoose.java          # Motorcycle Rental Screen
    │   ├── BicycleChoose.java       # Bicycle Rental Screen
    │   ├── ScooterChoose.java       # Scooter Rental Screen
    │   ├── DriverSelection.java     # Driver Pick & Assignment
    │   ├── DriverInfo.java          # Driver Details Panel
    │   ├── PaymentMethod.java       # Payment Gateway Router
    │   ├── PaymentBkash.java        # bKash Gateway Interface
    │   ├── PaymentNagad.java        # Nagad Gateway Interface
    │   ├── PaymentRocket.java       # Rocket Gateway Interface
    │   ├── ServiceReview.java       # Rating & Review Subsystem
    │   └── ThanksGiving.java        # Confirmation & Receipt Summary
    ├── Data/                        # Flat-File Database Storage
    │   ├── Customer.txt
    │   ├── Driver.txt
    │   └── Employe.txt
    └── Pictures/                    # UI Graphics, Vehicle Thumbnails & Payment Logos
