# Pre-mid-practice
Foundational C++ programming practice exercises covering input/output, type casting, string handling, conditional logic, switch-case statements, and loops.

# C++ Pre-Mid Lab Practice

A collection of foundational C++ programming exercises covering basic syntax, standard input/output, type casting, string manipulation, conditional branching, and loops, written in Microsoft Visual Studio.

## Exercises Included (`pre mid lab practice.cpp`)
1. **ASCII Character Converter:** Uses `cin.get()` and `static_cast<int>()` to read a single character or symbol and display its integer ASCII value.
2. **Type Casting & Division:** Demonstrates explicit `static_cast<double>()` conversion to calculate accurate average reading rates (`books / months`).
3. **String Input & Length Calculation:** Practices multi-word input using `getline(cin, ...)` and calculates string character lengths with `.length()`.
4. **Multi-Type Stream Input:** Reads integers, floating-point decimals, and characters sequentially using `cin`.
5. **Switch-Case & Fall-Through Logic:**
   * Case-insensitive character menu (`A/a`, `B/b`, `C/c`) using grouped `case` labels.
   * TV model feature selector (`100`, `200`, `300`) combining `while`-loop input validation with intentional `switch` fall-through behavior.
6. **Loops & Tabular Output:**
   * Basic `while` loop counter iteration.
   * Formatted `for` loop table calculating and aligning numbers and their squares (`1` to `n`).
7. **Variables & Data Types Demo:** Declares and displays `int`, `float`, and `char` variables.

## Tech Stack
* **Language:** C++
* **Headers Used:** `<iostream>`, `<string>`, `<iomanip>`, `<cmath>`, `<cstdlib>`
* **IDE:** Microsoft Visual Studio

## How to Run
1. Open `pre mid lab practice.cpp` in Visual Studio (or any C++ compiler).
2. Uncomment the exercise block you want to run along with its `#include` headers and `int main()` wrapper.
3. Build and run the program (`Ctrl + F5` in Visual Studio).
```[cite: 5]

*(Note: The very last commented block at the bottom of `pre mid lab practice.cpp` uses pseudocode-style syntax like `for (counter 1 to 10; ... next counter)` and `cin >> input; number;`—if you uncomment it later, update it to standard C++ `for (counter = 1; counter <= 10; counter++)` and `cin >> number;` so it compiles cleanly[cite: 5].)*
