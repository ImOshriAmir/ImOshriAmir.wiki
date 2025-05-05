Okay, here is the detailed expansion for **Section 1: Required Foundations (Prerequisites)**, focusing on C# implementation and concepts relevant to the 5-unit Bagrut syllabus for 11th grade (2025 Mikud).


**Section 1: Required Foundations (Prerequisites) (Expanded)**

This section reviews the fundamental programming concepts in C# that are essential prerequisites for the advanced topics covered in the Bagrut syllabus. Mastery of these concepts, typically covered in the 10th grade, is assumed.

**Chapter 1: Introduction**

* **Algorithms:** An algorithm is a finite sequence of well-defined, computer-implementable instructions, typically to solve a class of problems or to perform a computation. Key characteristics include finiteness, definiteness, input, output, and effectiveness.
* **Problem-Solving Steps:** A general approach involves:
    1.  Understanding the problem.
    2.  Devising a plan (designing an algorithm).
    3.  Carrying out the plan (writing the code).
    4.  Looking back (testing and debugging).
* **Programming Languages (C#):** C# is a high-level, object-oriented programming language developed by Microsoft. It's used to provide precise instructions to the computer. High-level languages are closer to human language than machine code.
* **Compilation:** C# code is typically compiled. The source code (what you write) is translated by a compiler into an intermediate language (CIL - Common Intermediate Language), which is then executed by the .NET Runtime's Just-In-Time (JIT) compiler into native machine code. This process checks for syntax errors before execution.
* **Development Environment (IDE):** Tools like Visual Studio or VS Code provide an Integrated Development Environment (IDE) with features like code editing, compiling, debugging, and project management, simplifying the development process.

**Chapter 2: Programming Fundamentals**

* **Variables & Data Types:**
    * **Variables:** Named storage locations in memory whose value can change during program execution.
    * **Declaration:** `type variableName;` (e.g., `int age;`)
    * **Initialization:** Assigning an initial value using the assignment operator `=`. (e.g., `age = 17;` or `int age = 17;`)
    * **Core C# Data Types (Value Types):**
        * `int`: Stores whole numbers (e.g., -5, 0, 120).
        * `double`: Stores floating-point numbers (numbers with decimal points, e.g., 3.14, -0.5, 95.5). Used for calculations requiring precision.
        * `char`: Stores a single character (e.g., 'A', 'b', '?', '7'). Enclosed in single quotes.
        * `bool`: Stores boolean values: `true` or `false`. Used for logical conditions.
    * **String Type (Reference Type):**
        * `string`: Stores sequences of characters (text). Enclosed in double quotes (e.g., `"Hello World"`, `"C#"`, `""`). Although a reference type, it exhibits some value-type behaviors (immutability).
    * **Constants:** Variables whose value cannot be changed after initialization. Declared using the `const` keyword. (e.g., `const double PI = 3.14159;`)

* **Operators:** Symbols that perform operations on operands (variables or values).
    * **Arithmetic:** `+` (addition), `-` (subtraction), `*` (multiplication), `/` (division - integer division if both operands are integers), `%` (modulo - remainder of division).
    * **Relational:** `==` (equal to), `!=` (not equal to), `<` (less than), `>` (greater than), `<=` (less than or equal to), `>=` (greater than or equal to). Result in a `bool` value.
    * **Logical:** `&&` (logical AND), `||` (logical OR), `!` (logical NOT). Used to combine boolean conditions.
    * **Assignment:** `=` (simple assignment), `+=`, `-=`, `*=`, `/=`, `%=` (compound assignment).
    * **Increment/Decrement:** `++` (increment by 1), `--` (decrement by 1). Can be pre-fix (`++x`) or post-fix (`x++`).
    * **Precedence:** Determines the order in which operators are evaluated (e.g., `*` and `/` before `+` and `-`). Parentheses `()` can override precedence.

* **Input/Output (Console):**

    * **Output:**
        * Prints the value followed by a newline character:
          ```csharp
          Console.WriteLine(value);
          ```
        * Prints the value without a newline:    
          ```csharp 
          Console.Write(value);
          ``` 
        * String Interpolation: A convenient way to embed expressions in strings: 
          ```csharp 
          Console.WriteLine($"Name: {name}, Age: {age}");
          ```

    * **Input:**
        * Reads a line of text entered by the user from the console, returning it as a `string`:
          ```csharp
          Console.ReadLine();
          ```

    * **Type Conversion for Input:** 
        * Input read using `ReadLine()` is always a string. 
        * To use it as another type, explicit conversion (parsing) is needed:
            * Explicit conversion (Parsing) to int:
              ```csharp 
              int num = int.Parse(Console.ReadLine());
              ```
            * Explicit conversion (Parsing) to double:
              ```csharp 
              double val = double.Parse(Console.ReadLine());
              ```
            * Explicit conversion (Parsing) to char:
              ```csharp 
              char ch = char.Parse(Console.ReadLine());
              ```
              (Reads only the first character if multiple are entered)

    * **Type Conversion for Output:** 
        * Most types can be converted to strings for output automatically or by using the `.ToString()` method:
        * Example:
          ```csharp
          String output = age.ToString();
          ```

* **`string` Type Operations:**

    * **Concatenation:** 
      Joining strings using `+`. (e.g., `string fullName = firstName + " " + lastName;`)
    * **Length:** `myString.Length` - Property returning the number of characters.
    * **Accessing Characters:** `myString[index]` - Returns the `char` at the specified zero-based index.
    * **Common Methods:**
        * `myString.Substring(startIndex, length)`: Returns a portion of the string.
        * `myString.IndexOf(substring)`: Returns the starting index of the first occurrence of a substring (-1 if not found).
        * `string1.Equals(string2)` or `string1 == string2`: Compares strings for equality (case-sensitive).
        * `string1.CompareTo(string2)`: Compares strings lexicographically (returns <0, 0, or >0).
        * `myString.ToUpper()`, `myString.ToLower()`: Returns a new string in upper/lower case.
    * **Immutability:** Strings in C# are immutable. Methods like `ToUpper`, `Substring`, etc., do *not* change the original string; they return a *new* string with the modification.

**Chapter 3: Conditional Execution**

* **`if` Statement:** Executes a block of code only if a specified boolean condition evaluates to `true`.
    ```csharp
    if (grade >= 60)
    {
        Console.WriteLine("Passed");
    }
    ```
* **`if-else` Statement:** Executes one block of code if the condition is `true` and another block if it's `false`.
    ```csharp
    if (temperature > 30)
    {
        Console.WriteLine("Hot");
    }
    else
    {
        Console.WriteLine("Not hot");
    }
    ```
* **`if-else if-else` Ladder:** Checks multiple conditions sequentially. The block associated with the first `true` condition is executed. An optional final `else` handles the case where none of the preceding conditions are true.
    ```csharp
    if (score >= 90)
    {
        Console.WriteLine("Grade: A");
    }
    else if (score >= 80)
    {
        Console.WriteLine("Grade: B");
    }
    else if (score >= 70)
    {
        Console.WriteLine("Grade: C");
    }
    else
    {
        Console.WriteLine("Grade: F");
    }
    ```
* **`switch` Statement:** Selects one of many code blocks to execute based on the value of an expression (often an `int` or `string`).
    ```csharp
    Console.WriteLine("Enter command (1=Start, 2=Stop, 3=Pause):");
    int command = int.Parse(Console.ReadLine());

    switch (command)
    {
        case 1:
            Console.WriteLine("Starting...");
            break; // Essential to prevent fall-through
        case 2:
            Console.WriteLine("Stopping...");
            break;
        case 3:
            Console.WriteLine("Pausing...");
            break;
        default: // Optional: Executes if no case matches
            Console.WriteLine("Invalid command");
            break;
    }
    ```
* **Nested Conditionals:** Placing `if` or `switch` statements inside other conditional blocks to handle more complex logic.
* **Boolean Expressions:** Conditions used in `if`, `while`, etc., formed using relational and logical operators.

**Chapter 4: Iterative Execution (Loops)**

Loops allow executing a block of code repeatedly.

* **`while` Loop:** Repeats a block as long as a boolean condition remains `true`. The condition is checked *before* each iteration.
    ```csharp
    int count = 0;
    while (count < 5)
    {
        Console.WriteLine($"Count is: {count}");
        count++; // Crucial to eventually make the condition false
    }
    ```
* **`do-while` Loop:** Similar to `while`, but the condition is checked *after* the loop body executes. Guarantees the body runs at least once.
    ```csharp
    string input;
    do
    {
        Console.Write("Enter 'quit' to exit: ");
        input = Console.ReadLine();
    } while (input != "quit");
    ```
* **`for` Loop:** Typically used when the number of iterations is known beforehand. Consolidates initialization, condition checking, and iteration update in one line.
    ```csharp
    // Print numbers 0 through 9
    for (int i = 0; i < 10; i++) // initializer; condition; iterator
    {
        Console.WriteLine($"i = {i}");
    }
    ```
* **Nested Loops:** Placing one loop inside another. The inner loop completes all its iterations for each single iteration of the outer loop.
    ```csharp
    for (int i = 1; i <= 3; i++)
    {
        for (int j = 1; j <= 2; j++)
        {
            Console.WriteLine($"i={i}, j={j}");
        }
    }
    // Output: i=1,j=1; i=1,j=2; i=2,j=1; i=2,j=2; i=3,j=1; i=3,j=2
    ```
* **`break`:** Immediately exits the innermost loop it's contained within.
* **`continue`:** Skips the remaining code in the current loop iteration and proceeds to the next iteration's condition check/update.

**Chapter 5: Sequential Data Structures (Arrays - Basics)**

*(Note: The Mikud excludes 2D arrays, binary search, and sorting algorithms from this foundational chapter)*

* **Definition:** An array is a data structure that stores a fixed-size sequential collection of elements of the *same* data type. Elements are stored in contiguous memory locations.
* **Declaration & Initialization:**
    * `type[] arrayName;` (Declares a reference)
    * `arrayName = new type[size];` (Allocates memory for `size` elements, initialized to default values e.g., 0 for `int`, `false` for `bool`, `null` for objects)
    * `type[] arrayName = new type[size];` (Combined)
    * `type[] arrayName = {value1, value2, ...};` (Declaration with an initializer list - size is inferred)
    ```csharp
    int[] scores = new int[5]; // Array of 5 integers, initialized to 0
    string[] names = {"Alice", "Bob", "Charlie"}; // Array of 3 strings
    bool[] flags = new bool[10]; // Array of 10 booleans, initialized to false
    ```
* **Accessing Elements:** Uses a zero-based index (the first element is at index 0).
    * `arrayName[index]` (e.g., `scores[0] = 95;`, `string first = names[0];`)
    * Index must be between 0 and `arrayName.Length - 1`. Accessing outside this range causes an `IndexOutOfRangeException` at runtime.
* **`Length` Property:** Returns the number of elements the array can hold.
    * `int nameCount = names.Length; // nameCount will be 3`
* **Traversal:** Iterating through array elements, commonly using a `for` loop.
    ```csharp
    // Print all scores
    for (int i = 0; i < scores.Length; i++)
    {
        Console.WriteLine($"Score at index {i}: {scores[i]}");
    }

    // Calculate sum
    int sum = 0;
    for (int i = 0; i < scores.Length; i++)
    {
        sum += scores[i];
    }
    ```
* **Sequential Search:** A basic algorithm to find the index of a specific value in an array.
    ```csharp
    // Finds the index of the first occurrence of 'valueToFind' in 'arr'
    // Returns -1 if not found.
    public static int SequentialSearch(int[] arr, int valueToFind)
    {
        for (int i = 0; i < arr.Length; i++)
        {
            if (arr[i] == valueToFind)
            {
                return i; // Found at index i
            }
        }
        return -1; // Not found
    }
    ```
* **Arrays of Objects:** Arrays can store references to objects.
    ```csharp
    // Assuming a class 'Student' exists with a constructor
    Student[] classRoster = new Student[30]; // Array to hold 30 Student references (initially null)

    // Must initialize each element with a new object
    for (int i = 0; i < classRoster.Length; i++)
    {
        // Example: Assuming a default constructor or reading data
        classRoster[i] = new Student(/* constructor arguments */); // Using new()
    }

    // Accessing object members
    classRoster[0].SetName("David");
    string studentName = classRoster[1].GetName();
    ```

**Chapter 6: Object-Oriented Programming (OOP) Basics**

* **Concept:** A programming paradigm based on the concept of "objects", which can contain data (in the form of fields or attributes, often called properties) and code (in the form of procedures, often called methods). Key principles include Encapsulation and Abstraction.
* **Classes:** A blueprint or template for creating objects. Defines the structure (data members) and behavior (methods) that objects of that class will have.
    ```csharp
    public class Circle
    {
        // Field (data member - usually private)
        private double radius;

        // Constructor (special method for creating objects)
        public Circle(double r)
        {
            // Use 'this' to refer to the instance field
            this.radius = r;
        }

        // Property (controlled access to data - public)
        public double Radius
        {
            get { return radius; }
            set { if (value >= 0) radius = value; } // Can add validation
        }

        // Method (behavior)
        public double CalculateArea()
        {
            return Math.PI * radius * radius;
        }

         // ToString method (override for meaningful representation)
         public override string ToString()
         {
            return $"Circle with radius {this.radius}";
         }
    }
    ```
* **Objects:** An instance of a class. Created using the `new` keyword followed by a call to the class constructor. Each object has its own copy of instance fields but shares the methods defined in the class.
    ```csharp
    // Create two Circle objects (instances)
    Circle c1 = new Circle(5.0);
    Circle c2 = new Circle(10.5);

    // Access members using the dot operator
    double area1 = c1.CalculateArea();
    c2.Radius = 7.0; // Use the property setter
    Console.WriteLine(c1); // Implicitly calls c1.ToString()
    ```
* **Encapsulation:** Bundling the data (fields) and the methods that operate on the data within a single unit (the class). It also involves controlling access to the internal state of an object, typically by making fields `private` and providing controlled access through `public` properties or methods. This protects the object's integrity.
* **Abstraction:** Hiding the complex implementation details and exposing only the essential features (methods, properties) of an object to the outside world. Users of a class interact with its public interface without needing to know how it works internally.
* **Complex Classes (Composition):** A class can contain fields that are references to objects of other classes. This models a "has-a" relationship.
    ```csharp
    public class Point
    {
        public double X { get; set; }
        public double Y { get; set; }
        public Point(double x, double y) { this.X = x; this.Y = y; }
        public override string ToString() => $"({X}, {Y})";
    }

    public class Line
    {
        // Line "has-a" starting point and an ending point
        private Point startPoint;
        private Point endPoint;

        public Line(Point p1, Point p2)
        {
            this.startPoint = p1; // Store references to Point objects
            this.endPoint = p2;
        }

        public double CalculateLength()
        {
            // Access properties of the contained Point objects
            double dx = endPoint.X - startPoint.X;
            double dy = endPoint.Y - startPoint.Y;
            return Math.Sqrt(dx * dx + dy * dy);
        }

        public override string ToString() => $"Line from {startPoint} to {endPoint}";
    }

    // Usage:
    Point pA = new Point(1, 1);
    Point pB = new Point(4, 5);
    Line lineAB = new Line(pA, pB); // Line object contains Point objects
    Console.WriteLine(lineAB);
    Console.WriteLine($"Length: {lineAB.CalculateLength()}");
    ```

