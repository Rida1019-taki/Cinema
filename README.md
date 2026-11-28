<div align="center">

# 🎬 Cinema Ticketing & Screening Suite
### Object-Oriented Theater Management & Seat Reservation Engine in Java

[![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![OOP](https://img.shields.io/badge/Paradigm-Object--Oriented_Design-brightgreen?style=for-the-badge)](#-architecture)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<p align="center">
  A Java application modeling cinema multiplex operations: screening schedules, movie catalogs, theater hall capacities, and real-time ticket reservations with seat validation.
</p>

[Architecture](#-architecture) • [Getting Started](#-getting-started) • [Author](#-author)

</div>

---

## 📌 Overview

**Cinema Ticketing Suite** is an automated box office system designed to manage movie theaters. Built following clean Object-Oriented Programming (OOP) principles, it encapsulates movie listings, screening halls, showtimes, customer bookings, and financial ticket sales.

---

## ✨ Key Features

- 🎟️ **Seat Allocation & Booking:** Interactive booking flow validating seat availability and preventing double-booking.
- 🎞️ **Movie & Hall Catalog:** Manage theater rooms, screen capacities, film metadata, and schedules.
- 💰 **Box Office Revenue Auditing:** Instant computation of ticket receipts and occupancy rates per screening.

---

## 🏗️ Architecture

```mermaid
classDiagram
    class Film {
        -String titre
        -int dureeMinutes
        -String genre
    }
    class Salle {
        -int numero
        -int capacite
    }
    class Seance {
        -Film film
        -Salle salle
        -String heure
        -double tarif
    }
    class Reservation {
        -Seance seance
        -String nomClient
        -int nombrePlaces
    }
    Seance --> Film : Shows
    Seance --> Salle : Takes place in
    Reservation --> Seance : Reserves
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/Rida1019-taki/Cinema.git
cd Cinema
javac -d bin src/*.java
java -cp bin Main
```

---

## 👨‍💻 Author

**Rida Taki**  
*Full Stack & Mobile Developer | Java, Spring Boot, React, Flutter*

- 🌐 **Portfolio:** [www.ridataki.dev](https://www.ridataki.dev/)
- 💼 **LinkedIn:** [linkedin.com/in/rida-taki-bb44a8350](https://www.linkedin.com/in/rida-taki-bb44a8350)
- 🐙 **GitHub:** [@Rida1019-taki](https://github.com/Rida1019-taki)
- ✉️ **Email:** [takirida72@gmail.com](mailto:takirida72@gmail.com)

---

<div align="center">
  <sub>Built with ❤️ by Rida Taki. If you found this repository useful, consider giving it a ⭐!</sub>
</div>
