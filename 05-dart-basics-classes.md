# 🎯 Dart Basics - Classes & Objects

## What Are Classes?

Think of a class as a **blueprint** or **template**:
- Like a cookie cutter for making cookies
- Like a blueprint for building houses
- Like a template for creating documents

```
Blueprint (Class)      →     Actual Objects
    🏠                →     🏠 🏠 🏠
   House              →    House1, House2, House3
```

## 🍪 Real-World Analogy

**Cookie Cutter (Class):**
- Defines the shape
- Defines the properties (size, design)
- Can make many cookies from one cutter

**Cookies (Objects):**
- Made from the same cutter
- Each can have different flavors
- Each is a separate cookie

## 🎮 Your First Class

```dart
class Dog {
  String name = '';
  int age = 0;
  
  void bark() {
    print('$name says: Woof!');
  }
}

void main() {
  // Create a dog object
  Dog myDog = Dog();
  myDog.name = 'Buddy';
  myDog.age = 3;
  
  myDog.bark();  // Buddy says: Woof!
}
```

**Breaking it down:**
- `class Dog` - Define the blueprint
- `String name` - Property (characteristic)
- `void bark()` - Method (action/behavior)
- `Dog myDog = Dog()` - Create object from class

## 📦 Properties (Variables in a Class)

```dart
class Person {
  String name = '';
  int age = 0;
  String email = '';
  bool isStudent = false;
}

void main() {
  Person alice = Person();
  alice.name = 'Alice';
  alice.age = 25;
  alice.email = 'alice@email.com';
  alice.isStudent = true;
  
  print('${alice.name} is ${alice.age} years old');
}
```

## 🎬 Methods (Functions in a Class)

```dart
class Calculator {
  int add(int a, int b) {
    return a + b;
  }
  
  int subtract(int a, int b) {
    return a - b;
  }
  
  int multiply(int a, int b) {
    return a * b;
  }
}

void main() {
  Calculator calc = Calculator();
  
  print(calc.add(5, 3));       // 8
  print(calc.subtract(10, 4)); // 6
  print(calc.multiply(7, 6));  // 42
}
```

## 🏗️ Constructors (Creating Objects)

### Default Constructor

```dart
class Person {
  String name;
  int age;
  
  // Constructor
  Person(this.name, this.age);
}

void main() {
  Person alice = Person('Alice', 25);
  Person bob = Person('Bob', 30);
  
  print('${alice.name} is ${alice.age}');
  print('${bob.name} is ${bob.age}');
}
```

### Named Constructor

```dart
class Point {
  double x;
  double y;
  
  // Default constructor
  Point(this.x, this.y);
  
  // Named constructor
  Point.origin() : x = 0, y = 0;
  
  Point.fromCoordinates(double x, double y) 
      : this.x = x, this.y = y;
}

void main() {
  Point p1 = Point(3, 4);
  Point p2 = Point.origin();  // (0, 0)
  Point p3 = Point.fromCoordinates(5, 10);
}
```

### Optional Parameters in Constructor

```dart
class User {
  String name;
  int age;
  String? email;
  
  User({
    required this.name,
    required this.age,
    this.email,
  });
}

void main() {
  User user1 = User(name: 'Alice', age: 25);
  User user2 = User(
    name: 'Bob',
    age: 30,
    email: 'bob@email.com',
  );
}
```

## 🔒 Private Properties (Encapsulation)

Use `_` to make properties private:

```dart
class BankAccount {
  String _accountNumber;
  double _balance;
  
  BankAccount(this._accountNumber, this._balance);
  
  // Getter
  double get balance => _balance;
  
  // Method to deposit
  void deposit(double amount) {
    if (amount > 0) {
      _balance += amount;
      print('Deposited: \$${amount}');
    }
  }
  
  // Method to withdraw
  bool withdraw(double amount) {
    if (amount <= _balance) {
      _balance -= amount;
      print('Withdrawn: \$${amount}');
      return true;
    }
    print('Insufficient funds');
    return false;
  }
}

void main() {
  BankAccount account = BankAccount('12345', 1000);
  
  print('Balance: \$${account.balance}');
  account.deposit(500);
  account.withdraw(200);
  print('New balance: \$${account.balance}');
}
```

## 👨‍👩‍👧 Inheritance (Extending Classes)

```dart
// Parent class
class Animal {
  String name;
  
  Animal(this.name);
  
  void eat() {
    print('$name is eating');
  }
}

// Child class extends parent
class Dog extends Animal {
  String breed;
  
  Dog(String name, this.breed) : super(name);
  
  void bark() {
    print('$name says: Woof!');
  }
}

class Cat extends Animal {
  bool isIndoor;
  
  Cat(String name, this.isIndoor) : super(name);
  
  void meow() {
    print('$name says: Meow!');
  }
}

void main() {
  Dog dog = Dog('Buddy', 'Golden Retriever');
  dog.eat();   // From Animal
  dog.bark();  // From Dog
  
  Cat cat = Cat('Whiskers', true);
  cat.eat();   // From Animal
  cat.meow();  // From Cat
}
```

## 🎯 Practice Exercises

### Exercise 1: Create a Car Class

```dart
class Car {
  String brand;
  String model;
  int year;
  
  Car(this.brand, this.model, this.year);
  
  void displayInfo() {
    print('$year $brand $model');
  }
  
  int getAge() {
    return DateTime.now().year - year;
  }
}

void main() {
  Car myCar = Car('Toyota', 'Camry', 2020);
  myCar.displayInfo();
  print('Age: ${myCar.getAge()} years');
}
```

### Exercise 2: Rectangle Class

```dart
class Rectangle {
  double width;
  double height;
  
  Rectangle(this.width, this.height);
  
  double get area => width * height;
  double get perimeter => 2 * (width + height);
  
  void displayInfo() {
    print('Rectangle: ${width}x${height}');
    print('Area: $area');
    print('Perimeter: $perimeter');
  }
}

void main() {
  Rectangle rect = Rectangle(5, 3);
  rect.displayInfo();
}
```

## 🎯 What You Learned

✅ Classes are blueprints for creating objects  
✅ Objects are instances of classes  
✅ Properties store data  
✅ Methods define behavior  
✅ Constructors initialize objects  
✅ Inheritance allows code reuse  

## 🚀 Ready for Flutter?

Now you know Dart fundamentals! Let's start building actual Flutter apps!

👉 **[Continue to Lesson 6: Your First Flutter App](./06-first-flutter-app.md)**

---

**Next Lesson:** [Your First Flutter App](./06-first-flutter-app.md) ⏱️ 30 min

**Almost there!** 🎉
