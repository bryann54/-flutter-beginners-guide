# 🎯 Layout & Styling

## Layout Basics

Think of layout as **arranging furniture in a room**:
- Where should things go?
- How much space do they need?
- How should they align?

## 📐 Alignment & Spacing

### MainAxisAlignment (Primary Direction)

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.start,     // Top
  mainAxisAlignment: MainAxisAlignment.center,    // Middle
  mainAxisAlignment: MainAxisAlignment.end,       // Bottom
  mainAxisAlignment: MainAxisAlignment.spaceBetween,  // Spread out
  children: [Text('A'), Text('B'), Text('C')],
)
```

### CrossAxisAlignment (Opposite Direction)

```dart
Column(
  crossAxisAlignment: CrossAxisAlignment.start,    // Left
  crossAxisAlignment: CrossAxisAlignment.center,   // Center
  crossAxisAlignment: CrossAxisAlignment.end,      // Right
  children: [Text('A'), Text('B'), Text('C')],
)
```

## 📦 Padding & Margin

```dart
// Padding (space inside)
Padding(
  padding: EdgeInsets.all(16),  // All sides
  child: Text('Padded text'),
)

// Different sides
Padding(
  padding: EdgeInsets.only(
    left: 20,
    right: 20,
    top: 10,
    bottom: 10,
  ),
  child: Text('Custom padding'),
)

// Symmetric
Padding(
  padding: EdgeInsets.symmetric(
    horizontal: 20,  // Left & right
    vertical: 10,    // Top & bottom
  ),
  child: Text('Symmetric'),
)
```

## 🎨 Styling with Container

```dart
Container(
  width: 200,
  height: 100,
  padding: EdgeInsets.all(16),
  margin: EdgeInsets.all(20),
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(12),
    boxShadow: [
      BoxShadow(
        color: Colors.grey,
        blurRadius: 10,
        offset: Offset(0, 5),
      ),
    ],
  ),
  child: Text(
    'Styled Box',
    style: TextStyle(color: Colors.white),
  ),
)
```

## 📱 Responsive Layouts

### Expanded Widget
```dart
Row(
  children: [
    Expanded(
      child: Container(color: Colors.red, height: 100),
    ),
    Expanded(
      flex: 2,  // Takes 2x space
      child: Container(color: Colors.blue, height: 100),
    ),
    Expanded(
      child: Container(color: Colors.green, height: 100),
    ),
  ],
)
```

### MediaQuery (Get Screen Size)
```dart
double screenWidth = MediaQuery.of(context).size.width;
double screenHeight = MediaQuery.of(context).size.height;

Container(
  width: screenWidth * 0.8,  // 80% of screen width
  height: 200,
  color: Colors.blue,
)
```

## 🎯 Practice: Build a Card

```dart
Card(
  elevation: 5,
  margin: EdgeInsets.all(16),
  child: Padding(
    padding: EdgeInsets.all(16),
    child: Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Row(
          children: [
            Icon(Icons.person, size: 40),
            SizedBox(width: 16),
            Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  'John Doe',
                  style: TextStyle(
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                Text('Software Engineer'),
              ],
            ),
          ],
        ),
        Divider(height: 20),
        Text('About me: I love coding in Flutter!'),
      ],
    ),
  ),
)
```

## 🎯 What You Learned

✅ MainAxis vs CrossAxis alignment  
✅ Padding and margin  
✅ Styling with Container  
✅ Responsive layouts with Expanded  
✅ Getting screen dimensions  

👉 **[Continue to Lesson 9: Making Apps Interactive](./09-interactivity.md)**

**Next Lesson:** [Interactivity](./09-interactivity.md) ⏱️ 45 min
