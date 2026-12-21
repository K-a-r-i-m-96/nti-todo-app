# Do It! - Task Manager

Do It! is a Flutter task-management app for organizing everyday tasks. It includes account registration and login, task creation and editing, due dates, task groups, and English/Arabic localization.

[View the GitHub repository](https://github.com/K-a-r-i-m-96/nti-todo-app)

## Features

- Register and log in through the app's REST API, with email and password validation.
- View tasks loaded from the API, with loading and empty states.
- Create, edit, and delete tasks; assign each task to Home, Personal, or Work.
- Set a task's due date and time, and mark tasks as done.
- Pick a profile image during registration.
- Update the display name and choose English or Arabic; the language selection is saved between launches.
- Responsive layouts, SVG and raster assets, and generated English and Arabic localizations.

## Screens

The app includes a splash screen and welcome screen, Login, Register, Home (empty and populated task list), Add Task, Edit Task, Profile, Update Profile, Change Password, and Settings screens.

> Cart and Checkout screens are not part of this task-management project.

## Technology

- **Flutter** and **Dart** (the package requires Dart `^3.11.5`)
- **flutter_bloc** for feature state management
- **Dio** and **dartz** for REST requests and result handling
- **shared_preferences** for local preferences and cached values
- **image_picker** for selecting profile images
- **flutter_svg**, **google_fonts**, and **flutter_screenutil** for the interface
- **flutter_localizations** and **intl**, with English and Arabic ARB translation files
- **cupertino_icons** for icon assets and **flutter_launcher_icons** for launcher icon configuration

Development dependencies include **flutter_test**, **bloc_test**, and **flutter_lints**.

Runtime dependencies are declared in [`pubspec.yaml`](pubspec.yaml). The app's REST API base URL is configured in [`lib/core/network/end_points.dart`](lib/core/network/end_points.dart).

## Installation

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install) with a Dart SDK that satisfies the constraint in `pubspec.yaml`.
2. Clone the repository and enter the project directory:

   ```bash
   git clone https://github.com/K-a-r-i-m-96/nti-todo-app.git
   cd nti-todo-app
   ```

3. Fetch the project dependencies:

   ```bash
   flutter pub get
   ```

## Getting Started

Start an emulator or connect a device, then run:

```bash
flutter run
```

The app communicates with the REST API configured in `lib/core/network/end_points.dart`, so API-dependent features require network access and an available backend. From the welcome screen, tap **Let's Start** to register; existing users can open Login from the registration screen. After signing in, use the Home screen to add tasks and manage existing ones.

To run the project's checks:

```bash
flutter analyze
flutter test
```

## Project Structure

```text
lib/
  core/           Shared components, cache, networking, and translation
  features/
    auth/         Welcome, registration, login, and password screens
    home/         Task list, task forms, models, repositories, and cubits
    onboarding/   Splash screen
    settings/     Profile and language settings
  l10n/           English and Arabic localization resources
assets/
  icon/           App icon source
  images/         Raster and SVG interface assets
screenshots/      Project screenshots
```

## Screenshots

| Welcome | Login | Register |
| --- | --- | --- |
| <img src="screenshots/welcome.png" alt="Welcome screen" width="180"> | <img src="screenshots/login.png" alt="Login screen" width="180"> | <img src="screenshots/register.png" alt="Register screen" width="180"> |

| Home (empty) | Home (with tasks) | Add Task |
| --- | --- | --- |
| <img src="screenshots/home-empty.png" alt="Home screen with no tasks" width="180"> | <img src="screenshots/home-tasks.png" alt="Home screen with tasks" width="180"> | <img src="screenshots/add-task.png" alt="Add Task screen" width="180"> |

| Edit Task |
| --- |
| <img src="screenshots/edit-task.png" alt="Edit Task screen" width="180"> |

Cart and Checkout screens are not part of this task-management project.
