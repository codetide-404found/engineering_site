# PRINCEKOO Engineering Backend

This repository contains the **backend API** for the PRINCEKOO Engineering website, developed using **Django REST Framework (DRF)**. The backend handles data management for **apprenticeships** and **appointment bookings**.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Setup / Installation](#setup--installation)
- [API Endpoints](#api-endpoints)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview
PRINCEKOO Engineering Works, established in 1998, provides services such as HVAC duct fabrication, installation, insulation, Trox item installation, and drain pan fabrication/installation.  
This backend allows users to:
- Register and manage apprenticeship applications.
- Schedule and manage appointments with the company.
- Access data through JSON API endpoints for integration with the frontend.

---

## Features
- **User Authentication** (if implemented)
- **Apprenticeship Booking API**: Create, read, update, delete (CRUD) apprenticeship applications.
- **Appointment Booking API**: CRUD operations for appointment scheduling.
- **JSON Responses Only**: No HTML templates; API is ready for frontend integration.
- **Admin Panel**: Manage apprenticeships, appointments, and company data.

---

## Technologies Used
- Python 3.x
- Django 4.x
- Django REST Framework
- SQLite / PostgreSQL (depending on configuration)
- JWT / Token Authentication (if implemented)
- Git & GitHub

---

## Setup / Installation
1. **Clone the repository**  
```bash
git clone https://github.com/your-username/princekoo-backend.git
cd princekoo-backend
