# 🥗 NutriTEC

[![TypeScript](https://img.shields.io/badge/TypeScript-57%25-3178C6?logo=typescript)]()
[![Angular](https://img.shields.io/badge/Angular-Web-DD0031?logo=angular)]()
[![C#](https://img.shields.io/badge/C%23-API%20%26%20Mobile-239120?logo=csharp)]()
[![REST](https://img.shields.io/badge/REST-API-005571)]()

**NutriTEC** is a complete nutrition and diet management system composed of three applications that communicate through a shared REST API and database.

The system provides separate experiences for **clients**, **nutritionists/administrators**, and **mobile users**, allowing users to manage their nutrition data, create and track diets, register eating habits, and access nutritional information.

---

## 🧩 Project Ecosystem

NutriTEC is divided into three interconnected repositories:

| Component | Repository | Responsibility |
|---|---|---|
| 🌐 Web application | [NutriTEC-WebApp](https://github.com/Isaacoun100/NutriTEC-WebApp) | Administrator and nutritionist web interface |
| 📱 Mobile application | [NutriTEC_MobileApp](https://github.com/NJohnsonCR/NutriTEC_MobileApp) | Mobile user interface |
| 🖥️ REST API and database | [REST_API_Proyecto2_NutriTEC-BD](https://github.com/maicolvn1399/REST_API_Proyecto2_NutriTEC-BD) | Business logic and data persistence |

```text
┌──────────────────────┐       ┌──────────────────────┐
│  Angular Web App     │       │  Mobile Application  │
│  Nutritionist/Admin  │       │  Xamarin / C#        │
└──────────┬───────────┘       └──────────┬───────────┘
           │                              │
           └──────────────┬───────────────┘
                          │ HTTP / REST
                          ▼
              ┌────────────────────────┐
              │  NutriTEC REST API     │
              │  C# / ASP.NET          │
              └──────────┬─────────────┘
                         │
                         ▼
              ┌────────────────────────┐
              │        Database        │
              │   Nutrition Records    │
              └────────────────────────┘
```

---

## ✨ Main Features

- 👤 Client registration and authentication
- 🥗 Nutrition and diet management
- 🍎 Food and nutritional product registration
- 📋 Recipe and meal management
- 📊 Nutritional tracking
- 📅 Daily menu and eating plan management
- 🧾 Calculation of nutritional information
- 🏥 Nutritionist administration tools
- 👥 User and role management
- 📱 Mobile access to user information
- 🌐 Web access for administrative users
- 🔄 Communication through REST endpoints
- 🗄️ Relational database persistence
- 📈 Data retrieval and reporting

---

## 🛠️ Technologies

### 🌐 Web Application

| Technology | Purpose |
|---|---|
| TypeScript | Main web programming language |
| Angular | Component-based web framework |
| HTML | Page structure |
| SCSS / CSS | Styling and layout |
| RxJS | Reactive HTTP operations |
| Angular CLI | Development and builds |
| npm | Dependency management |
| REST API | Backend communication |

### 📱 Mobile Application

| Technology | Purpose |
|---|---|
| C# | Mobile application language |
| Xamarin / .NET | Cross-platform mobile interface |
| REST API | Server communication |
| Mobile UI components | Android and iOS interface |

### 🖥️ REST API and Database

| Technology | Purpose |
|---|---|
| C# | API programming language |
| ASP.NET | REST API framework |
| SQL | Relational database |
| Entity or SQL models | Data access |
| HTTP / JSON | Client-server communication |

---

## 🌐 Web Application Structure

```text
NutriTEC-WebApp/
├── src/
│   ├── app/
│   │   ├── components/
│   │   ├── models/
│   │   ├── services/
│   │   └── pages/
│   ├── assets/
│   └── environments/
├── angular.json
├── package.json
├── tsconfig.json
└── README.md
```

The web application acts as the administrative interface and connects to the NutriTEC REST API.

---

## 📱 Mobile Application

The [NutriTEC mobile repository](https://github.com/NJohnsonCR/NutriTEC_MobileApp) provides access from a mobile interface.

The mobile application is responsible for presenting nutrition information and allowing clients to interact with the NutriTEC system through the REST API.

---

## 🖥️ REST API

The [NutriTEC REST API](https://github.com/maicolvn1399/REST_API_Proyecto2_NutriTEC-BD) contains the server functionality and database access required to operate NutriTEC.

Repository description:

> API para controlar las solicitudes de un sistema de nutrición

The API acts as the central communication layer for the web and mobile applications.

---

## 🗄️ Data Responsibilities

The database and API manage information such as:

- 👤 Users
- 🥗 Clients
- 🍎 Foods
- 🍽️ Meals
- 📋 Diet plans
- 📊 Nutritional values
- 🧾 Patient records
- 🏥 Nutritionist data
- 📅 User activity
- 📝 Administrative records

---

## 🚀 Web Application Setup

Clone the web repository:

```bash
git clone https://github.com/Isaacoun100/NutriTEC-WebApp.git
cd NutriTEC-WebApp
```

Install dependencies:

```bash
npm install
```

Start the Angular development server:

```bash
ng serve
```

The application will normally be available at:

```text
http://localhost:4200
```

---

## 📦 Build the Web Application

Create a production build:

```bash
ng build
```

The generated files will be available inside:

```text
dist/
```

---

## 🧪 Web Tests

Run unit tests:

```bash
ng test
```

Run end-to-end tests if configured:

```bash
ng e2e
```

---

## 🔧 Web Requirements

Make sure the following tools are installed:

- Node.js
- npm
- Angular CLI
- A compatible browser
- Access to the NutriTEC REST API
- The API and database running locally or remotely

Install Angular CLI globally if needed:

```bash
npm install -g @angular/cli
```

---

## 📱 Mobile Setup

Clone the mobile repository:

```bash
git clone https://github.com/NJohnsonCR/NutriTEC_MobileApp.git
cd NutriTEC_MobileApp
```

Open the solution in Visual Studio and restore its dependencies.

Requirements may include:

- Visual Studio
- Xamarin workloads
- Android SDK
- A compatible mobile emulator or physical device
- Access to the NutriTEC REST API

---

## 🖥️ API Setup

Clone the API repository:

```bash
git clone https://github.com/maicolvn1399/REST_API_Proyecto2_NutriTEC-BD.git
cd REST_API_Proyecto2_NutriTEC-BD
```

Open the project in Visual Studio or JetBrains Rider, restore dependencies, configure the database connection, and run the API.

Requirements may include:

- .NET SDK
- Visual Studio or Rider
- SQL database
- Database credentials
- Network access from the web and mobile applications

---

## 🔗 Running the Complete System

1. Start the SQL database.
2. Configure and start the REST API.
3. Update the API URL in the web application.
4. Start the Angular web application.
5. Update the API URL in the mobile application.
6. Run the mobile application in an emulator or physical device.

```text
Database → REST API → Web and Mobile Applications
```

---

## 🌍 Language Composition

### NutriTEC Web Application

| Language | Percentage |
|---|---:|
| TypeScript | 57.0% |
| HTML | 40.8% |
| SCSS | 2.2% |

---

## 🔮 Future Improvements

- 🔐 Add secure authentication using JWT
- 🧾 Improve API documentation with Swagger/OpenAPI
- 🧪 Add automated API and integration tests
- 📊 Add nutritional dashboards
- 🥗 Add meal recommendations
- 📱 Improve mobile offline support
- ⚠️ Add centralized validation and error handling
- 🐳 Add Docker Compose support
- ☁️ Add cloud deployment
- 🌍 Externalize environment configuration
- 🔔 Add notifications
- 📄 Improve test coverage
- 🧹 Remove IDE-generated and build files
- 📜 Add a project license
- 📝 Add screenshots and API examples
- ♿ Improve accessibility
- 📈 Add health and nutrition reports

---

## 📌 Repository Information

- **Web repository:** [Isaacoun100/NutriTEC-WebApp](https://github.com/Isaacoun100/NutriTEC-WebApp)
- **Mobile repository:** [NJohnsonCR/NutriTEC_MobileApp](https://github.com/NJohnsonCR/NutriTEC_MobileApp)
- **API repository:** [maicolvn1399/REST_API_Proyecto2_NutriTEC-BD](https://github.com/maicolvn1399/REST_API_Proyecto2_NutriTEC-BD)
- **Project type:** Full-stack nutrition management system
- **Platforms:** Web, mobile, and REST API
- **License:** No license specified

---

## 👥 Authors

NutriTEC was developed collaboratively by:

### 🌐 Web Application

- [**Isaac Herrera Monge — Isaacoun100**](https://github.com/Isaacoun100)

### 📱 Mobile Application

- [**Naheem Johnson**](https://github.com/NJohnsonCR)

### 🖥️ REST API and Database

- [**Michael Valverde**](https://github.com/maicolvn1399)
- [**José Antonio Espinoza**](https://github.com/JoseA4718)

For the complete project ecosystem, all contributors should be acknowledged across the web, mobile, and server/database repositories.

---

## 🤝 Contributing

1. Fork the repository you are working on.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

Changes affecting multiple parts of NutriTEC should be coordinated across all three repositories to preserve API compatibility.
