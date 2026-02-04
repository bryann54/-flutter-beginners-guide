# 🎯 Making Apps Interactive

## What is State?

**State** = Data that can change

Like a light switch:
- State: ON or OFF
- Tap button → Change state → UI updates

## 🎮 Your First Interactive App

```dart
class CounterApp extends StatefulWidget {
  @override
  _CounterAppState createState() => _CounterAppState();
}

class _CounterAppState extends State<CounterApp> {
  int count = 0;  // The state!

  void _increment() {
    setState(() {
      count++;  // Change state → UI updates!
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Counter')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              '$count',
              style: TextStyle(fontSize: 48),
            ),
            SizedBox(height: 20),
            ElevatedButton(
              onPressed: _increment,
              child: Text('Add 1'),
            ),
          ],
        ),
      ),
    );
  }
}
```

## 🎯 setState() - The Magic Function

```dart
setState(() {
  // Change your state variables here
  count++;
  name = 'New Name';
  isVisible = !isVisible;
});
```

**What it does:**
1. Changes your variables
2. Tells Flutter "Hey, rebuild this widget!"
3. UI updates automatically

## 📝 Text Input

```dart
class NameInput extends StatefulWidget {
  @override
  _NameInputState createState() => _NameInputState();
}

class _NameInputState extends State<NameInput> {
  String name = '';

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        TextField(
          onChanged: (value) {
            setState(() {
              name = value;
            });
          },
          decoration: InputDecoration(
            labelText: 'Enter your name',
            border: OutlineInputBorder(),
          ),
        ),
        SizedBox(height: 20),
        Text('Hello, $name!', style: TextStyle(fontSize: 24)),
      ],
    );
  }
}
```

## 🔘 Buttons

### ElevatedButton
```dart
ElevatedButton(
  onPressed: () {
    print('Pressed!');
  },
  child: Text('Click Me'),
)
```

### IconButton
```dart
IconButton(
  icon: Icon(Icons.favorite),
  onPressed: () {
    print('Loved!');
  },
)
```

### TextButton
```dart
TextButton(
  onPressed: () {
    print('Tapped!');
  },
  child: Text('Tap Me'),
)
```

## ✅ Checkbox & Switch

```dart
class SettingsPage extends StatefulWidget {
  @override
  _SettingsPageState createState() => _SettingsPageState();
}

class _SettingsPageState extends State<SettingsPage> {
  bool notifications = false;
  bool darkMode = false;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        CheckboxListTile(
          title: Text('Enable Notifications'),
          value: notifications,
          onChanged: (value) {
            setState(() {
              notifications = value!;
            });
          },
        ),
        SwitchListTile(
          title: Text('Dark Mode'),
          value: darkMode,
          onChanged: (value) {
            setState(() {
              darkMode = value;
            });
          },
        ),
      ],
    );
  }
}
```

## 🎯 Practice: Todo Toggle

```dart
class TodoItem extends StatefulWidget {
  @override
  _TodoItemState createState() => _TodoItemState();
}

class _TodoItemState extends State<TodoItem> {
  bool isDone = false;

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: Checkbox(
        value: isDone,
        onChanged: (value) {
          setState(() {
            isDone = value!;
          });
        },
      ),
      title: Text(
        'Learn Flutter',
        style: TextStyle(
          decoration: isDone ? TextDecoration.lineThrough : null,
        ),
      ),
    );
  }
}
```

## 🎯 What You Learned

✅ State makes apps interactive  
✅ setState() updates the UI  
✅ Handle user input with TextField  
✅ Different button types  
✅ Checkboxes and switches  

👉 **[Continue to Lesson 10: Lists & Scrolling](./10-lists-scrolling.md)**

**Next Lesson:** [Lists & Scrolling](./10-lists-scrolling.md) ⏱️ 40 min
