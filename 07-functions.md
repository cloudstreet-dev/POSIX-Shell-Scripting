# Chapter 7: Functions - Don't Repeat Yourself

*"Copy-paste is not a design pattern."* - Every senior developer ever

Welcome to the chapter that will save you from the copy-paste plague! Functions are like recipes in a cookbook—write them once, use them whenever you're hungry for that particular solution. They're the building blocks of maintainable scripts, the cure for spaghetti code, and the reason you'll still understand your script six months from now.

## What Are Functions?

Functions are reusable chunks of code that you can call by name. They're like mini-scripts within your script, except they're faster, share variables (sometimes too much), and can't be executed independently (they're not that kind of independent).

```sh
#!/bin/sh

# Define a function
greet() {
    echo "Hello, World!"
}

# Call the function
greet
greet  # You can call it multiple times
greet  # See? Reusable!
```

## Function Syntax: Two Ways to Define

POSIX gives you two ways to define functions, because choices are good (or confusing, depending on your perspective):

```sh
#!/bin/sh

# Method 1: POSIX style (recommended)
my_function() {
    echo "I'm a POSIX function"
}

# Method 2: Bourne style (also POSIX)
function another_function {
    echo "I'm also valid, but less portable"
}

# Just kidding! Method 2 is NOT POSIX!
# Only use method 1 for portability:
proper_function() {
    echo "This is the way"
}
```

## Function Arguments: The Parameter Parade

Functions receive arguments just like scripts do, through positional parameters:

```sh
#!/bin/sh

greet_person() {
    echo "Hello, $1!"
    echo "You are $2 years old"
    echo "You live in $3"
}

# Call with arguments
greet_person "Alice" 30 "New York"

# Functions have their own parameter set
show_params() {
    echo "Function name: $0"  # Still the script name!
    echo "First param: $1"
    echo "Second param: $2"
    echo "All params: $@"
    echo "Param count: $#"
}

show_params "one" "two" "three"
```

## Return Values: The Exit Status

Functions don't return values like in other languages. They return exit statuses (0-255). It's like asking someone how they're doing and only getting "good" or "bad" as answers:

```sh
#!/bin/sh

is_even() {
    number=$1
    if [ $((number % 2)) -eq 0 ]; then
        return 0  # Success = true
    else
        return 1  # Failure = false
    fi
}

# Use the return value
if is_even 4; then
    echo "4 is even"
fi

# Check return value explicitly
is_even 5
result=$?
if [ $result -ne 0 ]; then
    echo "5 is not even"
fi
```

## Getting Data Out of Functions

Since functions can only return exit codes, how do you get actual data out? Three ways:

### Method 1: Echo and Command Substitution
```sh
#!/bin/sh

get_user_home() {
    username=$1
    echo "/home/$username"  # Output to stdout
}

# Capture the output
home=$(get_user_home "alice")
echo "Alice's home is: $home"
```

### Method 2: Global Variables (Living Dangerously)
```sh
#!/bin/sh

RESULT=""  # Global variable

calculate_sum() {
    RESULT=$(($1 + $2))  # Modify global
}

calculate_sum 5 3
echo "Sum is: $RESULT"
```

### Method 3: Eval (Living VERY Dangerously)
```sh
#!/bin/sh

set_multiple_vars() {
    echo "VAR1='value1' VAR2='value2'"
}

eval $(set_multiple_vars)
echo "$VAR1 and $VAR2"
```

## Variable Scope: The Global Problem

In POSIX shell, all variables are global by default. It's like living in a house with no doors—privacy is an illusion:

```sh
#!/bin/sh

outer_var="I'm outside"

my_function() {
    outer_var="I changed it!"  # Modifies global
    inner_var="I'm inside"     # Also global!
}

echo "Before: $outer_var"
my_function
echo "After: $outer_var"
echo "Inner: $inner_var"  # This works!
```

### The Local Keyword (Not POSIX!)
Many shells support `local`, but it's not POSIX:

```sh
#!/bin/sh

# This works in bash/dash but NOT guaranteed in POSIX
my_function() {
    local safe_var="I'm local"  # Not POSIX!
}

# POSIX workaround: Use subshells
safe_function() {
    (
        # Variables here don't affect outside
        temp_var="I'm isolated"
        echo "$temp_var"
    )
}
```

## Function Libraries: Reuse Across Scripts

Create a library of useful functions:

