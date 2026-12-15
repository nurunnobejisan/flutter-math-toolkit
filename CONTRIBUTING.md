# Contributing to Flutter Math Toolkit

Contributions and bug reports are welcome!

## Local Setup

```bash
git clone https://github.com/nurunnobejisan/flutter-math-toolkit.git
cd flutter-math-toolkit
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze
```

## PR Guidelines

1. Keep commits focused using Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
2. Avoid breaking existing module paths or introducing hardcoded API secrets.
