<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=210&section=header&text=API%20Mastering%20Task&fontSize=46&fontColor=FFFFFF&fontAlignY=38&desc=Flutter%20REST%20API%20Integration%20%E2%80%A2%20Dio%20%E2%80%A2%20BLoC%20Cubit&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="API Mastering Task Header" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-App-396685?style=for-the-badge&labelColor=21384A&logo=flutter&logoColor=79ADAD" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-%5E3.6.1-396685?style=for-the-badge&labelColor=21384A&logo=dart&logoColor=79ADAD" alt="Dart SDK" />
  <img src="https://img.shields.io/badge/Dio-%5E5.8.0%2B1-79ADAD?style=for-the-badge&labelColor=21384A&logoColor=FFFFFF" alt="Dio" />
  <img src="https://img.shields.io/badge/flutter__bloc-%5E9.0.0-396685?style=for-the-badge&labelColor=21384A&logoColor=FFFFFF" alt="flutter_bloc" />
  <img src="https://img.shields.io/badge/dartz-%5E0.10.1-79ADAD?style=for-the-badge&labelColor=21384A&logoColor=FFFFFF" alt="dartz" />
  <img src="https://img.shields.io/badge/SharedPreferences-%5E2.5.1-396685?style=for-the-badge&labelColor=21384A&logoColor=FFFFFF" alt="SharedPreferences" />
</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#api--services-summary">API & Services</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#project-structure">Structure</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#code-review-notes">Code Review</a> •
  <a href="#author">Author</a>
</p>

---

## Overview

**API Mastering Task** (`api_mastering_task`) is a Flutter client application built to practice and demonstrate REST API consumption, JWT-based authentication persistence, multipart image uploads, and Cubit-driven state management.

The application integrates with the Food API (`https://food-api-omega.vercel.app/api/v1/`) through an abstract `ApiConsumer` / `DioConsumer` networking layer and organizes its screens into three feature modules: **Authentication** (Sign In & Sign Up), **Home** (User Profile view), and **Update** (Profile editing).

---

## Features

Verified directly from the implemented codebase:

- **Email & Password Sign In (`SignInScreen`)**: Authenticates users via `POST user/signin`, decodes the returned JWT with `jwt_decoder` to extract the user `id`, and stores both `token` and `id` locally in `SharedPreferences` via `CacheHelper`.
- **Account Registration with Avatar Upload (`SignUpScreen`)**: Registers new users via multipart `FormData` (`POST user/signup`) with name, email, phone number, password confirmation, and a gallery-picked profile picture (`image_picker` + `MultipartFile`).
- **Session-Aware Startup Routing (`main.dart`, `AppRouter`)**: Initializes `CacheHelper` before `runApp` and routes automatically to `/home` when a cached `token` exists, or `/` (Sign In) otherwise.
- **Authenticated Profile Dashboard (`HomeScreen`)**: Fetches the current user's profile (`GET user/get-user/{id}`), caches `profilePic`, and displays avatar, greeting, phone number, email, and stored coordinates using custom typography (`Kawit` and `DoHyeon`).
- **Profile Update (`UpdateDataScreen`)**: Updates user name, phone number, and gallery-selected profile image via multipart `PATCH user/update`.
- **Client-Side Form Validation & Loading Feedback**: Includes `AppInPutField` validation rules (required fields, email `@` check, 11-character phone check, 6+ character password check), password visibility toggling, `ModalProgressHUD` overlays on auth screens, and `SnackBar` notifications.
- **Local Logout (`LogoutButton`)**: Clears locally cached session values via `CacheHelper.clearData()` and redirects back to Sign In.
- **Responsive UI Scaling**: Uses `flutter_screenutil` (`designSize: Size(360, 690)`, `minTextAdapt: true`, `splitScreenMode: true`) across layouts and spacing helpers.

---

## API & Services Summary

**Base URL:** `https://food-api-omega.vercel.app/api/v1/` (defined in [`api_endpoints.dart`](lib/core/services/API/constants/api_endpoints.dart))  
**Auth Header:** `token: FOODAPI <jwt>` (injected by [`DioInterceptor`](lib/core/services/API/constants/interceptors/dio_interceptor.dart))

### Endpoints