```sh
#!/bin/sh
# lib/utils.sh - Utility function library

# Check if command exists
command_exists() {
    command -v "$1" >/dev/null 2>&1
}

# Log with timestamp
log_message() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1"
}

# Die with error message
die() {
    echo "ERROR: $1" >&2
    exit "${2:-1}"
}

# Create directory if doesn't exist
ensure_dir() {
    [ -d "$1" ] || mkdir -p "$1"
}

# Backup a file
backup_file() {
    [ -f "$1" ] && cp "$1" "$1.$(date +%Y%m%d_%H%M%S).bak"
}
```

Use the library in your scripts:

```sh
#!/bin/sh

# Source the library
. ./lib/utils.sh

# Now use the functions
log_message "Script starting"

if ! command_exists "git"; then
    die "Git is required but not installed"
fi

ensure_dir "/tmp/myapp"
backup_file "/etc/important.conf"

log_message "Script completed"
```

## Recursive Functions: Functions Calling Themselves

Yes, shell functions can be recursive. Should they be? That's between you and your stack limit:

```sh
#!/bin/sh

# Factorial calculator
factorial() {
    n=$1
    if [ "$n" -le 1 ]; then
        echo 1
    else
        prev=$(factorial $((n - 1)))
        echo $((n * prev))
    fi
}

echo "5! = $(factorial 5)"

# Directory tree printer
print_tree() {
    dir="${1:-.}"
    indent="${2:-}"

    for item in "$dir"/*; do
        [ -e "$item" ] || continue
        basename "$item" | sed "s/^/$indent/"

        if [ -d "$item" ]; then
            print_tree "$item" "$indent  "
        fi
    done
}

print_tree /etc 2>/dev/null | head -20
```

## Function Best Practices

### Naming Conventions
```sh
#!/bin/sh

# Good: Descriptive, uses underscores
validate_email() {
    # Implementation
}

# Bad: Too short, unclear
ve() {
    # What does this do?
}

# Good: Action_object pattern
create_backup() {
    # Clear intent
}

# Good: Prefix for libraries
lib_parse_json() {
    # Namespaced function
}
```

### Parameter Validation
```sh
#!/bin/sh

safe_divide() {
    # Validate parameter count
    if [ $# -ne 2 ]; then
        echo "Usage: safe_divide numerator denominator" >&2
        return 1
    fi

    numerator=$1
    denominator=$2

    # Validate parameters are numbers
    case "$numerator" in
        ''|*[!0-9]*) echo "Error: Invalid numerator" >&2; return 1 ;;
    esac

    case "$denominator" in
        ''|*[!0-9]*) echo "Error: Invalid denominator" >&2; return 1 ;;
    esac

    # Check for division by zero
    if [ "$denominator" -eq 0 ]; then
        echo "Error: Division by zero" >&2
        return 1
    fi

    echo $((numerator / denominator))
}
```

### Documentation
```sh
#!/bin/sh

# Function: process_file
# Description: Processes a single file according to rules
# Parameters:
#   $1 - File path (required)
#   $2 - Processing mode (optional, default: "normal")
# Returns:
#   0 - Success
#   1 - File not found
#   2 - Processing error
# Example:
#   process_file "/path/to/file.txt" "verbose"
process_file() {
    file="$1"
    mode="${2:-normal}"

    [ -f "$file" ] || return 1

    # Processing logic here
    return 0
}
```

## Common Function Patterns

### The Validator Pattern
```sh
#!/bin/sh

validate_ip() {
    ip="$1"
    IFS='.'
    set -- $ip
    [ $# -eq 4 ] || return 1

    for octet; do
        case "$octet" in
            ''|*[!0-9]*) return 1 ;;
            *) [ "$octet" -le 255 ] || return 1 ;;
        esac
    done
    return 0
}

# Usage
if validate_ip "192.168.1.1"; then
    echo "Valid IP"
fi
```

### The Wrapper Pattern
```sh
#!/bin/sh

# Wrap dangerous commands
safe_rm() {
    # Add confirmation for important files
    for file; do
        case "$file" in
            /*|~/*|*/..)
                printf "Really delete %s? [y/N] " "$file"
                read answer
                case "$answer" in
                    [Yy]*) rm "$file" ;;
                    *) echo "Skipped $file" ;;
                esac
                ;;
            *)
                rm "$file"
                ;;
        esac
    done
}
```

### The Builder Pattern
```sh
#!/bin/sh

# Build complex strings
build_sql_query() {
    table="$1"
    conditions="$2"

    query="SELECT * FROM $table"
    [ -n "$conditions" ] && query="$query WHERE $conditions"

    echo "$query"
}

# Usage
query=$(build_sql_query "users" "age > 18")
```

