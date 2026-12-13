# 🌐 BuildFlow — Web Application

The **Flutter Web** frontend for **BuildFlow**, providing a clean, responsive web interface connecting clients with architecture firms.

### 🔗 Related Repositories
- ⚙️ **Backend API (Node.js / Express):** [BuildFlow-Backend](https://github.com/BuildFlow-GP/BuildFlow-Backend)
- 📱 **Mobile App (Flutter):** [BuildFlow_Frontend_mobile](https://github.com/BuildFlow-GP/BuildFlow_Frontend_mobile)

---

## ✨ Key Features
- **Responsive Web Interface:** Designed for desktop and browser workflows with clean, intuitive navigation.
- **Client & Firm Workflows:** Enables clients to discover architecture firms, browse portfolios, and manage project interactions.
- **REST API Integration:** Seamlessly communicates with the `BuildFlow-Backend` Node.js/PostgreSQL API using JWT-authenticated requests.

---

## 🛠️ Tech Stack
- **Framework:** Flutter (Web)
- **Language:** Dart
- **Backend Integration:** RESTful APIs (Express.js & PostgreSQL)

---

## 📂 Project Structure
```text
├── lib/            # Core Dart application code, screens, widgets & services
├── assets/         # Images, icons, and static assets
├── web/            # Web entry point & browser configuration
└── pubspec.yaml    # Flutter dependencies & asset configuration
```

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/BuildFlow-GP/BuildFlow-Frontend.git
   cd BuildFlow-Frontend
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run on Web**
   ```bash
   flutter run -d chrome
   ```
