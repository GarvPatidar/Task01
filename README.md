# Full Stack Landing Page and Admin Panel

## Introduction
This project is a full stack web application that includes a public landing page along with an admin panel.
The landing page is used to display projects, client feedback, and provides options for users to contact
and subscribe to newsletters. All the information shown on the landing page is fetched dynamically
from the backend.

The admin panel is created to manage the content of the application. From the admin panel, projects
and client details can be added, and all contact form responses and newsletter subscriptions can be viewed
in one place.

---

## Application Features

### Landing Page
- Displays all projects fetched from the backend
- Each project shows an image, name, description, and a non-functional read more button
- Shows client testimonials with image, description, name, and designation
- Contact form to collect full name, email address, mobile number, and city
- Newsletter subscription section to collect user email addresses
- Simple and responsive user interface based on the given reference design

---

### Admin Panel
- Add and manage project details including image, name, and description
- Add and manage client information such as image, name, description, and designation
- View all contact form submissions sent from the landing page
- View all subscribed newsletter email addresses
- Clean and easy-to-use dashboard for data management

---

## Project Structure

alok-projects/
│
├── frontend/   Landing page and admin panel user interface  
├── backend/    Backend APIs and server-side logic  
└── README.md

---

## Technologies Used
- Frontend: HTML, CSS, JavaScript, React
- Backend: Node.js with Express
- Database: MongoDB Atlas (Free Tier)
- Image Handling: Multer and cloud-based storage
- API Style: RESTful APIs

---

## Working Flow
- The frontend communicates with the backend using API requests.
- Project and client data is stored in the database and fetched dynamically.
- Contact form and newsletter subscription data is saved in the database.
- The admin panel retrieves and displays all submitted data for management.

---

## Deployment
- Frontend and backend are deployed on cloud platforms.
- The database is hosted on MongoDB Atlas using a free-tier cluster.
- All required links and resources are publicly accessible.

---

## Purpose
This project was developed to demonstrate full stack development skills including frontend development,
backend API creation, database handling, and cloud deployment.
