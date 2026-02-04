# Dart Basics - Functions & Control Flow

## What Are Functions?

Think of a function as a **recipe** or a **machine**:
- You give it some **ingredients** (inputs)
- It does some **work** (processing)
- It gives you back a **result** (output)

```
┌─────────────────────┐
│   Recipe Machine    │
│                     │
│  Ingredients →      │
│    [Flour, Eggs]    │
│                     │
│  Process →          │
│    [Mix, Bake]      │
│                     │
│  Result →           │
│    [Cake!]       │
└─────────────────────┘
```

## Your First Function

```dart
void main() {
  // Call (use) the function
  sayHello();
}

// Define the function
void sayHello() {
  print('Hello, World!');
}
```

**Breaking it down:**
- `void` - Returns nothing (just does something)
- `sayHello` - Function name
- `()` - Parameters (empty here, no inputs needed)
- `{}` - Function body (what it does)

### Try It! 

```dart
void main() {
  greet();
  greet();
  greet();
}

void greet() {
  print('Welcome to Flutter!');
}
// Prints "Welcome to Flutter!" three times!
```

## Functions with Parameters (Inputs)

Functions can take inputs to work with:

```dart
void main() {
  greetPerson('Alice');
  greetPerson('Bob');
  greetPerson('Charlie');
}

void greetPerson(String name) {
  print('Hello, $name!');
}
// Output:
// Hello, Alice!
// Hello, Bob!
// Hello, Charlie!
```

**Multiple Parameters:**

```dart
void main() {
  introduce('Alice', 25);
  introduce('Bob', 30);
}

void introduce(String name, int age) {
  print('My name is $name and I am $age years old.');
}
//my name is Alice and I am 25 years old.
//my name is Bob and I am 30 years old.
```

## Functions that Return Values

Some functions give you back a result:

```dart
void main() {
  int result = add(5, 3);
  print('5 + 3 = $result');  // 5 + 3 = 8
}

int add(int a, int b) {
  return a + b;
}
```

**Breaking it down:**
- `int` before function name - Returns an integer
- `return` - Gives back the result
- `a + b` - The value being returned

### More Examples:

```dart
// Return a String
String getGreeting(String name) {
  return 'Hello, $name!';
}

// Return a double
double calculateTax(double amount) {
  return amount * 0.1;  // 10% tax
}

// Return a bool
bool isAdult(int age) {
  return age >= 18;
}

// Use them
void main() {
  String greeting = getGreeting('Alice');
  double tax = calculateTax(100.0);
  bool canVote = isAdult(20);
  
  print(greeting);  // Hello, Alice!
  print(tax);       // 10.0
  print(canVote);   // true
}
```

## Arrow Functions (Short Syntax)

For simple functions, use arrow syntax:

```dart
// Long way
int add(int a, int b) {
  return a + b;
}

// Short way (arrow function)
int add(int a, int b) => a + b;

// More examples
String greet(String name) => 'Hello, $name!';
double square(double x) => x * x;
bool isEven(int n) => n % 2 == 0;

// Use them
void main() {
  print(add(5, 3));        // 8
  print(greet('Alice'));   // Hello, Alice!
  print(square(4.0));      // 16.0
  print(isEven(7));        // false
}
```

## Optional Parameters

### Optional Positional Parameters

```dart
String greet(String name, [String? greeting]) {
  if (greeting != null) {
    return '$greeting, $name!';
  }
  return 'Hello, $name!';
}

void main() {
  print(greet('Alice'));           // Hello, Alice!
  print(greet('Bob', 'Hi'));       // Hi, Bob!
  print(greet('Charlie', 'Hey'));  // Hey, Charlie!
}
```

### Named Parameters

```dart
void introduce({required String name, int age = 0, String? city}) {
  print('Name: $name');
  print('Age: $age');
  if (city != null) {
    print('City: $city');
  }
}

void main() {
  introduce(name: 'Alice');
  introduce(name: 'Bob', age: 25);
  introduce(name: 'Charlie', age: 30, city: 'New York');
}
```

