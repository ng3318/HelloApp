## UC3: Display "Hello" with Command-Line Argument or Default Message

### Description
The app accepts a user's name as a command-line argument and displays a personalized greeting. If no name is provided, it defaults to "World".

### Disadvantages of Previous Use Case
UC2 crashes if no argument is given because it tries to access args[0] without checking.

### Preconditions
The application is run with or without command-line arguments.

### Main Flow
1. User runs the program with or without a name
2. Program checks if args.length > 0
3. If yes → uses args[0]
4. If no → uses "World"
5. Prints greeting

### Postconditions
User sees either:
- Hello, Alice!
- Hello, World!

### Code Example
```java
String name = (args.length > 0) ? args[0] : "World";
System.out.println("Hello, " + name + "!");