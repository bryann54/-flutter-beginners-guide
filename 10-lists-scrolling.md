# 🎯 Lists & Scrolling

## Why Lists?

Most apps show lists of things:
- Contacts
- Messages
- Products
- Posts

Flutter makes lists easy!

## 📜 ListView.builder

The best way to create scrollable lists:

```dart
ListView.builder(
  itemCount: 100,  // Number of items
  itemBuilder: (context, index) {
    return ListTile(
      leading: Icon(Icons.person),
      title: Text('Person ${index + 1}'),
      subtitle: Text('Subtitle $index'),
    );
  },
)
```

## 📝 Complete Example

```dart
class TodoList extends StatelessWidget {
  final List<String> todos = [
    'Learn Flutter',
    'Build an app',
    'Deploy to store',
    'Get users!',
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('My Todos')),
      body: ListView.builder(
        itemCount: todos.length,
        itemBuilder: (context, index) {
          return Card(
            margin: EdgeInsets.all(8),
            child: ListTile(
              leading: CircleAvatar(
                child: Text('${index + 1}'),
              ),
              title: Text(todos[index]),
              trailing: Icon(Icons.arrow_forward),
              onTap: () {
                print('Tapped: ${todos[index]}');
              },
            ),
          );
        },
      ),
    );
  }
}
```

## 🔄 GridView

Display items in a grid:

```dart
GridView.builder(
  gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,  // 2 columns
    crossAxisSpacing: 10,
    mainAxisSpacing: 10,
  ),
  itemCount: 20,
  itemBuilder: (context, index) {
    return Card(
      color: Colors.primaries[index % Colors.primaries.length],
      child: Center(
        child: Text(
          'Item $index',
          style: TextStyle(color: Colors.white, fontSize: 20),
        ),
      ),
    );
  },
)
```

## ➕ Adding/Removing Items

```dart
class DynamicList extends StatefulWidget {
  @override
  _DynamicListState createState() => _DynamicListState();
}

class _DynamicListState extends State<DynamicList> {
  List<String> items = ['Item 1', 'Item 2', 'Item 3'];

  void _addItem() {
    setState(() {
      items.add('Item ${items.length + 1}');
    });
  }

  void _removeItem(int index) {
    setState(() {
      items.removeAt(index);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Dynamic List')),
      body: ListView.builder(
        itemCount: items.length,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text(items[index]),
            trailing: IconButton(
              icon: Icon(Icons.delete),
              onPressed: () => _removeItem(index),
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _addItem,
        child: Icon(Icons.add),
      ),
    );
  }
}
```

## 🎯 What You Learned

✅ ListView.builder for efficient lists  
✅ GridView for grid layouts  
✅ Adding/removing items dynamically  
✅ List interactions (tap, delete)  

👉 **[Continue to Lesson 11: Navigation](./11-navigation.md)**

**Next Lesson:** [Navigation](./11-navigation.md) ⏱️ 40 min