**Why named parameters?**
- More readable
- Order doesn't matter
- Can skip optional ones

```dart
// Positional (must be in order)
createUser('Alice', 25, 'alice@email.com', 'New York');

// Named (any order!)
createUser(
  email: 'alice@email.com',
  name: 'Alice',
  city: 'New York',
  age: 25,
);
```

## If-Else Statements (Making Decisions)

```dart
void main() {
  int age = 20;
  
  if (age >= 18) {
    print('You are an adult');
  } else {
    print('You are a minor');
  }
}
```

**Visual Flow:**

```
Start
  ↓
Check: age >= 18?
  ↓         ↓
 Yes       No
  ↓         ↓
Adult    Minor
  ↓         ↓
End ← ← ← ← ←
```

### Multiple Conditions (else if)

```dart
void checkGrade(int score) {
  if (score >= 90) {
    print('Grade: A');
  } else if (score >= 80) {
    print('Grade: B');
  } else if (score >= 70) {
    print('Grade: C');
  } else if (score >= 60) {
    print('Grade: D');
  } else {
    print('Grade: F');
  }
}

void main() {
  checkGrade(95);  // Grade: A
  checkGrade(75);  // Grade: C
  checkGrade(50);  // Grade: F
}
```

### Comparison Operators

```dart
void main() {
  int a = 10;
  int b = 5;
  
  print(a == b);  // false (equal to)
  print(a != b);  // true  (not equal to)
  print(a > b);   // true  (greater than)
  print(a < b);   // false (less than)
  print(a >= b);  // true  (greater than or equal)
  print(a <= b);  // false (less than or equal)
}
```

### Logical Operators

```dart
void main() {
  bool hasTicket = true;
  bool hasID = true;
  int age = 20;
  
  // AND (&&) - both must be true
  if (hasTicket && hasID) {
    print('Welcome to the event!');
  }
  
  // OR (||) - at least one must be true
  if (hasTicket || age < 12) {
    print('You can enter');
  }
  
  // NOT (!) - opposite
  if (!hasTicket) {
    print('Please buy a ticket');
  }
}
```

## Loops (Repeating Actions)

### For Loop (Count-based)

```dart
void main() {
  // Count from 1 to 5
  for (int i = 1; i <= 5; i++) {
    print('Count: $i');
  }
  // Output: Count: 1, Count: 2, Count: 3, Count: 4, Count: 5
}
```

**Breaking it down:**
- `int i = 1` - Start at 1
- `i <= 5` - Keep going while i is 5 or less
- `i++` - Add 1 each time

**More Examples:**

```dart
// Count backwards
for (int i = 10; i >= 1; i--) {
  print(i);
}
// 10, 9, 8, 7, 6, 5, 4, 3, 2, 1

// Skip numbers
for (int i = 0; i <= 10; i += 2) {
  print(i);
}
// 0, 2, 4, 6, 8, 10

// Print names
List<String> names = ['Alice', 'Bob', 'Charlie'];
for (int i = 0; i < names.length; i++) {
  print('${i + 1}. ${names[i]}');
}
// 1. Alice
// 2. Bob
// 3. Charlie
```

### For-In Loop (For Collections)

Easier way to loop through lists:

```dart
void main() {
  List<String> fruits = ['Apple', 'Banana', 'Orange'];
  
  for (String fruit in fruits) {
    print('I like $fruit');
  }
}
// Output:
// I like Apple
// I like Banana
// I like Orange
```

### While Loop (Condition-based)

```dart
void main() {
  int count = 1;
  
  while (count <= 5) {
    print('Count: $count');
    count++;
  }
}
```

**When to use while:**
- Don't know how many times to loop
- Loop until condition is false

