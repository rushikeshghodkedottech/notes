# Shell Scripting

A comprehensive guide to shell scripting fundamentals, covering variables, arguments, input handling, conditionals, loops, and functions.

## Table of Contents

- [Shell Script Variables](#shell-script-variables)
- [Arguments in Shell Scripts](#arguments-in-shell-scripts)
- [Input in Shell Scripts](#input-in-shell-scripts)
- [Conditionals in Shell Scripts](#conditionals-in-shell-scripts)
- [Loops in Shell Scripts](#loops-in-shell-scripts)
- [Functions in Shell Scripts](#functions-in-shell-scripts)
- [Important Concepts and Advanced Features](#important-concepts-and-advanced-features)
- [Summary](#summary)

## Shell Script Variables

### Definition

A variable in a shell script is used to store data such as strings, numbers, or other values that can be referenced and manipulated throughout the script.

### Key Points

- **Assignment**: Variables are assigned values without using the `$` symbol
- **Accessing Values**: The `$` symbol is used when accessing the value of a variable
- **No spaces** around the `=` operator during assignment
- Variables are case-sensitive
- `-x` with shebang used to print commands and their arguments as they execute
- `-v` with shebang used to print the script lines as they read

### Examples

```bash
# Basic variable assignment
var="Hello World"
echo $var                    # Output: Hello World

# Numeric variables
age=25
echo "Age is: $age"         # Output: Age is: 25

# Using variables in expressions
name="John"
greeting="Hello, $name!"
echo $greeting              # Output: Hello, John!
```

### Best Practices

- Use meaningful variable names
- Quote variables when they might contain spaces: `"$var"`
- Use `${var}` for complex variable expansions

## Arguments in Shell Scripts

### Definition

Arguments are inputs passed to the script when running it from the command line, allowing scripts to be flexible and reusable.

### Positional Parameters

- `$1`, `$2`, `$3`, ... : The first, second, third arguments passed to the script
- `$#` : Total number of arguments passed
- `$@` or `$*` : All arguments as a single string
- `$0` : Name of the script itself

### Examples

```bash
# Script: [example.sh](http://example.sh)
echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "Total arguments: $#"
echo "All arguments: $@"

# Running: ./[example.sh](http://example.sh) apple banana cherry
# Output:
# Script name: ./[example.sh](http://example.sh)
# First argument: apple
# Second argument: banana
# Total arguments: 3
# All arguments: apple banana cherry
```

### Argument Validation

```bash
# Check if required arguments are provided
if [ $# -ne 2 ]; then
    echo "Usage: $0 <arg1> <arg2>"
    exit 1
fi

start=$1
end=$2
```

## Input in Shell Scripts

### read Command

Used to take user input interactively during script execution.

### Syntax Options

- `read variable_name` : Basic input
- `read -p "prompt" variable_name` : Input with prompt
- `read -s variable_name` : Silent input (for passwords)

### Examples

```bash
# Basic input
read name
echo "Hello, $name!"

# Input with prompt
read -p "Enter your name: " name
echo "Hello, $name!"

# Multiple inputs
read -p "Enter first name: " first
read -p "Enter last name: " last
echo "Full name: $first $last"

# Silent input for passwords
read -s -p "Enter password: " password
echo -e "\nPassword entered successfully"
```

## Conditionals in Shell Scripts

### If-Else Statements

Used to perform actions based on certain conditions.

### Basic Syntax

```bash
if [ condition ]; then
    # action if true
else
    # action if false
fi
```

### Extended Syntax

```bash
if [ condition1 ]; then
    # action if condition1 is true
elif [ condition2 ]; then
    # action if condition2 is true
else
    # action if all conditions are false
fi
```

### Comparison Operators

- **Numeric**: `-eq` (equal), `-ne` (not equal), `-lt` (less than), `-le` (less than or equal), `-gt` (greater than), `-ge` (greater than or equal)
- **String**: `=` (equal), `!=` (not equal), `-z` (empty), `-n` (not empty)
- **File**: `-f` (file exists), `-d` (directory exists), `-r` (readable), `-w` (writable), `-x` (executable)

### Logical Operators

- `&&` : AND operator
- `||` : OR operator
- `!` : NOT operator

### Examples

```bash
# Numeric comparison
age=20
if [ $age -ge 18 ]; then
    echo "Eligible for driving license"
else
    echo "Not eligible"
fi

# String comparison
name="Alice"
if [ "$name" = "Alice" ]; then
    echo "Hello Alice!"
fi

# File existence check
if [ -f "/etc/passwd" ]; then
    echo "Password file exists"
fi

# Multiple conditions
if [ $age -ge 18 ] && [ $age -le 65 ]; then
    echo "Working age"
fi
```

### Modern Conditional Testing

```bash
# Using [[ ]] for enhanced conditionals
if [[ $name == "Alice" || $name == "Bob" ]]; then
    echo "Welcome, $name!"
fi

# Using (( )) for arithmetic conditions
if (( age >= 18 )); then
    echo "Adult"
fi
```

## Loops in Shell Scripts

### For Loop

Used for iterating over a range or list of items.

### Basic Syntax

```bash
for variable in range; do
    # code to execute
done
```

### Examples

```bash
# Range iteration
for i in {1..5}; do
    echo "Number $i"
done

# List iteration
for fruit in apple banana cherry; do
    echo "I like $fruit"
done

# File iteration
for file in *.txt; do
    echo "Processing $file"
done

# C-style for loop
for ((i = 1; i <= 5; i++)); do
    echo "Count: $i"
done
```

### While Loop

Used for repeating an action while a condition is true.

### Syntax

```bash
while [ condition ]; do
    # code to execute
done
```

### Examples

```bash
# Basic while loop
num=1
while [ $num -le 5 ]; do
    echo $num
    num=$((num + 1))
done

# Reading file line by line
while read line; do
    echo "Line: $line"
done < file.txt

# Infinite loop with break
while true; do
    read -p "Enter 'quit' to exit: " input
    if [ "$input" = "quit" ]; then
        break
    fi
done
```

### Until Loop

Executes until a condition becomes true.

```bash
counter=1
until [ $counter -gt 5 ]; do
    echo "Counter: $counter"
    counter=$((counter + 1))
done
```

## Functions in Shell Scripts

### Definition

A function is a block of reusable code that performs a specific task, making scripts more modular and maintainable.

### Basic Syntax

```bash
function_name() {
    # code to execute
}
```

### Alternative Syntax

```bash
function function_name {
    # code to execute
}
```

### Examples

```bash
# Simple function
greet() {
    echo "Hello, $1!"
}
greet "Alice"               # Output: Hello, Alice!

# Function with multiple parameters
calculate_sum() {
    local num1=$1
    local num2=$2
    local sum=$((num1 + num2))
    echo $sum
}
result=$(calculate_sum 10 20)
echo "Sum: $result"         # Output: Sum: 30

# Function with return value
is_even() {
    local number=$1
    if (( number % 2 == 0 )); then
        return 0    # true
    else
        return 1    # false
    fi
}

if is_even 4; then
    echo "4 is even"
fi
```

### Function Best Practices

- Use `local` variables to avoid conflicts
- Return meaningful exit codes
- Document function parameters

## Important Concepts and Advanced Features

### Variable Assignment from Arguments

```bash
# Assigning command-line arguments to variables
start=$1
end=$2

# With validation
if [ $# -ne 2 ]; then
    echo "Usage: $0 <start> <end>"
    exit 1
fi
```

### Arithmetic Operations

```bash
# Using (( )) for arithmetic evaluations
num=5
(( num = num + 1 ))         # num is now 6
(( result = num * 2 ))      # result is 12

# Alternative arithmetic syntax
num=$((num + 1))
result=$((num * 2))
```

### Modulus Operations for Even/Odd Checks

```bash
# Check if number is even
if (( num % 2 == 0 )); then
    echo "$num is even"
else
    echo "$num is odd"
fi
```

### File and Directory Operations with Loops

```bash
# Create directories in a range
create_directories() {
    local prefix=$1
    local start=$2
    local end=$3
    
    for ((i = start; i <= end; i++)); do
        mkdir "$prefix$i"
        echo "Created directory: $prefix$i"
    done
}

# Usage: create_directories "folder" 1 5
```

### Advanced Conditional Testing

```bash
# Using [[ ]] for enhanced pattern matching
if [[ $filename == *.txt ]]; then
    echo "Text file detected"
fi

# Using (( )) for arithmetic comparisons
if (( score >= 90 )); then
    echo "Grade: A"
elif (( score >= 80 )); then
    echo "Grade: B"
fi
```

### Error Handling Best Practices

```bash
# Check argument count
if [ $# -ne 3 ]; then
    echo "Error: Exactly 3 arguments required"
    echo "Usage: $0 <arg1> <arg2> <arg3>"
    exit 1
fi

# Check file existence before processing
if [ ! -f "$filename" ]; then
    echo "Error: File '$filename' not found"
    exit 1
fi

# Set error handling options
set -e  # Exit on any error
set -u  # Exit on undefined variable
```

### Practical Example: Complete Script

```bash
#!/bin/bash

# Function to create numbered directories
create_numbered_dirs() {
    local prefix=$1
    local start=$2
    local end=$3
    
    # Validate arguments
    if [ $# -ne 3 ]; then
        echo "Usage: create_numbered_dirs <prefix> <start> <end>"
        return 1
    fi
    
    # Create directories
    for ((i = start; i <= end; i++)); do
        if mkdir "$prefix$i" 2>/dev/null; then
            echo "Created: $prefix$i"
        else
            echo "Failed to create: $prefix$i"
        fi
    done
}

# Main script execution
if [ $# -eq 0 ]; then
    echo "This script demonstrates shell scripting concepts"
    read -p "Enter directory prefix: " prefix
    read -p "Enter start number: " start
    read -p "Enter end number: " end
    create_numbered_dirs "$prefix" "$start" "$end"
else
    create_numbered_dirs "$1" "$2" "$3"
fi
```

## Summary

### Key Concepts

1. **Variables**: Store data without `$`, access with `$`
2. **Arguments**: Use `$1`, `$2`, etc. for command-line inputs
3. **Input**: Use `read` command for user interaction
4. **Conditionals**: Use `[ ]`, `[[ ]]`, or `(( ))` for different types of tests
5. **Loops**: `for`, `while`, and `until` for repetitive tasks
6. **Functions**: Create reusable code blocks with parameters
7. **Error Handling**: Always validate inputs and handle edge cases
8. **Arithmetic**: Use `(( ))` for mathematical operations

## Contributing

Feel free to contribute to this guide by:

- Adding more examples
- Improving explanations
- Fixing any errors
- Suggesting new topics

## License

This guide is available under the MIT License.

---

**Happy scripting!** 🚀
