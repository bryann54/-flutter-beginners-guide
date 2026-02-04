# 🎯 Working with Data

## Lists in Dart

```dart
// Create a list
List<String> fruits = ['Apple', 'Banana', 'Orange'];

// Add item
fruits.add('Mango');

// Remove item
fruits.remove('Banana');
fruits.removeAt(0);

// Access item
print(fruits[0]);

// Loop through
for (var fruit in fruits) {
  print(fruit);
}
```

## 📦 Maps (Key-Value Pairs)

```dart
Map<String, dynamic> user = {
  'name': 'Alice',
  'age': 25,
  'email': 'alice@email.com',
};

print(user['name']);  // Alice
user['age'] = 26;     // Update
```

## 🎯 Working with Classes

```dart
class User {
  final String name;
  final int age;
  final String email;

  User({
    required this.name,
    required this.age,
    required this.email,
  });
}

// Create users
List<User> users = [
  User(name: 'Alice', age: 25, email: 'alice@email.com'),
  User(name: 'Bob', age: 30, email: 'bob@email.com'),
];

// Display in ListView
ListView.builder(
  itemCount: users.length,
  itemBuilder: (context, index) {
    User user = users[index];
    return ListTile(
      title: Text(user.name),
      subtitle: Text(user.email),
      trailing: Text('Age: ${user.age}'),
    );
  },
)
```

## 💾 Saving Data Locally

```dart
// Using shared_preferences package
import 'package:shared_preferences/shared_preferences.dart';

// Save
Future<void> saveData() async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('username', 'Alice');
  await prefs.setInt('score', 100);
  await prefs.setBool('isDarkMode', true);
}

// Load
Future<void> loadData() async {
  final prefs = await SharedPreferences.getInstance();
  String? username = prefs.getString('username');
  int? score = prefs.getInt('score');
  bool? isDarkMode = prefs.getBool('isDarkMode');
}
```

## 🎯 Complete Todo App with Storage

```dart
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'dart:convert';

class TodoApp extends StatefulWidget {
  @override
  _TodoAppState createState() => _TodoAppState();
}

class _TodoAppState extends State<TodoApp> {
  List<String> todos = [];

  @override
  void initState() {
    super.initState();
    _loadTodos();
  }

  Future<void> _loadTodos() async {
    final prefs = await SharedPreferences.getInstance();
    final String? todosJson = prefs.getString('todos');
    if (todosJson != null) {
      setState(() {
        todos = List<String>.from(json.decode(todosJson));
      });
    }
  }

  Future<void> _saveTodos() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('todos', json.encode(todos));
  }

  void _addTodo(String todo) {
    setState(() {
      todos.add(todo);
    });
    _saveTodos();
  }

  void _removeTodo(int index) {
    setState(() {
      todos.removeAt(index);
    });
    _saveTodos();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('My Todos')),
      body: ListView.builder(
        itemCount: todos.length,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text(todos[index]),
            trailing: IconButton(
              icon: Icon(Icons.delete),
              onPressed: () => _removeTodo(index),
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () async {
          String? newTodo = await _showAddDialog();
          if (newTodo != null && newTodo.isNotEmpty) {
            _addTodo(newTodo);
          }
        },
        child: Icon(Icons.add),
      ),
    );
  }

  Future<String?> _showAddDialog() async {
    String text = '';
    return showDialog<String>(
      context: context,
      builder: (context) {
        return AlertDialog(
          title: Text('New Todo'),
          content: TextField(
            onChanged: (value) => text = value,
            decoration: InputDecoration(hintText: 'Enter todo'),
          ),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(context),
              child: Text('Cancel'),
            ),
            TextButton(
              onPressed: () => Navigator.pop(context, text),
              child: Text('Add'),
            ),
          ],
        );
      },
    );
  }
}
```

## 🎯 What You Learned

✅ Work with Lists and Maps  
✅ Use classes to organize data  
✅ Save data locally  
✅ Build a complete app with storage  

👉 **[Continue to Lesson 14: Your First Complete App](./14-first-complete-app.md)**

**Next Lesson:** [First Complete App](./14-first-complete-app.md) ⏱️ 60 min
