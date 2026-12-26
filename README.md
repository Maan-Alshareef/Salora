# Salora · Event booking and venue management

Salora brings customers, venue owners, service providers and administrators into one booking system. Customers plan events and request venues or services in the mobile app. Owners and administrators use the web dashboard to review bookings, availability and payment evidence.

[Flutter app](salora_app/README.md) · [Laravel API](salora_backend_api/README.md) · [React dashboard](salora_dashboard/README.md) · [Booking routes](salora_backend_api/routes/salora_booking_v2.php)

## How a booking moves through the system

```mermaid
flowchart LR
  Customer[Customer] --> App[Flutter app]
  Provider[Service provider] --> App
  Owner[Venue owner] --> Web[React dashboard]
  Admin[Administrator] --> Web
  App --> API[Laravel API]
  Web --> API
  API --> DB[(MySQL)]
  API --> Storage[Payment evidence]
```

1. A customer creates an event, compares venues and requests a date.
2. The API checks for conflicting reservations. The owner reviews requests in the dashboard.
3. The customer submits evidence of a manual transfer for review. The demo does not process card payments.
4. Users can track status changes, request modifications and review completed bookings.

## Get the source on Windows

To work with just the three applications and avoid long media paths, use a sparse checkout from a short parent directory.

```powershell
git clone --filter=blob:none --no-checkout https://github.com/Maan-Alshareef/Salora.git
cd Salora
git sparse-checkout init --cone
git sparse-checkout set salora_app salora_backend_api salora_dashboard
git checkout main
```

For a full clone on Windows, use `git clone -c core.longpaths=true https://github.com/Maan-Alshareef/Salora.git` instead. This setting applies only to that clone.

## Run locally

Start with the API, then open a separate terminal for each client. The commands below assume a fresh clone and start at the repository root. Keep existing local configuration files if you already have a working setup.

### 1. Laravel API

Use PHP 8.2+, Composer and MySQL. Create an **empty local database** named `salora_db` and configure its connection in `.env` before migrating. See [API setup and demo accounts](salora_backend_api/README.md).

```sh
cd salora_backend_api
composer install
cp .env.example .env
php artisan key:generate
```

After setting the database connection, run these commands in the same directory.

```sh
php artisan migrate --seed
php artisan storage:link
php artisan serve --host=127.0.0.1 --port=8000
```

Open [the health endpoint](http://127.0.0.1:8000/api/health). The response should include `Salora API is running`. Check this before troubleshooting either client.

### 2. React dashboard

Use Node.js and npm. Confirm that `VITE_API_BASE_URL` in the dashboard's `.env` points to `http://127.0.0.1:8000/api`.

```sh
cd salora_dashboard
cp .env.example .env
npm ci
npm run dev
```

Open the local address printed by Vite. Sign in with a seeded owner or administrator on your local database. See the [dashboard test scenarios](salora_dashboard/TESTING_GUIDE.md).

### 3. Flutter app

Use a Flutter SDK compatible with [pubspec.yaml](salora_app/pubspec.yaml), an Android development environment and an emulator. The app initializes Firebase at startup. For an independent deployment, configure your own Firebase project for the Android application ID `com.salora.university`.

```sh
cd salora_app
flutter pub get
flutter run --dart-define=SALORA_API_URL=http://10.0.2.2:8000/api
```

The Android emulator reaches the host using `10.0.2.2`. For a USB-connected Android device, run `adb reverse tcp:8000 tcp:8000` and use the default [API configuration](salora_app/lib/core/network/api_config.dart). See [mobile setup](salora_app/README.md) for Wi-Fi and release builds.

## Verify a change

| Directory | Check | Coverage |
| --- | --- | --- |
| [salora_backend_api](salora_backend_api/) | `php artisan test` | SQLite in-memory tests for accounts, bookings, access rules and related flows |
| [salora_dashboard](salora_dashboard/) | `npm run build` | Vite production bundle |
| [salora_app](salora_app/) | `flutter analyze` then `flutter test` | Static analysis and Flutter tests |

For a manual check, submit a booking as a customer, open the same venue as its owner and check the requested date. Use a second customer to verify that an occupied date cannot be double-booked.

## Configuration notes

- The [server notification guide](salora_backend_api/FIREBASE_SERVER_SETUP.txt) covers Firebase server configuration. Keep service-account files and signing keys outside version control.
- This is a university project. Use a separate local database for its sample accounts and data.