| Method | Endpoint | Status | Request Format | Auth Header | Used In | Response Model / Return |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| `POST` | `user/signin` | **Implemented** | JSON (`email`, `password`) | No\* | `AuthRepo.signIn` | `SignInModel` (`message`, `token`) |
| `POST` | `user/signup` | **Implemented** | Multipart `FormData` (`name`, `phone`, `email`, `password`, `confirmPassword`, `location`, `profilePic`) | No\* | `AuthRepo.signUp` | `String` (`message`) |
| `GET` | `user/get-user/{id}` | **Implemented** | Path parameter (`id` from cache) | Yes | `UserRepo.getUser` | `UserModel` (`json['user']`) |
| `PATCH` | `user/update` | **Implemented** | Multipart `FormData` (`name`, `phone`, `location`, `profilePic`) | Yes | `UpdateRepo.updateProfile` | `String` (`message`) |
| — | `user/check-email` | Defined only | — | — | Unused (`ApiEndpoints.checkEmail`) | — |
| — | `user/delete` | Defined only | — | — | Unused (`ApiEndpoints.deleteUser`) | — |
| — | `user/logout` | Defined only | — | — | Unused (`ApiEndpoints.userLogout`; logout is local-only) | — |

<sub>\*<code>DioInterceptor</code> is registered globally on every <code>DioConsumer</code> instance; see <a href="docs/code-review.md">Code Review Notes</a> for interceptor behavior details.</sub>

### Core Services & Data Models

| Component | File | Responsibility |
| :--- | :--- | :--- |
| `ApiConsumer` / `DioConsumer` | [`api_consumer.dart`](lib/core/services/API/consumers/api_consumer.dart), [`dio_consumer.dart`](lib/core/services/API/consumers/dio_consumer.dart) | Abstract HTTP contract (`get`, `post`, `put`, `patch`, `delete`) and `Dio` implementation with optional `FormData` conversion and `LogInterceptor`. |
| `DioInterceptor` | [`dio_interceptor.dart`](lib/core/services/API/constants/interceptors/dio_interceptor.dart) | Attaches the cached JWT to request headers under the `token` key. |
| `DioErrorCases` / `ServerErrors` / `ErrorModel` | [`dio_error_cases.dart`](lib/core/services/API/Errors/dio_error_cases.dart), [`server_errors.dart`](lib/core/services/API/Errors/server_errors.dart), [`error_model.dart`](lib/core/services/API/Errors/error_model.dart) | Maps `DioException` responses into `ServerErrors` wrapping `ErrorModel` (`errorMessage`, `status`). |
| `uploadImageToAPI` | [`upload_image_to_api.dart`](lib/core/services/API/functions/upload_image_to_api.dart) | Converts an `XFile` from `image_picker` into a Dio `MultipartFile`. |
| `CacheHelper` | [`cache_helper.dart`](lib/core/services/Database/cache_helper.dart) | Static `SharedPreferences` wrapper for saving/reading/removing `token`, `id`, and `profilePic`. |
| `SignInModel` | [`sign_in_model.dart`](lib/features/authentication/data/sign_in_model.dart) | Parses sign-in `message` and JWT `token`. |
| `UserModel` | [`user_model.dart`](lib/features/home/data/user_model.dart) | Parses `name`, `email`, `phone`, `createdAt`, `profilePic`, and `location.coordinates` (`latitude`, `longitude`). |

---

## Tech Stack

Only packages and tooling actually declared in [`pubspec.yaml`](pubspec.yaml) and [`analysis_options.yaml`](analysis_options.yaml):

| Category | Package / Tool | Version | Role in Project |
| :--- | :--- | :--- | :--- |
| Framework | Flutter SDK | Material 3 | Cross-platform UI framework |
| Language | Dart SDK | `^3.6.1` | Core application language |
| Networking | `dio` | `^5.8.0+1` | HTTP client, interceptors, multipart uploads |
| State Management | `flutter_bloc` | `^9.0.0` | Cubits (`AuthCubit`, `HomeCubit`, `UpdateProfileCubit`) |
| Functional Types | `dartz` | `^0.10.1` | `Either` return types in repositories |
| Local Storage | `shared_preferences` | `^2.5.1` | Persisting session `token`, `id`, and `profilePic` |
| Auth Utilities | `jwt_decoder` | `^2.0.1` | Decoding JWT payload to extract user `id` |
| Media | `image_picker` | `^1.1.2` | Selecting profile photos from device gallery |
| Responsive UI | `flutter_screenutil` | `^5.9.3` | Screen/font scaling based on `360×690` design size |
| UI Components | `modal_progress_hud_nsn` | `^0.5.1` | Full-screen loading indicator overlay on auth screens |
| Icons | `cupertino_icons` | `^1.0.8` | iOS-style icon set |
| Linting | `flutter_lints` | `^5.0.0` | Static analysis rules (`analysis_options.yaml`) |
| Typography | Custom Fonts | Local `.ttf` | `Kawit` (`KawitFree-CndItalic.ttf`) & `DoHyeon` (`DoHyeon-Regular.ttf`) |

---

## Project Structure

