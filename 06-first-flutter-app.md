# 🎯 Your First Flutter App

## What We're Building

A simple "Hello World" app that displays your name and a button!

```
┌─────────────────────┐
│   My First App      │ ← App Bar
├─────────────────────┤
│                     │
│   Hello, Alice!     │ ← Text
│                     │
│  ┌───────────────┐  │
│  │  Click Me!    │  │ ← Button
│  └───────────────┘  │
│                     │
└─────────────────────┘
```

## 🎮 Create the Project

```bash
# In terminal
flutter create my_first_app
cd my_first_app
flutter run
```

You'll see a counter app - let's change it!

## 📝 The Code

Replace everything in `lib/main.dart` with:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'My First App',
      home: Scaffold(
        appBar: AppBar(
          title: Text('My First App'),
          backgroundColor: Colors.blue,
        ),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text(
                'Hello, Alice!',
                style: TextStyle(fontSize: 24),
              ),
              SizedBox(height: 20),
              ElevatedButton(
                onPressed: () {
                  print('Button clicked!');
                },
                child: Text('Click Me!'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

**Save and see it update instantly!** ⚡

## 🔍 Understanding the Code

### 1. Import Statement
```dart
import 'package:flutter/material.dart';
```
Gets all Flutter widgets (Text, Button, etc.)

### 2. main() Function
```dart
void main() {
  runApp(MyApp());
}
```
Starting point - runs your app

### 3. MaterialApp
```dart
MaterialApp(
  title: 'My First App',
  home: Scaffold(...),
)
```
Root of your app - sets up Material Design

### 4. Scaffold
```dart
Scaffold(
  appBar: AppBar(...),
  body: Center(...),
)
```
Basic structure - gives you an app bar and body

### 5. Widgets
```dart
Text('Hello, Alice!')        // Shows text
ElevatedButton(...)          // Shows button
Center(...)                  // Centers children
Column(...)                  // Arranges vertically
```

## 🎨 Widget Tree

```
MaterialApp
    ↓
Scaffold
    ├─ AppBar
    │   └─ Text
    └─ Body (Center)
        └─ Column
            ├─ Text
            ├─ SizedBox
            └─ ElevatedButton
                └─ Text
```

## 🎯 Practice Exercises

### Exercise 1: Change the Text
```dart
Text('Your Name Here!')  // Put your name
```

### Exercise 2: Change Colors
```dart
AppBar(
  backgroundColor: Colors.purple,  // Try different colors
)
```

### Exercise 3: Add More Text
```dart
children: [
  Text('Hello!'),
  Text('Welcome to Flutter!'),
  Text('This is fun!'),
]
```

## 🎯 What You Learned

✅ Created your first Flutter app  
✅ Used basic widgets (Text, Button)  
✅ Understood the widget tree  
✅ Hot reload makes development fast  

👉 **[Continue to Lesson 7: Understanding Widgets](./07-understanding-widgets.md)**

---

**Next Lesson:** [Understanding Widgets](./07-understanding-widgets.md) ⏱️ 40 min
