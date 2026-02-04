# 🎯 Navigation Between Screens

## What is Navigation?

Moving from one screen to another:
- Home → Settings
- List → Details
- Login → Dashboard

## 🗺️ Basic Navigation

### Push (Go to new screen)
```dart
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => SecondScreen()),
);
```

### Pop (Go back)
```dart
Navigator.pop(context);
```

## 📱 Complete Example

```dart
// First Screen
class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Home')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => DetailScreen(name: 'Alice'),
              ),
            );
          },
          child: Text('Go to Details'),
        ),
      ),
    );
  }
}

// Second Screen
class DetailScreen extends StatelessWidget {
  final String name;

  DetailScreen({required this.name});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Details')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Hello, $name!', style: TextStyle(fontSize: 24)),
            SizedBox(height: 20),
            ElevatedButton(
              onPressed: () {
                Navigator.pop(context);
              },
              child: Text('Go Back'),
            ),
          ],
        ),
      ),
    );
  }
}
```

## 🔙 Return Data

```dart
// Go to screen and wait for result
final result = await Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => SelectionScreen()),
);

print('Selected: $result');

// Return data when going back
Navigator.pop(context, 'Selected Value');
```

## 🎯 Named Routes (Better for big apps)

```dart
void main() {
  runApp(MaterialApp(
    initialRoute: '/',
    routes: {
      '/': (context) => HomeScreen(),
      '/details': (context) => DetailsScreen(),
      '/settings': (context) => SettingsScreen(),
    },
  ));
}

// Navigate using route names
Navigator.pushNamed(context, '/details');
```

## 🎯 What You Learned

✅ Push to navigate forward  
✅ Pop to go back  
✅ Pass data between screens  
✅ Named routes for organization  

👉 **[Continue to Lesson 12: Forms & Input](./12-forms-input.md)**

**Next Lesson:** [Forms & Input](./12-forms-input.md) ⏱️ 40 min