Actual repository tree (source, assets, and tests):

```text
api_mastering_task/
├── assets/
│   └── fonts/
│       ├── DoHyeon-Regular.ttf
│       ├── KawitFree-CndItalic.ttf
│       ├── KawitFree-ExtItalic.ttf          # present in repo; not registered in pubspec.yaml
│       └── KawitFree-Italic.ttf             # present in repo; not registered in pubspec.yaml
├── docs/
│   └── code-review.md                       # thorough factual code review & recommendations
├── lib/
│   ├── core/
│   │   ├── Router/
│   │   │   ├── app_router.dart              # MaterialPageRoute + BlocProvider wiring
│   │   │   └── routes.dart                  # /, /register, /home, /update-profile
│   │   ├── helper/
│   │   │   ├── Extensions/
│   │   │   │   └── navigation.dart          # BuildContext Navigator helpers
│   │   │   └── tools/
│   │   │       └── spacer.dart              # ScreenUtil spacing helpers
│   │   ├── services/
│   │   │   ├── API/
│   │   │   │   ├── Errors/
│   │   │   │   │   ├── dio_error_cases.dart
│   │   │   │   │   ├── error_model.dart
│   │   │   │   │   └── server_errors.dart
│   │   │   │   ├── constants/
│   │   │   │   │   ├── api_endpoints.dart
│   │   │   │   │   ├── api_keys.dart        # JSON & cache field keys (not secrets)
│   │   │   │   │   └── interceptors/
│   │   │   │   │       └── dio_interceptor.dart
│   │   │   │   ├── consumers/
│   │   │   │   │   ├── api_consumer.dart
│   │   │   │   │   └── dio_consumer.dart
│   │   │   │   └── functions/
│   │   │   │       └── upload_image_to_api.dart
│   │   │   └── Database/
│   │   │       └── cache_helper.dart
│   │   ├── themes/
│   │   │   ├── app_theme_data.dart
│   │   │   ├── fonts.dart
│   │   │   └── images.dart                  # unused avatar URL constant
│   │   └── widget/
│   │       ├── app_in_put_field.dart
│   │       └── image_edit.dart
│   ├── features/
│   │   ├── authentication/
│   │   │   ├── data/
│   │   │   │   └── sign_in_model.dart
│   │   │   ├── domain/
│   │   │   │   └── auth_repo.dart
│   │   │   └── presentation/
│   │   │       ├── cubit/
│   │   │       │   ├── auth_cubit.dart
│   │   │       │   └── auth_state.dart
│   │   │       ├── screens/
│   │   │       │   ├── sign_in_screen.dart
│   │   │       │   └── sign_up_screen.dart
│   │   │       └── widgets/
│   │   │           ├── auth_title_text.dart
│   │   │           ├── sign_in_button.dart
│   │   │           ├── sign_up_button.dart.dart
│   │   │           └── sign_up_here.dart
│   │   ├── home/
│   │   │   ├── data/
│   │   │   │   └── user_model.dart
│   │   │   ├── domain/
│   │   │   │   └── user_repo.dart
│   │   │   └── presentation/
│   │   │       ├── cubit/
│   │   │       │   ├── home_cubit.dart
│   │   │       │   └── home_state.dart
│   │   │       ├── screens/
│   │   │       │   └── home_screen.dart
│   │   │       └── widgets/
│   │   │           ├── data_text_box.dart
│   │   │           ├── image_show.dart
│   │   │           ├── logout_button.dart
│   │   │           ├── title_text_box.dart
│   │   │           └── update_data.dart
│   │   └── update/
│   │       ├── domain/
│   │       │   └── update_repo.dart
│   │       └── presentation/
│   │           ├── cubit/
│   │           │   ├── update_profile_cubit.dart
│   │           │   └── update_profile_state.dart
│   │           ├── screens/
│   │           │   └── update_data_screen.dart
│   │           └── widgets/
│   │               └── update_button.dart
│   └── main.dart
├── test/
│   └── widget_test.dart                     # default Flutter template test
├── analysis_options.yaml
└── pubspec.yaml
```

---

## Getting Started

### Prerequisites

- **Flutter SDK** (stable channel compatible with Dart `^3.6.1`)
- **Dart SDK** `^3.6.1` (as specified in [`pubspec.yaml`](pubspec.yaml))
- An Android emulator/device or iOS simulator/device (note: `image_picker` + `dart:io` `File` target mobile platforms; see [Code Review Notes](docs/code-review.md) for platform manifest details)

### Installation & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/omarek386/api_mastering_task.git
   cd api_mastering_task
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the application**
   ```bash
   flutter run
   ```

### API & Authentication Configuration