## Advanced Function Techniques

### Functions with Options
```sh
#!/bin/sh

advanced_grep() {
    # Parse options
    case_insensitive=0
    recursive=0
    pattern=""

    while [ $# -gt 0 ]; do
        case "$1" in
            -i) case_insensitive=1; shift ;;
            -r) recursive=1; shift ;;
            --) shift; break ;;
            -*) echo "Unknown option: $1" >&2; return 1 ;;
            *) pattern="$1"; shift; break ;;
        esac
    done

    # Build grep command
    grep_cmd="grep"
    [ $case_insensitive -eq 1 ] && grep_cmd="$grep_cmd -i"
    [ $recursive -eq 1 ] && grep_cmd="$grep_cmd -r"

    $grep_cmd "$pattern" "$@"
}

# Usage
advanced_grep -i -r "TODO" *.sh
```

### Function Composition
```sh
#!/bin/sh

# Small, composable functions
trim() {
    echo "$1" | sed 's/^[[:space:]]*//;s/[[:space:]]*$//'
}

lowercase() {
    echo "$1" | tr '[:upper:]' '[:lower:]'
}

sanitize_input() {
    input=$(trim "$1")
    input=$(lowercase "$input")
    echo "$input"
}

# Usage
clean=$(sanitize_input "  HELLO WORLD  ")
echo "[$clean]"  # [hello world]
```

### Callback Functions
```sh
#!/bin/sh

# Process array with callback
foreach() {
    callback="$1"
    shift

    for item; do
        $callback "$item"
    done
}

# Define callbacks
print_uppercase() {
    echo "$1" | tr '[:lower:]' '[:upper:]'
}

print_length() {
    echo "$1: ${#1} characters"
}

# Usage
foreach print_uppercase "hello" "world"
foreach print_length "hello" "world"
```

## Real-World Function Library

Here's a comprehensive function library for real work:

