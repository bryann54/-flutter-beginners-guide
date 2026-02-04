# 🎯 Understanding Widgets

## Everything is a Widget!

In Flutter, **everything** you see is a widget:
- Text → Widget
- Button → Widget
- Image → Widget
- The screen itself → Widget
- Even invisible things like padding → Widget!

Think of widgets as **LEGO blocks** - combine them to build anything!

## 🎨 Two Types of Widgets

### 1. Stateless Widgets (Don't Change)

Like a **printed sign** - always shows the same thing.

```dart
class MySign extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Text('Welcome!');  // Never changes
  }
}
```

### 2. Stateful Widgets (Can Change)

Like a **digital display** - can update.

```dart
class Counter extends StatefulWidget {
  @override
  _CounterState createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Count: $count'),
        ElevatedButton(
          onPressed: () {
            setState(() {
              count++;  // Updates the display!
            });
          },
          child: Text('Add'),
        ),
      ],
    );
  }
}
```

## 📦 Common Widgets

### Text Widget
```dart
Text(
  'Hello!',
  style: TextStyle(
    fontSize: 24,
    fontWeight: FontWeight.bold,
    color: Colors.blue,
  ),
)
```

### Container Widget
```dart
Container(
  width: 200,
  height: 100,
  color: Colors.blue,
  padding: EdgeInsets.all(16),
  child: Text('In a box!'),
)
```

### Row (Horizontal)
```dart
Row(
  children: [
    Text('Left'),
    Text('Middle'),
    Text('Right'),
  ],
)
```

### Column (Vertical)
```dart
Column(
  children: [
    Text('Top'),
    Text('Middle'),
    Text('Bottom'),
  ],
)
```

## 🎯 Practice: Build a Profile Card

```dart
class ProfileCard extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.all(16),
      child: Column(
        children: [
          CircleAvatar(
            radius: 50,
            child: Text('AB', style: TextStyle(fontSize: 40)),
          ),
          SizedBox(height: 10),
          Text(
            'Alice Brown',
            style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
          ),
          Text('Flutter Developer'),
          SizedBox(height: 20),
          Row(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Icon(Icons.email),
              SizedBox(width: 10),
              Text('alice@email.com'),
            ],
          ),
        ],
      ),
    );
  }
}
```

## 🎯 What You Learned

✅ Stateless vs Stateful widgets  
✅ Common widgets (Text, Container, Row, Column)  
✅ How to combine widgets  
✅ setState() updates the UI  

👉 **[Continue to Lesson 8: Layout & Styling](./08-layout-styling.md)**

**Next Lesson:** [Layout & Styling](./08-layout-styling.md) ⏱️ 45 min
