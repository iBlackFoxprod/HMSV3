# Hospital Management System (v3)

**A cross-platform hospital management app built with Flutter and Firebase, with role-based portals for patients, medical staff and administrators.**

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_·_Firestore-FFCA28?logo=firebase&logoColor=black)
![Riverpod](https://img.shields.io/badge/State-Riverpod-00B4AB)

> Third iteration of my hospital management app (2025), rebuilt with a feature-first architecture. The earlier version is [hospital-management-system](https://github.com/iBlackFoxprod/hospital-management-system). Status: in development.

---

## Features

**Patients**
- Sign up, log in and see a personal home screen
- Book appointments
- View billing information

**Staff**
- Staff dashboard
- Manage appointments
- Write and manage prescriptions

**Super admin**
- Create staff accounts and manage staff
- View the patient list

**Platform**
- Firebase Authentication with **role-based access**. The role model covers patients, doctors, nurses, pharmacists and 10+ administrative departments.
- Cloud Firestore data models (users, appointments) with typed exceptions
- Declarative routing with `go_router` and state management with Riverpod

**Planned:** bed management and inventory modules (their structure is in place).

## Tech stack

| Area | Technology |
|---|---|
| App | Flutter, Dart |
| Backend | Firebase Auth, Cloud Firestore, Realtime Database, Storage |
| State | Riverpod |
| Navigation | go_router |

## Getting started

```bash
git clone https://github.com/iBlackFoxprod/HMSV3.git
cd HMSV3
flutter pub get
flutter run
```

To use your own backend, create a Firebase project and run `flutterfire configure` to regenerate `lib/firebase_options.dart`.

## Project structure

```text
lib/
  app/          # theme, router, routes
  core/         # models, services (auth), enums (user roles), exceptions
  features/     # auth, employee & patient portals, bed and inventory management
  patient/      # booking, billing, home
  staff/        # dashboard, appointments, prescriptions
  superadmin/   # staff accounts, patient list
  screens/      # login, sign-up, access control
```

## Author

**Ali Bouzid**, Software Engineer · [LinkedIn](https://www.linkedin.com/in/alibouzid/) · [Portfolio](https://alibouzid.is-a.dev)