```sh
#!/bin/sh
# stdlib.sh - Standard library of useful functions

############################################
# System Functions
############################################

# Check if running as root
is_root() {
    [ "$(id -u)" -eq 0 ]
}

# Get OS type
get_os() {
    case "$(uname -s)" in
        Linux*)  echo "linux" ;;
        Darwin*) echo "macos" ;;
        CYGWIN*) echo "cygwin" ;;
        MINGW*)  echo "mingw" ;;
        *)       echo "unknown" ;;
    esac
}

# Check if command exists
has_command() {
    command -v "$1" >/dev/null 2>&1
}

############################################
# String Functions
############################################

# Trim whitespace
trim() {
    echo "$1" | sed 's/^[[:space:]]*//;s/[[:space:]]*$//'
}

# String contains substring
contains() {
    case "$1" in
        *"$2"*) return 0 ;;
        *) return 1 ;;
    esac
}

# String starts with
starts_with() {
    case "$1" in
        "$2"*) return 0 ;;
        *) return 1 ;;
    esac
}

# String ends with
ends_with() {
    case "$1" in
        *"$2") return 0 ;;
        *) return 1 ;;
    esac
}

# Replace string
replace() {
    string="$1"
    search="$2"
    replace="$3"
    echo "${string//$search/$replace}"  # Not POSIX!
    # POSIX version:
    # echo "$string" | sed "s/$search/$replace/g"
}

############################################
# File Functions
############################################

# Get file extension
get_extension() {
    filename="$1"
    echo "${filename##*.}"
}

# Get filename without extension
get_basename() {
    filename="$1"
    echo "${filename%.*}"
}

# Get file size in bytes
get_filesize() {
    if [ -f "$1" ]; then
        wc -c < "$1"
    else
        echo 0
    fi
}

# Create temp file
make_temp() {
    mktemp "${1:-/tmp/tmp.XXXXXX}"
}

# Safe file backup
backup_file() {
    source="$1"
    [ -f "$source" ] || return 1

    backup="${source}.$(date +%Y%m%d_%H%M%S).bak"
    cp -p "$source" "$backup" && echo "$backup"
}

############################################
# Network Functions
############################################

# Check if host is reachable
is_reachable() {
    ping -c 1 -W 2 "$1" >/dev/null 2>&1
}

# Get IP address
get_ip() {
    # Try multiple methods
    if has_command ip; then
        ip route get 1 | awk '{print $NF;exit}'
    elif has_command ifconfig; then
        ifconfig | grep -Eo 'inet (addr:)?([0-9]*\.){3}[0-9]*' |
            grep -Eo '([0-9]*\.){3}[0-9]*' | grep -v '127.0.0.1' | head -1
    else
        hostname -I 2>/dev/null | awk '{print $1}'
    fi
}

# Download file
download() {
    url="$1"
    output="${2:-$(basename "$url")}"

    if has_command curl; then
        curl -L -o "$output" "$url"
    elif has_command wget; then
        wget -O "$output" "$url"
    else
        echo "No download tool available" >&2
        return 1
    fi
}

############################################
# Logging Functions
############################################

LOG_LEVEL="${LOG_LEVEL:-INFO}"

log_debug() {
    [ "$LOG_LEVEL" = "DEBUG" ] && echo "[DEBUG] $1" >&2
}

log_info() {
    case "$LOG_LEVEL" in
        DEBUG|INFO) echo "[INFO] $1" >&2 ;;
    esac
}

log_warn() {
    case "$LOG_LEVEL" in
        DEBUG|INFO|WARN) echo "[WARN] $1" >&2 ;;
    esac
}

log_error() {
    echo "[ERROR] $1" >&2
}

############################################
# UI Functions
############################################

# Colored output (if terminal supports it)
print_color() {
    color="$1"
    text="$2"

    if [ -t 1 ]; then
        case "$color" in
            red)    printf '\033[31m%s\033[0m\n' "$text" ;;
            green)  printf '\033[32m%s\033[0m\n' "$text" ;;
            yellow) printf '\033[33m%s\033[0m\n' "$text" ;;
            blue)   printf '\033[34m%s\033[0m\n' "$text" ;;
            *)      echo "$text" ;;
        esac
    else
        echo "$text"
    fi
}

# Progress bar
show_progress() {
    current="$1"
    total="$2"
    width=50

    percent=$((current * 100 / total))
    filled=$((current * width / total))

    printf "\r["
    printf "%${filled}s" | tr ' ' '#'
    printf "%$((width - filled))s" | tr ' ' '-'
    printf "] %d%%" "$percent"

    [ "$current" -eq "$total" ] && echo
}

# Ask yes/no question
confirm() {
    prompt="${1:-Continue?}"

    printf "%s [y/N] " "$prompt"
    read answer

    case "$answer" in
        [Yy]|[Yy][Ee][Ss]) return 0 ;;
        *) return 1 ;;
    esac
}

# Select from menu
select_option() {
    prompt="$1"
    shift

    echo "$prompt"
    i=1
    for option; do
        echo "  $i) $option"
        i=$((i + 1))
    done

    printf "Choice: "
    read choice

    echo "$choice"
}
```

## Function Debugging

```sh
#!/bin/sh

# Debug function calls
debug_function() {
    set -x  # Enable trace
    my_function "$@"
    set +x  # Disable trace
}

# Function with debug output
verbose_function() {
    [ "${DEBUG:-0}" -eq 1 ] && echo "DEBUG: Function called with: $@" >&2

    # Function logic
    result="processed"

    [ "${DEBUG:-0}" -eq 1 ] && echo "DEBUG: Returning: $result" >&2
    echo "$result"
}

# Trace function entry/exit
traced_function() {
    echo ">>> Entering ${FUNCNAME:-function} with args: $@" >&2

    # Function logic here

    echo "<<< Exiting ${FUNCNAME:-function}" >&2
}
```

## Chapter Summary

Functions are the building blocks of maintainable shell scripts. They encapsulate logic, promote reuse, and make your code readable. Remember:

- **Functions are defined with `name() { commands; }`**
- **Arguments are accessed via `$1`, `$2`, etc.**
- **Return values are exit codes (0-255)**
- **Output data via echo and command substitution**
- **Variables are global by default in POSIX**
- **Create function libraries for reuse**
- **Document your functions well**

Functions transform your scripts from sequential instructions into organized, modular programs. Use them liberally—your future self will thank you.

## Exercises

1. **String Library**: Create a library of string manipulation functions (reverse, uppercase, lowercase, capitalize).

2. **Validation Suite**: Build functions to validate email addresses, URLs, phone numbers, and dates.

3. **File Manager**: Write functions for common file operations (copy with progress, safe delete, batch rename).

4. **Math Library**: Implement mathematical functions (min, max, average, sum) that work with lists of numbers.

5. **Config Parser**: Create functions to read and write configuration files in key=value format.

---

*"A function should do one thing, do it well, and do it only. Unless it's a Swiss Army knife function, in which case it should at least have good documentation."*