# Auth System

A complete authentication system with a Flutter frontend and a FastAPI backend.

## Prerequisites

- [Python 3.8+](https://www.python.org/downloads/)
- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Git](https://git-scm.com/downloads)

## Project Structure

- `backend/`: FastAPI server with SQLAlchemy and SQLite.
- `auth_system/`: Flutter mobile application.

---

## 🚀 Getting Started

### 1. Start the Backend

Open a terminal in the project root (`AUTH_System`) and follow these steps:

1.  **Create a Virtual Environment (Recommended):**
    ```bash
    python -m venv .venv
    ```
2.  **Activate the Virtual Environment:**
    - **Windows:**
      ```bash
      .venv\Scripts\activate
      ```
    - **macOS/Linux:**
      ```bash
      source .venv/bin/activate
      ```
3.  **Install Dependencies:**
    ```bash
    .venv\Scripts\python -m pip install -r backend/requirements.txt
    ```
4.  **Run the Server:**
    ```bash
    .venv\Scripts\python backend/main.py
    ```
    The backend will start at `http://127.0.0.1:8000`.

### 2. Start the Frontend (Flutter)

Open a **new** terminal in the `auth_system` directory:

1.  **Get Packages:**
    ```bash
    flutter pub get
    ```
2.  **Run the Application:**
    - **Chrome (Web):**
      ```bash
      flutter run -d chrome
      ```
    - **Android/iOS Emulator:**
      Ensure your emulator is running, then:
      ```bash
      flutter run
      ```

---

## 🛠️ Technology Stack

- **Backend:** FastAPI, SQLAlchemy, SQLite, JWT (python-jose), Passlib (bcrypt).
- **Frontend:** Flutter, SharedPreferences (for token storage), HTTP.

## 📝 Notes
- For Android emulators, the backend URL in `lib/services/auth_service.dart` might need to be changed to `http://10.0.2.2:8000`.
- The database is a local SQLite file (`backend/sql_app.db`).
