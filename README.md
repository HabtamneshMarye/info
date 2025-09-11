
## Overview

Halicare is a healthcare platform that addresses the challenges faced by HIV/AIDS patients due to the closure of USAID-funded clinics. By connecting patients with operational clinics and counseling centers, Halicare ensures access to critical medical and counseling services. The platform supports two main user types—patients and clinicians—and provides a robust, scalable backend with a well-defined database schema to manage users, centers, services, ARV availability, and appointments.

## Features

* **User Management:** Secure registration and authentication for patients and clinicians.
* **Clinic and Service Directory:** Comprehensive database of operational clinics, their services (e.g., HIV testing, ARV refills, counseling), and geolocation data.
* **Appointment Booking:** Patients can book appointments with clinics, including transfer letter uploads for new patients.
* **ARV Availability Tracking:** Real-time updates on ARV stock availability at clinics.
* **Scalable Architecture:** Modular Django-based backend for easy integration and maintenance.
* **Secure Data Handling:** Robust authentication and data encryption to protect sensitive patient information.

## Technology Stack

* **Python 3.13+:** Modern Python for reliable development.
* **Django 4.2+:** A high-level web framework for rapid development.
* **Django REST Framework:** For building secure and scalable APIs.
* **PostgreSQL:** A robust relational database for managing healthcare data.
* **drf-yasg:** Generates interactive Swagger documentation.
* **Token Authentication:** Secure access to APIs and user sessions.

## Getting Started

### Prerequisites

Ensure you have the following installed:
* Python 3.13 or higher
* pip package manager
* Virtual environment tool (e.g., venv)
* PostgreSQL database

## Installation

### 1.Clone the Repository:
   
   | bash |
   |----------|
   git clone https://github.com/akirachix/halicare-backend.git
   |----------|
    cd halicare-backend

### 2.Create and Activate a Virtual Environment: Linux/macOS:
   
   | bash |
   |----------|
   |python -m venv halicareenv |
   |source halicareenv/bin/activate|

   ## Windows
   | cmd |
   |----------|
   |python -m venv halicareenv |
   |halicareenv\Scripts\activate|

### 3.Install Dependencies:
   
   | bash |
   |----------|
   |uv pip install -r requirements.txt |

### 4. Configure Environment Variables:
   
  *Update settings.py with our database credentials, secret keys, and static/media paths.
  
  *Example .env file:

   | bash |
   |----------|
   |SECRET_KEY = os.environ.get('SECRET_KEY', 'fallback-insecure-key-for-dev-only') |

   |DEBUG=True |

### 5.Run Database Migrations:
   
   | bash |
   |----------|
   |python manage.py migrate|
   
### 6.Create a Superuser:
   
   | bash |
   |----------|
   |python manage.py createsuperuser|
   
### 7.Create a Superuser:
    
   | bash |
   |----------|
   |python manage.py collectstatic|

## 8.Start the Development Server:
    
   | bash |
   |----------|
   |python manage.py runserver|
   
## 9.Access the Application:
    
 *Local server: http://localhost:8000
 *Admin panel: http://localhost:8000/admin

 ## API Documentation
 
 Explore Halicare’s API endpoints through interactive documentation:
 
 - **Swagger UI:** http://127.0.0.1:8000/apischema/swagger-ui/
 - **Redoc:** http://127.0.0.1:8000/api/schema/redoc/ 

