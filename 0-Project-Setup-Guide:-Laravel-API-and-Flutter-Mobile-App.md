# 0 Project Setup Guide: Laravel API and Flutter Mobile App

## Setting Up a Laravel Project

### 1. Prerequisites
Ensure you have the following installed:
- PHP >= 8.0
- Composer
- MySQL or another supported database
- Laravel installer or access to the Laravel package via Composer

### 2. Create a New Laravel Project
1. Open your terminal and run:
   ```bash
   composer create-project laravel/laravel coffee_api
   ```
2. Navigate to the project directory:
   ```bash
   cd coffee_api
   ```

### 3. Configure Environment
1. Open the `.env` file and update the database credentials:
   ```env
   DB_CONNECTION=sqlsrv
   DB_HOST=127.0.0.1
   DB_PORT=1433
   DB_DATABASE=coffee_db
   DB_USERNAME=sa
   DB_PASSWORD=yourpassword
   ```

2. Run migrations to set up the database:
   ```bash
   php artisan migrate
   ```

### 4. Run the Development Server
1. Start the Laravel server:
   ```bash
   php artisan serve
   ```
2. Access the server at [http://127.0.0.1:8000](http://127.0.0.1:8000).

### 5. Install Sanctum for API Authentication
1. Install Sanctum:
   ```bash
   composer require laravel/sanctum
   ```
2. Publish Sanctum's configuration:
   ```bash
   php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
   ```
3. Migrate Sanctum's tables:
   ```bash
   php artisan migrate
   ```

### 6. Create API Routes
Open `routes/api.php` and define your API endpoints, such as user registration, login, and product listings.

---

## Setting Up a Flutter Project

### 1. Prerequisites
Ensure you have the following installed:
- Flutter SDK ([Download Flutter here](https://flutter.dev/docs/get-started/install))
- Visual Studio ([Download Visual Studio here](https://visualstudio.microsoft.com/)) with recommended extensions:
  - Flutter
  - Pubspec Assist
  - Dart Data Class Generator
  - Awesome Flutter Snippets
  - Image preview

- Android Studio ([Download Android Studio here](https://developer.android.com/studio)) for Android development, emulators, and SDKs
  - Ensure the following components are installed:
    - Android SDK
    - Android Virtual Device
    - Emulator
- Run `flutter doctor` in the terminal to verify installation and ensure all requirements are met.
- Accept any licenses using:
  ```bash
  flutter doctor --android-licenses
  ```

### 2. Create a New Flutter Project
1. Open your terminal and run:
   ```bash
   flutter create coffee_app
   ```
2. Navigate to the project directory:
   ```bash
   cd coffee_app
   ```

### 3. Configure Dependencies
1. Open `pubspec.yaml` and add required dependencies:
   ```yaml
   dependencies:
     flutter:
       sdk: flutter
     http: ^0.15.0
     provider: ^6.0.3
   ```
2. Run:
   ```bash
   flutter pub get
   ```

### 4. Set Up Directory Structure
Organize your project files for better maintainability:
- `lib/services`: API integration files
- `lib/screens`: UI screens for different app features
- `lib/models`: Data models for API responses
- `lib/providers`: State management classes (if using Provider)

### 5. Connect to the Laravel API
1. Create an API service class in `lib/services/api_service.dart`:
   ```dart
   import 'dart:convert';
   import 'package:http/http.dart' as http;

   class ApiService {
     final String baseUrl = "http://127.0.0.1:8000/api";

     Future<Map<String, dynamic>> register(String name, String email, String password) async {
       final response = await http.post(
         Uri.parse("$baseUrl/register"),
         body: {
           'name': name,
           'email': email,
           'password': password,
         },
       );

       return json.decode(response.body);
     }
   }
   ```

2. Test the connection using a dummy registration form.

### 6. Run the App
1. Launch the emulator or connect a device.
2. Run the app:
   ```bash
   flutter run
   ```

