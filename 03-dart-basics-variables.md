# 🎯 Dart Basics - Variables & Types

## What Are Variables?

Think of variables as **labeled boxes** where you store information.

```
┌─────────────────┐
│   name          │  ← Label (variable name)
│                 │
│   "Alice"       │  ← Content (value)
└─────────────────┘
```

Just like a box:
- Has a **label** (so you know what's inside)
- Holds **something** (your data)
- You can **change** what's inside (usually)

## 🎮 Your First Variables

Let's jump right in! Open [DartPad](https://dartpad.dev) (online Dart playground) and try this:

```dart
void main() {
  // Create a variable called 'name'
  String name = 'Alice';
  
  // Show it on screen
  print(name);  // Shows: Alice
}
```

**Breaking it down:**
- `String` - Type of data (text)
- `name` - Variable name (the label)
- `=` - Equals sign (assignment)
- `'Alice'` - The value (what we're storing)
- `;` - End of statement (like a period in a sentence)

### Try It Yourself! 🎯

```dart
void main() {
  String favoriteColor = 'blue';
  print(favoriteColor);
  
  // Now try changing 'blue' to your favorite color!
}
```

## 📦 Types of Data (Data Types)

Dart has different "boxes" for different types of data.

### 1. String (Text)

For words, sentences, or any text.

```dart
String greeting = 'Hello!';
String name = "Alice";
String message = 'How are you?';

print(greeting);  // Hello!
print(name);      // Alice
print(message);   // How are you?
```

**String Tricks:**

```dart
// Combining strings (concatenation)
String firstName = 'Alice';
String lastName = 'Smith';
String fullName = firstName + ' ' + lastName;
print(fullName);  // Alice Smith

// String interpolation (easier way!)
String greeting = 'Hello, $firstName!';
print(greeting);  // Hello, Alice!

// Multiple lines
String poem = '''
  Roses are red,
  Violets are blue,
  Dart is awesome,
  And so are you!
''';
print(poem);

// Length of string
String word = 'Flutter';
print(word.length);  // 7

// UPPERCASE / lowercase
print(word.toUpperCase());  // FLUTTER
print(word.toLowerCase());  // flutter
```

### 2. int (Whole Numbers)

For numbers without decimals.

```dart
int age = 25;
int score = 100;
int year = 2024;

print(age);    // 25
print(score);  // 100
```

**Number Operations:**

```dart
int a = 10;
int b = 3;

print(a + b);  // 13 (addition)
print(a - b);  // 7  (subtraction)
print(a * b);  // 30 (multiplication)
print(a ~/ b); // 3  (division, whole number)
print(a % b);  // 1  (remainder/modulo)

// Increment/Decrement
int count = 5;
count++;      // count = count + 1 (now 6)
count--;      // count = count - 1 (now 5 again)
```

### 3. double (Decimal Numbers)

For numbers with decimal points.

```dart
double price = 19.99;
double temperature = 36.6;
double pi = 3.14159;

print(price);        // 19.99
print(temperature);  // 36.6
```

**Decimal Math:**

```dart
double a = 10.5;
double b = 2.0;

print(a + b);  // 12.5
print(a - b);  // 8.5
print(a * b);  // 21.0
print(a / b);  // 5.25 (exact division)
```

### 4. bool (True/False)

For yes/no, on/off, true/false values.

```dart
bool isRaining = true;
bool isWeekend = false;
bool hasLicense = true;

print(isRaining);  // true
print(isWeekend);  // false
```

**Boolean Logic:**

```dart
bool isAdult = true;
bool hasTicket = false;

// NOT (!)
print(!isAdult);      // false (opposite of true)

// AND (&&) - both must be true
print(isAdult && hasTicket);  // false

// OR (||) - at least one must be true
print(isAdult || hasTicket);  // true
```

### 5. num (Any Number)

Can hold both int and double.

```dart
num age = 25;        // int
num price = 19.99;   // double
num score = 100;     // int

// Flexible, but less specific
```

## 🎨 Visual Type Summary

```
┌──────────┬─────────────┬──────────────────┐
│   Type   │  Example    │   Use For        │
├──────────┼─────────────┼──────────────────┤
│ String   │ 'Hello'     │ Text             │
│ int      │ 42          │ Whole numbers    │
│ double   │ 3.14        │ Decimals         │
│ bool     │ true/false  │ Yes/No values    │
│ num      │ 10 or 10.5  │ Any number       │
└──────────┴─────────────┴──────────────────┘
```

## 🔄 Type Conversion

Sometimes you need to change one type to another.

```dart
// String to int
String ageText = '25';
int age = int.parse(ageText);
print(age);  // 25 (now a number!)

// String to double
String priceText = '19.99';
double price = double.parse(priceText);
print(price);  // 19.99

// int to String
int score = 100;
String scoreText = score.toString();
print(scoreText);  // '100' (now text!)

// double to String
double temp = 36.6;
String tempText = temp.toString();
print(tempText);  // '36.6'

// double to int (removes decimals)
double price = 19.99;
int roundedPrice = price.toInt();
print(roundedPrice);  // 19
```

## 🎯 Variable Rules

### ✅ Good Variable Names
```dart
String userName = 'Alice';
int userAge = 25;
double accountBalance = 1000.50;
bool isLoggedIn = true;
```

**Rules for naming:**
- Start with letter or underscore: `name`, `_private`
- Can contain letters, numbers, underscore: `user123`, `my_name`
- Case-sensitive: `name` ≠ `Name` ≠ `NAME`
- Use camelCase: `firstName`, `myAge`, `totalScore`

### ❌ Bad Variable Names
```dart
String 1name = 'Alice';      // Can't start with number!
int my-age = 25;             // No dashes allowed!
double price$ = 10.99;       // No special characters!
bool is logged in = true;    // No spaces!
```

### 💡 Naming Conventions

```dart
// Variables: camelCase
String firstName = 'Alice';
int totalCount = 10;

// Constants: camelCase with const
const double pi = 3.14159;
const int maxAttempts = 3;

// Descriptive names
String userName = 'Alice';     // ✅ Good
String x = 'Alice';            // ❌ What is x?

int numberOfStudents = 25;     // ✅ Clear
int n = 25;                    // ❌ What is n?

bool isLoggedIn = true;        // ✅ Descriptive
bool b = true;                 // ❌ What does b mean?
```

## 🔒 Final vs Const vs Var

### var (Variable Type Inferred)
```dart
var name = 'Alice';      // Dart knows it's a String
var age = 25;            // Dart knows it's an int
var price = 19.99;       // Dart knows it's a double

// Can change value
name = 'Bob';            // ✅ OK
age = 30;                // ✅ OK

// But can't change type
name = 25;               // ❌ Error! name is String, not int
```

### final (Set Once, Can't Change)
```dart
final String name = 'Alice';
final int age = 25;

// OR let Dart figure out the type
final name = 'Alice';
final age = 25;

// Can't change
name = 'Bob';            // ❌ Error! final can't change

// Use for values set at runtime
final currentTime = DateTime.now();
```

### const (Compile-Time Constant)
```dart
const double pi = 3.14159;
const int maxUsers = 100;

// Must be known at compile time
const currentTime = DateTime.now();  // ❌ Error!

// Can't change
pi = 3.14;               // ❌ Error! const can't change

// Use for values that never change
const String appName = 'MyApp';
const int daysInWeek = 7;
```

**When to use what?**

```dart
var name = 'Alice';          // Value can change, type inferred
final userId = getUserId();  // Set once at runtime
const pi = 3.14159;         // Never changes, known at compile
```

## 🎮 Practice Exercises

### Exercise 1: Personal Info
```dart
void main() {
  // Create variables for your info
  String yourName = 'Your Name';
  int yourAge = 0;
  double yourHeight = 0.0;
  bool likesFlutter = true;
  
  // Print them all
  print('Name: $yourName');
  print('Age: $yourAge');
  print('Height: $yourHeight meters');
  print('Likes Flutter: $likesFlutter');
}
```

### Exercise 2: Calculator
```dart
void main() {
  // Create two numbers
  int num1 = 10;
  int num2 = 5;
  
  // Calculate and print
  print('Sum: ${num1 + num2}');
  print('Difference: ${num1 - num2}');
  print('Product: ${num1 * num2}');
  print('Quotient: ${num1 / num2}');
}
```

### Exercise 3: Temperature Converter
```dart
void main() {
  // Fahrenheit to Celsius
  double fahrenheit = 98.6;
  double celsius = (fahrenheit - 32) * 5 / 9;
  
  print('$fahrenheit°F = ${celsius.toStringAsFixed(2)}°C');
}
```

## 🧪 Common Mistakes & How to Fix Them

### Mistake 1: Forgetting Semicolon
```dart
❌ Wrong:
String name = 'Alice'
print(name)

✅ Correct:
String name = 'Alice';
print(name);
```

### Mistake 2: Wrong Quotes
```dart
❌ Wrong:
String name = "Alice'; // Mixing quotes
String message = 'It's a nice day'; // Apostrophe breaks string

✅ Correct:
String name = 'Alice';
String message = "It's a nice day"; // Use double quotes
String message2 = 'It\'s a nice day'; // Or escape with \
```

### Mistake 3: Type Mismatch
```dart
❌ Wrong:
int age = '25';        // String in int variable
double price = 'free'; // String in double variable

✅ Correct:
int age = 25;
String ageText = '25';
double price = 0.0;
String priceText = 'free';
```

## 🎯 Quick Reference

```dart
// String
String text = 'Hello';
String multiline = '''Line 1
Line 2''';
String combined = 'Hello ' + 'World';
String interpolated = 'Value: $text';

// Numbers
int whole = 42;
double decimal = 3.14;
num anyNumber = 10; // or 10.5

// Boolean
bool yes = true;
bool no = false;

// Conversion
int.parse('123');           // String → int
double.parse('12.34');      // String → double
someNumber.toString();       // Number → String
someDouble.toInt();         // double → int

// Variable types
var inferred = 'Alice';     // Type inferred
final setOnce = getValue(); // Set once
const neverChanges = 100;   // Compile-time constant
```

## 🎯 What You Learned

✅ Variables store data  
✅ Different types for different data (String, int, double, bool)  
✅ How to name variables properly  
✅ Difference between var, final, and const  
✅ Converting between types  
✅ String interpolation for combining text and variables  

## 🚀 Ready for More?

Now that you can store data, let's learn how to make decisions and repeat actions!

👉 **[Continue to Lesson 4: Functions & Control Flow](./04-dart-basics-functions.md)**

---

## 🎓 Quiz Time!

**Question 1:** What type should you use for someone's name?
<details>
<summary>Answer</summary>
`String` - because names are text!

```dart
String name = 'Alice';
```
</details>

**Question 2:** What's the difference between int and double?
<details>
<summary>Answer</summary>
- `int` is for whole numbers: 1, 2, 100, -5
- `double` is for decimals: 1.5, 3.14, -2.7
</details>

**Question 3:** How do you combine strings?
<details>
<summary>Answer</summary>
Two ways:

```dart
// Concatenation
String full = first + ' ' + last;

// Interpolation (better!)
String full = '$first $last';
```
</details>

**Question 4:** What's wrong with this code?
```dart
String age = 25;
```
<details>
<summary>Answer</summary>
Type mismatch! `age` is declared as String but 25 is a number.

```dart
// Correct:
int age = 25;
// Or
String age = '25';
```
</details>

---

**Next Lesson:** [Functions & Control Flow](./04-dart-basics-functions.md) ⏱️ 30 min

**Keep it up!** 🌟
