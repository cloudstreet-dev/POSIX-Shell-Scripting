# Chapter 4: Variables - Your Script's Memory Bank

*"Variables are like boxes. You put stuff in them, forget what you put in them, then spend hours debugging to figure out why your script is printing 'banana' instead of your username."*

Welcome to the chapter where your scripts learn to remember things! Variables are the Post-it notes of programming—little storage spaces where you can stash information for later use. Without variables, your scripts would be like Dory from Finding Nemo, forgetting everything the moment it happens.

## What Are Variables, Really?

In shell scripting, a variable is just a name that holds a value. It's like a labeled box where you can store text, numbers, file paths, or the meaning of life (spoiler: it's 42).

```sh
#!/bin/sh
name="Alice"
age=25
favorite_food="pizza"
meaning_of_life=42
```

Unlike your fancy programming languages with their types and declarations, shell variables are simple. Everything is a string. Yes, everything. Even numbers. The shell is like that friend who sees the world in black and white, except it only sees strings.

## Creating and Using Variables

### Assignment: The Basics
```sh
#!/bin/sh

# Good - No spaces around =
my_variable="Hello, World!"

# Bad - Spaces will ruin your day
my_variable = "Hello, World!"  # This tries to run a command called 'my_variable'

# Also bad
my_variable= "Hello, World!"   # This sets my_variable to empty and runs "Hello, World!" as a command
```

The shell is very particular about spaces. It's like that person who reorganizes your desk when you're not looking—everything must be just so.

### Accessing Variables: The $ Sign
The dollar sign is how you get your money back... I mean, your value back:

```sh
#!/bin/sh

name="Bob"
echo $name         # Prints: Bob
echo "$name"       # Prints: Bob (safer)
echo '$name'       # Prints: $name (literally)
echo "Hello, $name"  # Prints: Hello, Bob
echo Hello, $name    # Also prints: Hello, Bob (but risky if name contains spaces)
```

Think of `$` as the "retrieve" command. Without it, you're just talking about the box, not what's inside it.

## Variable Naming Rules

Not all names are created equal. The shell has opinions about what makes a good variable name:

### Legal Variable Names
```sh
#!/bin/sh
name="Valid"
_name="Also valid"
name2="Valid with numbers"
myVeryLongVariableName="Still valid but your coworkers hate you"
MY_CONSTANT="VALID AND SHOUTY"
```

### Illegal Variable Names
```sh
#!/bin/sh
2name="Invalid - can't start with a number"
my-name="Invalid - hyphens are not allowed"
my.name="Invalid - dots are not allowed"
my name="Invalid - spaces? Really?"
my@name="Invalid - special characters are banned"
```

Variable names must:
- Start with a letter or underscore
- Contain only letters, numbers, and underscores
- Not be a reserved word (like `if`, `then`, `for`)

It's like naming a baby—you have freedom, but society has rules.

## Variable Types (Just Kidding, Everything's a String)

```sh
#!/bin/sh

# It looks like a number
count=42

# But it's actually a string
echo "Count is $count"

# You can do math with it (the shell converts it)
new_count=$((count + 1))
echo "New count is $new_count"

# But watch out for this gotcha
count="42 beans"
# new_count=$((count + 1))  # This would error!
```

The shell treats everything as text until it needs to do math. It's like a liberal arts student who took one math class—capable, but not naturally inclined.

## Quoting: The Most Important Thing You'll Learn

Quoting in shell scripting is like punctuation in English—get it wrong, and the meaning completely changes.

### Double Quotes: The Partial Protector
Double quotes protect most special characters but still allow variable expansion:

```sh
#!/bin/sh

name="Alice"
file="my file.txt"  # Note the space

echo "Hello, $name"           # Variables are expanded
echo "Your file: $file"       # Spaces are preserved
echo "Cost: \$100"            # Escape the $ to print literally
echo "She said \"Hi\""        # Escape quotes inside quotes
```

### Single Quotes: The Literal Literalist
Single quotes make everything literal—no expansion, no interpretation, no fun:

```sh
#!/bin/sh

name="Bob"
echo 'Hello, $name'           # Prints: Hello, $name
echo 'That'"'"'s interesting' # The only way to include a single quote
```

