# Flutter Math Toolkit

[![CI](https://github.com/nurunnobejisan/flutter-math-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/nurunnobejisan/flutter-math-toolkit/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-Dart%202.15%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev)

An all-in-one Flutter math application bundling timed arithmetic quizzes, puzzle games, BMI and age calculators, and unit/currency converters. Built for students and everyday mobile users who want fast math practice and utility calculators in a single cross-platform app.

## Screenshot

![Onboarding screen](screenshots/onboarding.png)

## Key Features

- **Math Quizzes & Games (`lib/Game/`, `lib/Mathgame/`):** Multi-difficulty levels (`easy`, `normal`, `hard`) with addition, subtraction, multiplication, and division drills.
- **Health & Date Utilities (`lib/BMI/`, `lib/Age/`):** Dedicated BMI calculator with result breakdowns and an interactive age calculator.
- **Unit & Currency Converters (`lib/convetor&currency/`):** Area/time conversions plus live currency rates fetched via Dio (`exchangerate.host` & `worldtimeapi.org`).
- **State & Persistence:** Uses `flutter_bloc`, `get`, `hive`, and `shared_preferences` alongside custom animations and onboarding screens.

## Quickstart

Requires Flutter SDK (3.x recommended; Dart `>=2.15.1 <3.0.0`). Network access is used at runtime for live currency and timezone lookups.

```bash
git clone https://github.com/nurunnobejisan/flutter-math-toolkit.git
cd flutter-math-toolkit
flutter pub get
flutter run
```

Run formatting and static analysis checks:

```bash
dart format --output=none --set-exit-if-changed .
flutter analyze
```

## Project Structure

```text
flutter-math-toolkit/
├── lib/
│   ├── main.dart                  # Application entrypoint
│   ├── Age/                       # Age calculator models, controller & views
│   ├── BMI/                       # BMI calculator input & result screens
│   ├── Game/                      # Difficulty-tiered math game & animations
│   ├── Mathgame/                  # Arithmetic practice modules
│   ├── convetor&currency/         # Unit/timezone/currency BLoCs & Dio service
│   ├── fast screens/              # Onboarding & splash flows
│   ├── screens/                   # Landing & feature navigation pages
│   ├── popmore/                   # About, privacy policy & terms screens
│   └── utils/                     # Shared UI widgets & constants
├── assets/ & images/ & fonts/     # Montserrat font, icons & SVG/PNG assets
├── screenshots/                   # App preview screenshots (onboarding.png)
├── test/                          # Flutter widget tests
├── pubspec.yaml                   # Package metadata & dependencies
└── .github/workflows/ci.yml       # Automated format & analyze workflow
```

## Ecosystem

Part of the [`nurunnobejisan`](https://github.com/nurunnobejisan/nurunnobejisan) Flutter portfolio:

- `flutter-math-toolkit-template` *(private)* — Reusable template variant of this math toolkit (quizzes, calculators, and converters)
- [`bangla-habit-tracker`](https://github.com/nurunnobejisan/bangla-habit-tracker) — Bangla habit tracking app backed by local SQLite
- [`bangla-recipe-app`](https://github.com/nurunnobejisan/bangla-recipe-app) — Offline-first Bangla recipe browsing app backed by structured JSON

## Contributing & License

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) or open an [issue](https://github.com/nurunnobejisan/flutter-math-toolkit/issues).

Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Nurunnobe Jisan.
