# 🚀 Update Sandbox

A ultra-basic, bulletproof two-app auto-updater sandbox for testing version detection and local update pushes.

## 📂 Architecture

- **`ControlApp`**: Server WPF app listening on `http://localhost:5055/`. Provides a UI with **Push Update (v2.0.0)** and **Revoke** buttons.
- **`MainApp`**: Client WPF app (simulating main app). On launch, queries `http://localhost:5055/api/version` and handles auto-update downloads.

## 📡 API Contract

- `GET /api/version` → Returns JSON:
  ```json
  {
    "version": "2.0.0",
    "downloadUrl": "http://localhost:5055/packages/MainApp_V2.0.0.zip"
  }
  ```
- `GET /packages/{filename}.zip` → Streams update package with chunked copying and correct content headers.

## 🛠️ How to Run

1. Open solution in VS/Rider or run via command line:
   ```powershell
   dotnet run --project ControlApp
   dotnet run --project MainApp
   ```
2. Click **🚀 Push V2.0.0 Update** in `ControlApp`.
3. In `MainApp`, click **🔄 Check for Updates** (or restart the app).