### No Quotes: Living Dangerously
Without quotes, the shell does word splitting and glob expansion:

```sh
#!/bin/sh

files="*.txt"
echo $files     # Expands to all .txt files (glob expansion)
echo "$files"   # Prints: *.txt (literally)

text="one    two    three"
echo $text      # Prints: one two three (spaces collapsed)
echo "$text"    # Prints: one    two    three (spaces preserved)
```

**Golden Rule**: When in doubt, use double quotes around your variables. It's like wearing a helmet while biking—you might look overly cautious, but you'll keep your brain intact.

## Special Variables: The Shell's Built-in Intelligence

The shell provides special variables that hold information about the environment, the script, and the last command. They're like the dashboard indicators in your car:

### Positional Parameters
```sh
#!/bin/sh
# script.sh

echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "Third argument: $3"
echo "All arguments: $@"
echo "All arguments (as one string): $*"
echo "Number of arguments: $#"
```

Run it:
```sh
$ ./script.sh hello world "how are you"
Script name: ./script.sh
First argument: hello
Second argument: world
Third argument: how are you
All arguments: hello world how are you
All arguments (as one string): hello world how are you
Number of arguments: 3
```

### Exit Status: $?
The most important special variable you'll use:

```sh
#!/bin/sh

ls /exists
echo "Exit status: $?"  # Probably 0 (success)

ls /does-not-exist 2>/dev/null
echo "Exit status: $?"  # Probably 1 or 2 (failure)

# Use it for error checking
if [ $? -eq 0 ]; then
    echo "Last command succeeded"
else
    echo "Last command failed"
fi
```

### Process ID: $$
```sh
#!/bin/sh

echo "This script's process ID: $$"
echo "Creating temp file: /tmp/myscript.$$"
# This ensures unique temp files even if script runs multiple times
```

### Background Process ID: $!
```sh
#!/bin/sh

sleep 60 &
echo "Background process ID: $!"
# You can use this to check on or kill the background process later
```

## Environment Variables: The Global Citizens

Environment variables are like variables that got a passport—they can travel between processes:

```sh
#!/bin/sh

# Regular variable (local to this script)
my_var="local"

# Environment variable (available to child processes)
export MY_ENV_VAR="global"

# Common environment variables
echo "Home: $HOME"
echo "User: $USER"
echo "Path: $PATH"
echo "Shell: $SHELL"
echo "Current directory: $PWD"
echo "Previous directory: $OLDPWD"
echo "Hostname: $HOSTNAME"  # Not always available
```

### The PATH Variable: Where Commands Live
```sh
#!/bin/sh

# See your PATH
echo "$PATH"

# Add to PATH (temporarily)
PATH="$PATH:/my/custom/bin"
export PATH

# Now commands in /my/custom/bin can be found
```

## Parameter Expansion: Variable Superpowers

POSIX shells support powerful parameter expansion. It's like string manipulation with special symbols that look like comic book swearing:

### Default Values
```sh
#!/bin/sh

# Use default if variable is unset or empty
echo "${name:-Anonymous}"  # If name is unset/empty, use "Anonymous"

# Set default if variable is unset or empty
: ${config_file:="/etc/myapp.conf"}  # Sets config_file if not already set

# Error if unset
echo "${critical_var:?Error: critical_var must be set}"
```

### String Manipulation
```sh
#!/bin/sh

file="/path/to/document.txt"

# Remove shortest match from beginning
echo "${file#*/}"     # path/to/document.txt

# Remove longest match from beginning
echo "${file##*/}"    # document.txt (basename)

# Remove shortest match from end
echo "${file%.*}"     # /path/to/document

# Remove longest match from end
echo "${file%%/*}"    # (empty - removes everything)

# Length of variable
echo "${#file}"       # 22 (number of characters)
```

### Real-World Example: File Processing
```sh
#!/bin/sh

process_file() {
    filepath="$1"

    # Extract components
    dir="${filepath%/*}"        # Directory
    filename="${filepath##*/}"  # Filename with extension
    name="${filename%.*}"        # Filename without extension
    ext="${filename##*.}"        # Extension

    echo "Directory: $dir"
    echo "Filename: $filename"
    echo "Name: $name"
    echo "Extension: $ext"

    # Create backup name
    backup="${dir}/${name}_backup.${ext}"
    echo "Backup would be: $backup"
}

process_file "/home/user/documents/report.pdf"
```