- **No third-party API key is required.** The application communicates directly with the public Food API backend (`https://food-api-omega.vercel.app/api/v1/`). User authentication is handled by signing up and signing in with an account, after which the backend issues a JWT stored locally in `SharedPreferences`.
- Despite its filename, [`lib/core/services/API/constants/api_keys.dart`](lib/core/services/API/constants/api_keys.dart) only defines JSON payload and cache field names (`name`, `email`, `token`, `id`, etc.) — not secret credentials.
- If you point the app to a self-hosted backend or a key-protected API, update `ApiEndpoints.baseUrl` in [`api_endpoints.dart`](lib/core/services/API/constants/api_endpoints.dart) and inject any required API key at build time rather than hardcoding it in source:
  ```bash
  flutter run --dart-define=API_KEY=your_api_key_here
  ```
  and read it in Dart with `const String.fromEnvironment('API_KEY')`.

---

## Screenshots

Existing application screenshots hosted on GitHub by the repository author (no local image files are stored under `assets/`):

| Sign In | Sign Up | Home Profile | Update Profile |
| :---: | :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/cc0b132d-32a9-4b94-9c65-4c0e776e2bc4" width="190" alt="Sign In Screen" /> | <img src="https://github.com/user-attachments/assets/660f1c9b-78ae-472f-a6a5-c56069336e2a" width="190" alt="Sign Up Screen" /> | <img src="https://github.com/user-attachments/assets/f036dcf7-76c3-49db-995d-0afc85959d09" width="190" alt="Home Screen" /> | <img src="https://github.com/user-attachments/assets/25b99dab-2383-4037-865a-c3f8fe3e0b1f" width="190" alt="Update Screen" /> |

---

## Code Review Notes

A full, file-by-file technical audit (documentation only — no code was modified) is available in **[`docs/code-review.md`](docs/code-review.md)**. Key highlights:

| Area | Label | Key Finding |
| :--- | :--- | :--- |
| **Networking** | `[Bug]` | `ApiEndpoints.getUserData` is an eagerly evaluated `static String` field, which caches a stale or `null` user ID across login/logout transitions. |
| **Networking** | `[Bug]` | `DioInterceptor.onRequest` calls `super.onRequest(options, handler)` before adding the `token` header, and unconditionally sends `FOODAPI null` when unauthenticated. |
| **Error Handling** | `[Bug]` | `DioErrorCases.throwDioExceptions` force-unwraps `e.response!.data` for timeouts, cancellations, and connection errors where `e.response` is `null`. |
| **Error Handling** | `[Risk]` | `AuthRepo.signIn` and `UserRepo.getUser` only catch `ServerErrors`, leaving JSON/JWT/network exceptions unhandled; repositories also invert the standard `dartz` `Either<Failure, Success>` convention. |
| **State Management** | `[Risk]` | `AuthCubit` and `UpdateProfileCubit` never dispose their `TextEditingController`s; `HomeScreen` invokes `getUser()` inside `BlocBuilder.build`; `AppRouter` allocates an `AuthCubit` + `Dio` on every route change. |
| **Security & Secrets** | `[Security]` | No third-party API keys are hardcoded, but JWTs are stored in plaintext `SharedPreferences`, `LogInterceptor` logs full request/response bodies unconditionally (including passwords/tokens), and token expiry is not validated on launch. |
| **Platform & Tests** | `[Risk]` | Release Android builds lack `android.permission.INTERNET` in `main/AndroidManifest.xml`; iOS lacks `NSPhotoLibraryUsageDescription`; `test/widget_test.dart` is still the unmodified counter smoke test. |

Read the complete findings, line references, and labeled recommendations in **[`docs/code-review.md`](docs/code-review.md)**.

---

## Author

**Omar Khalifa**

<p align="left">
  <a href="https://github.com/omarek386">
    <img src="https://img.shields.io/badge/GitHub-omarek386-396685?style=for-the-badge&labelColor=21384A&logo=github&logoColor=79ADAD" alt="GitHub" />
  </a>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Portfolio-omarkhalifa.me-79ADAD?style=for-the-badge&labelColor=21384A&logo=googlechrome&logoColor=FFFFFF" alt="Portfolio" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar%20Khalifa-396685?style=for-the-badge&labelColor=21384A&logo=linkedin&logoColor=79ADAD" alt="LinkedIn" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-79ADAD?style=for-the-badge&labelColor=21384A&logo=gmail&logoColor=FFFFFF" alt="Email" />
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=120&section=footer&text=Omar%20Khalifa%20%E2%80%A2%20API%20Mastering%20Task&fontSize=15&fontColor=FFFFFF&fontAlignY=72" width="100%" alt="Footer" />
</p>
