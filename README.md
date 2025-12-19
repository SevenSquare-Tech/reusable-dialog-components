# Dialogs 🚀

A Flutter project demonstrating **reusable dialog components** using the popular `awesome_dialog` package.

## 📦 Project Details

- **Project Name:** dialogss
- **Flutter SDK:** ^3.6.0
- **Version:** 1.0.0+1
- **Platform:** Android, iOS, Web, Desktop (Flutter supported platforms)

[Step-By-Step Guide to Build Reusable Dialog Components in Flutter.](https://www.sevensquaretech.com/reusable-dialog-components-in-flutter-with-code/)

## ✨ Features

- Reusable dialog components
- Beautiful animated dialogs using `awesome_dialog`
- Easy to integrate and customize
- Clean and simple project structure

## 🔧 Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  awesome_dialog: ^3.1.0
```

## 📂 Project Structure (Example)

```
lib/
 ├── main.dart
 ├── dialogs/
 │    ├── success_dialog.dart
 │    ├── error_dialog.dart
 │    └── warning_dialog.dart
```

## 🚀 Getting Started

### 1️⃣ Install dependencies

```bash
flutter pub get
```

### 2️⃣ Run the app

```bash
flutter run
```

## 🧩 Example Usage

```dart
AwesomeDialog(
  context: context,
  dialogType: DialogType.success,
  animType: AnimType.scale,
  title: 'Success',
  desc: 'Operation completed successfully',
  btnOkOnPress: () {},
).show();
```

## 📚 Useful Resources

- [Flutter Documentation](https://docs.flutter.dev)
- [Awesome Dialog Package](https://pub.dev/packages/awesome_dialog)

## 🛠 Future Enhancements

- Add custom reusable dialog widgets
- Theme-based dialog customization
- Dialog service for global access

---

Happy Coding 💙