## Variable Scope: What Happens in Functions...

Variables in shell scripts are global by default. It's like having a house with no doors—everything is accessible from everywhere:

```sh
#!/bin/sh

global_var="I'm everywhere!"

my_function() {
    global_var="Changed in function"
    local_var="I'm also global (surprise!)"
}

echo "Before: $global_var"
my_function
echo "After: $global_var"
echo "Local var: $local_var"  # This works! (It shouldn't, but it does)
```

Note: POSIX doesn't specify `local` keyword, though many shells support it. For true POSIX compliance, use subshells or be careful with naming.

## Common Variable Patterns

### Configuration with Defaults
```sh
#!/bin/sh
# config_example.sh

# Set defaults
LOG_LEVEL="${LOG_LEVEL:-INFO}"
MAX_RETRIES="${MAX_RETRIES:-3}"
TIMEOUT="${TIMEOUT:-30}"
CONFIG_FILE="${CONFIG_FILE:-$HOME/.myapp/config}"

echo "Configuration:"
echo "  Log Level: $LOG_LEVEL"
echo "  Max Retries: $MAX_RETRIES"
echo "  Timeout: $TIMEOUT seconds"
echo "  Config File: $CONFIG_FILE"
```

### Building Paths Safely
```sh
#!/bin/sh

# Safe path building
user_home="$HOME"
app_dir="${user_home}/.myapp"
config_file="${app_dir}/config"
cache_dir="${app_dir}/cache"
log_file="${app_dir}/app.log"

# Create directories if they don't exist
mkdir -p "$app_dir" "$cache_dir"

echo "Application paths configured:"
echo "  Config: $config_file"
echo "  Cache: $cache_dir"
echo "  Logs: $log_file"
```

### Accumulating Results
```sh
#!/bin/sh

# Building a list
results=""
for file in *.txt; do
    if [ -f "$file" ]; then
        results="${results}${results:+,}$file"  # Add comma if results not empty
    fi
done

echo "Text files: $results"
```

## Variable Gotchas and How to Avoid Them

### The Space Problem
```sh
#!/bin/sh

# Wrong
file = "test.txt"  # Tries to run 'file' command

# Right
file="test.txt"

# Wrong
if[$var="yes"]; then  # Missing spaces

# Right
if [ "$var" = "yes" ]; then
```

### The Unquoted Variable Disaster
```sh
#!/bin/sh

file="my file.txt"  # Contains space

# Wrong
rm $file  # Tries to remove "my" and "file.txt" separately

# Right
rm "$file"  # Removes "my file.txt"
```

### The Empty Variable Problem
```sh
#!/bin/sh

# Dangerous
if [ $maybe_empty = "test" ]; then  # Syntax error if maybe_empty is empty

# Safe
if [ "$maybe_empty" = "test" ]; then  # Works even if empty
```

### The Arithmetic Confusion
```sh
#!/bin/sh

x=1
x=$x+1      # x is now "1+1" (string)
x=$((x+1))  # x is now 2 (arithmetic)

# For arithmetic, use $((...))
count=5
count=$((count + 1))
result=$((count * 2))
```

## Advanced Variable Techniques

### Read-Only Variables
```sh
#!/bin/sh

readonly CONSTANT="Can't change me"
CONSTANT="Try to change"  # This will error

readonly PI=3.14159
readonly -p  # List all readonly variables
```

### Arrays (Not POSIX, but Worth Knowing)
Pure POSIX doesn't have arrays, but you can simulate them:

```sh
#!/bin/sh

# Simulating an array with a delimited string
items="apple|banana|cherry"

# Iterate over "array"
IFS='|'
for item in $items; do
    echo "Fruit: $item"
done
```

### Dynamic Variable Names (Eval with Caution)
```sh
#!/bin/sh

# Creating variable names dynamically
prefix="user"
suffix="name"
var_name="${prefix}_${suffix}"

# Setting a dynamic variable (dangerous with eval!)
eval "${var_name}='Alice'"
eval "echo \$${var_name}"  # Prints: Alice
```

