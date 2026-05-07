<div align="center">

# 🚗 Carnest

> ### Ride Sharing Made Simple

</div>

<p align="center">
  <a href="http://carnest.xyz" target="_blank">
    <img src="https://img.shields.io/badge/Live%20Demo-carnest.xyz-brightgreen?style=for-the-badge&logo=world" alt="Live Demo">
  </a>
</p>

**Carnest** is a modern ride-sharing application designed to simplify carpooling. It enables users to publish rides with their journey details, allowing other users to conveniently book available seats within the same platform. The project addresses key transportation challenges including traffic congestion, high commuting costs, and environmental impact by providing an intuitive, scalable, and secure solution.

---

### ⭐ Key Features

* ✅ **Seamless Ride Management**: Easily publish a ride or find and book a seat in an existing one.
* ✅ **Proximity Search**: Utilizes the **Haversine Formula** to allow users to search for rides within a specified radius from their start and end locations, ensuring accurate and relevant results.
* ✅ **Real-Time Messaging**: In-app chat functionality built with **Django Channels and Redis** allows for instant communication between drivers and riders.
* ✅ **User-Centered Design**: A clean, intuitive, and responsive user interface built with Material UI ensures a smooth and satisfying user experience.
* ✅ **Secure & Scalable**: Designed with a security-first approach to protect user data and built on a scalable architecture to support future growth.

---

### 🛠️ Tech Stack & Architecture

#### **Frontend**
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white" alt="Redux">
  <img src="https://img.shields.io/badge/Material%20UI-007FFF?style=for-the-badge&logo=mui&logoColor=white" alt="Material UI">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
</p>
The frontend is a dynamic SPA built with React. It uses Redux for centralized state management and RTK Query for API data fetching. The Google Maps API is integrated for geospatial functionalities.

<br>

#### **Backend**
<p>
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=green" alt="Django">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/redis-%23DD0031.svg?&style=for-the-badge&logo=redis&logoColor=white" alt="Redis">
</p>
The backend is powered by a robust Django application. PostgreSQL serves as the relational database, and real-time features are handled by Django Channels with Redis as the message broker.

<br>

#### **DevOps**
<p>
  <img src="https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="Gitlab CI/CD">
</p>
The application is deployed on AWS with a fully automated CI/CD pipeline.

* **Frontend**: Deployed to an **AWS S3 bucket**.

* **Backend**: Containerized using **Docker** and deployed to **AWS ECS**.

* **Secrets**: Managed securely via **AWS Secrets Manager**.

---
