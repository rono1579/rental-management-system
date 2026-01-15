# QuickRentals - Rental Management System

## Overview
QuickRentals is a comprehensive online rental management system designed to streamline property rental processes for property owners, agents, and tenants in Cyberjaya. The system provides a centralized platform for managing property listings, tenant applications, and rental agreements.

## Features

### User Roles
- **Administrator**
  - Manage user accounts and permissions
  - Handle registration requests
  - System configuration and maintenance

- **Property Owner**
  - List and manage properties
  - Review tenant applications
  - Track rental payments and agreements

- **Agent**
  - Manage property listings on behalf of owners
  - Communicate with potential tenants
  - Schedule property viewings

- **Tenant**
  - Browse available properties
  - Submit rental applications
  - Make rental payments
  - Report maintenance issues

### Technical Stack
- **Frontend**: Java Swing
- **Backend**: Java
- **Database**: MySQL
- **Dependencies**:
  - JavaMail API for email notifications
  - MySQL Connector/J for database connectivity

## Getting Started

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- MySQL Server
- Maven (for dependency management)

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/rono1579/rental-management-system.git](https://github.com/rono1579/rental-management-system.git)
   cd rental-management-system

```bash
rm -rf out
mkdir out
javac -cp ".:lib/*" -d out @sources.txt
cp -r image out/
java -cp "out:lib/*" Main
```