## Debugging Variables

When things go wrong (and they will), here's how to investigate:

```sh
#!/bin/sh

# Debug mode - print all variables
set | grep -v '^_'  # Show all variables (excluding internal ones)

# Show specific variable with type info
echo "Variable 'name' = '$name'"
echo "Length: ${#name}"
echo "Type: $([ -z "$name" ] && echo "empty" || echo "set")"

# Trace variable usage
set -x  # Enable trace mode
name="Alice"
echo "Hello, $name"
set +x  # Disable trace mode
```

## Real-World Script: Configuration Manager

Let's put it all together with a practical script:

```sh
#!/bin/sh
# config_manager.sh - Manage application configuration

# Default configuration
DEFAULT_CONFIG_FILE="$HOME/.config/myapp/settings.conf"
DEFAULT_LOG_LEVEL="INFO"
DEFAULT_MAX_CONNECTIONS="100"
DEFAULT_TIMEOUT="30"

# Override with environment variables
CONFIG_FILE="${MYAPP_CONFIG:-$DEFAULT_CONFIG_FILE}"
LOG_LEVEL="${MYAPP_LOG_LEVEL:-$DEFAULT_LOG_LEVEL}"
MAX_CONNECTIONS="${MYAPP_MAX_CONNECTIONS:-$DEFAULT_MAX_CONNECTIONS}"
TIMEOUT="${MYAPP_TIMEOUT:-$DEFAULT_TIMEOUT}"

# Function to save configuration
save_config() {
    config_dir="${CONFIG_FILE%/*}"
    mkdir -p "$config_dir"

    cat > "$CONFIG_FILE" << EOF
# MyApp Configuration
# Generated on $(date)

LOG_LEVEL="$LOG_LEVEL"
MAX_CONNECTIONS="$MAX_CONNECTIONS"
TIMEOUT="$TIMEOUT"
EOF

    echo "Configuration saved to $CONFIG_FILE"
}

# Function to load configuration
load_config() {
    if [ -f "$CONFIG_FILE" ]; then
        . "$CONFIG_FILE"
        echo "Configuration loaded from $CONFIG_FILE"
    else
        echo "No configuration file found, using defaults"
    fi
}

# Function to display configuration
show_config() {
    echo "Current Configuration:"
    echo "  Config File: $CONFIG_FILE"
    echo "  Log Level: $LOG_LEVEL"
    echo "  Max Connections: $MAX_CONNECTIONS"
    echo "  Timeout: ${TIMEOUT}s"
}

# Main logic
case "${1:-show}" in
    save)
        save_config
        ;;
    load)
        load_config
        show_config
        ;;
    show)
        show_config
        ;;
    *)
        echo "Usage: $0 {save|load|show}"
        exit 1
        ;;
esac
```

## Chapter Summary

Variables are the memory of your scripts. They store information, pass it around, and make your scripts dynamic and flexible. Remember:

- **Everything is a string** until the shell needs it to be something else
- **Quote your variables** to avoid word splitting and glob expansion
- **Use meaningful names** because future you will thank present you
- **Special variables** (`$?`, `$#`, `$@`, etc.) are your friends
- **Parameter expansion** is powerful but looks like cartoon cursing
- **Environment variables** are global citizens with passports

Variables are like ingredients in cooking—get them wrong, and your script tastes terrible. Get them right, and you're a chef.

## Exercises

1. **Variable Inspector**: Write a script that takes a variable name as an argument and reports everything about it (value, length, whether it's set, whether it's readonly).

2. **Path Analyzer**: Create a script that breaks down the PATH variable and checks which directories actually exist.

3. **Backup Namer**: Write a script that takes a filename and creates a backup name with timestamp (e.g., `file.txt` becomes `file_20240315_143022.txt`).

4. **Environment Dumper**: Create a script that saves all current environment variables to a file and can restore them later.

5. **Quote Tester**: Write a script that demonstrates the difference between single quotes, double quotes, and no quotes with various special characters.

---

*"Variables are like teenagers—they seem simple until you realize they have their own rules, they're sensitive to their environment, and if you don't handle them carefully, they'll cause unexpected problems."*