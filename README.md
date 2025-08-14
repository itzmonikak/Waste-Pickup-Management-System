# Waste Pickup Management System

A centralized web-based system to manage garbage pickup requests and assignments with role-based access for citizens, waste collectors, recycling staff, and administrators.  
The system automates the waste pickup lifecycle, improves resource allocation, and supports waste categorization for sustainable management.

---

## 🚀 Problem Statement

Managing waste pickup manually is inefficient, error-prone, and time-consuming for municipal authorities and waste management organizations.  
Citizens face challenges in scheduling and tracking pickups, while administrators struggle with monitoring, resource allocation, and waste categorization.

---

## 🛠 Key Features

- **User Portal**: Submit waste pickup requests with location, date, and waste type.  
- **Admin Dashboard**: Monitor, update, and manage all scheduled pickups in real time.  
- **Waste Categorization**: Support for recyclable and non-recyclable waste.  
- **Automatic Status Updates**: Status changes based on date and time.  
- **Processed By Field**: Records the staff handling each pickup.  
- **Pickup History Tracking**: View completed or scheduled pickups.  
- **Location & Date Filtering**: Helps prioritize pickups and generate reports.  
- **Role-based Access**: Citizen, Waste Collector, Recycling Staff, Admin.

---

## 🧰 Tech Stack

- **Backend**: Java, Spring Boot (MVC architecture)  
- **Frontend**: HTML, CSS  
- **Database**: MySQL  
- **Build Tool**: Maven  
- **Design Patterns**: Strategy, Factory, Singleton, Dependency Injection  
- **Design Principles**: SOLID Principles

---

## 📂 Project Structure

```
WastePickup
├── src/main/java/com/example/wastepickup # Controllers, Services, Models
├── src/main/resources/templates # HTML Templates
├── src/main/resources/application.properties
└── pom.xml
```


---

## ⚙️ How to Run

1. **Clone the repository**

```bash
git clone https://github.com/itzmonikak/Waste-Pickup-Management-System.git
cd WastePickup
```
2. Configure MySQL in application.properties

3. Run the project
   ```bash
    mvn spring-boot:run
