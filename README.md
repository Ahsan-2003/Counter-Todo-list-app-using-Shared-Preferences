# 📊 Counter & To-Do List App

A simple Flutter app combining Counter and To-Do List with persistent local storage.

## ✨ Features

### Counter
- ➕ Increment / ➖ Decrement
- 🔄 Reset to zero
- 💾 Auto-saves value

### To-Do List
- ➕ Add tasks
- 🗑️ Delete tasks
- 🧹 Clear all tasks
- 💾 Auto-saves tasks

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/yourusername/counter-todo-app.git

# Install dependencies
flutter pub get

# Run app
flutter run
```

## 📁 Project Structure

```
lib/
├── main.dart
└── screens/
    ├── home_screen.dart
    ├── counter_screen.dart
    └── todo_screen.dart
```

## 🛠️ Dependencies

- `shared_preferences: ^2.2.2`

## 📱 Screens

1. **Home** - Navigate to Counter or To-Do List
2. **Counter** - Increment/Decrement with auto-save
3. **To-Do List** - Add/Delete tasks with auto-save

## 💾 Data Persistence

All data is automatically saved using SharedPreferences and persists after app restart.

## 🎯 Key Concepts

- `setState()` for state management
- `SharedPreferences` for local storage
- ListView for task display
- Navigation between screens

**Made with ❤️ using Flutter**