```dart
// Game loop example
int lives = 3;
int score = 0;

while (lives > 0) {
  print('Playing... Score: $score');
  score += 10;
  lives--;
}
print('Game Over! Final Score: $score');
```

### Do-While Loop

Runs at least once, then checks condition:

```dart
void main() {
  int number = 1;
  
  do {
    print(number);
    number++;
  } while (number <= 5);
}
```

## Break and Continue

### Break (Exit Loop)

```dart
void main() {
  for (int i = 1; i <= 10; i++) {
    if (i == 5) {
      break;  // Stop the loop when i is 5
    }
    print(i);
  }
  // Output: 1, 2, 3, 4
}
```

### Continue (Skip This Iteration)

```dart
void main() {
  for (int i = 1; i <= 5; i++) {
    if (i == 3) {
      continue;  // Skip 3
    }
    print(i);
  }
  // Output: 1, 2, 4, 5 (skips 3)
}
```

## Switch Statements

Better than lots of if-else for specific values:

```dart
void main() {
  String day = 'Monday';
  
  switch (day) {
    case 'Monday':
      print('Start of work week ');
      break;
    case 'Friday':
      print('Almost weekend! ');
      break;
    case 'Saturday':
    case 'Sunday':
      print('Weekend! ');
      break;
    default:
      print('Regular day');
  }
}
```

## Practice Exercises

### Exercise 1: Temperature Checker

```dart
void checkTemperature(double temp) {
  if (temp > 30) {
    print('It\'s hot! ');
  } else if (temp > 20) {
    print('Nice weather! ');
  } else if (temp > 10) {
    print('A bit cool ');
  } else {
    print('It\'s cold! ');
  }
}

void main() {
  checkTemperature(35);
  checkTemperature(25);
  checkTemperature(15);
  checkTemperature(5);
}
```

### Exercise 2: Multiplication Table

```dart
void multiplicationTable(int number) {
  for (int i = 1; i <= 10; i++) {
    print('$number × $i = ${number * i}');
  }
}

void main() {
  multiplicationTable(5);
}
```

### Exercise 3: Password Validator

```dart
bool isValidPassword(String password) {
  if (password.length < 8) {
    print('Password too short');
    return false;
  }
  if (!password.contains(RegExp(r'[0-9]'))) {
    print('Password must contain a number');
    return false;
  }
  print('Password is valid!');
  return true;
}

void main() {
  isValidPassword('hello');      // Too short
  isValidPassword('helloworld'); // No number
  isValidPassword('hello123');   // Valid!
}
```

### Exercise 4: Sum Calculator

```dart
int sumNumbers(int start, int end) {
  int sum = 0;
  for (int i = start; i <= end; i++) {
    sum += i;
  }
  return sum;
}

void main() {
  int result = sumNumbers(1, 10);
  print('Sum of 1 to 10 = $result');  // 55
}
```

## Ternary Operator (Short If-Else)

```dart
// Long way
String checkAge(int age) {
  if (age >= 18) {
    return 'Adult';
  } else {
    return 'Minor';
  }
}

// Short way (ternary)
String checkAge(int age) => age >= 18 ? 'Adult' : 'Minor';

void main() {
  print(checkAge(20));  // Adult
  print(checkAge(15));  // Minor
}
```

**Syntax:** `condition ? valueIfTrue : valueIfFalse`

## What You Learned

✅ Functions organize code into reusable blocks  
✅ Parameters pass data into functions  
✅ Return values give data back  
✅ If-else makes decisions  
✅ Loops repeat actions  
✅ Break exits loops, continue skips iterations  
✅ Switch handles multiple specific cases  

## Ready for Classes?

You now know how to organize code with functions and control its flow. Next, we'll learn about classes - the blueprint for creating objects!

 **[Continue to Lesson 5: Classes & Objects](./05-dart-basics-classes.md)**

---

**Next Lesson:** [Classes & Objects](./05-dart-basics-classes.md) ⏱️ 30 min

**Great progress!** 
