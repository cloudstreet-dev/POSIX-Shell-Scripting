# Chapter 5: Conditionals - Teaching Your Script to Think

*"To be or not to be, that is the condition."* - Shakespeare, if he wrote shell scripts

Welcome to the chapter where your scripts learn to make decisions! Until now, your scripts have been like trains on tracks—they go from start to finish without thinking. Now we're installing a brain. Don't worry, it won't become sentient and take over the world. Probably.

## The if Statement: Your Script's Decision Maker

The `if` statement is how scripts make choices. It's like a bouncer at a club, checking conditions and deciding who gets in:

```sh
#!/bin/sh

age=21

if [ "$age" -ge 18 ]; then
    echo "Welcome to adulthood! Here are your bills."
fi
```

The basic structure is beautifully simple:
- `if` - "I'm about to make a decision"
- `[ condition ]` - "Here's what I'm checking"
- `then` - "If that's true, do this stuff"
- `fi` - "I'm done deciding" (it's `if` backwards, because Unix loves symmetry)

## The Sacred Spaces of the Test Command

The `[` is actually a command. Yes, really. It's an alias for the `test` command. This means spaces are CRUCIAL:

```sh
#!/bin/sh

# Good - spaces everywhere they should be
if [ "$var" = "value" ]; then
    echo "This works"
fi

# Bad - missing spaces
if ["$var" = "value"]; then  # Error: ["value" command not found
    echo "This breaks"
fi

# Also bad
if [ "$var"="value" ]; then  # Always true! (tests if string "$var=value" is non-empty)
    echo "This is wrong"
fi
```

Think of `[` as a command that needs space to breathe. It's claustrophobic.

## Test Conditions: The Questions Your Script Can Ask

### String Comparisons
```sh
#!/bin/sh

name="Alice"

# String equality
if [ "$name" = "Alice" ]; then
    echo "Hi Alice!"
fi

# String inequality
if [ "$name" != "Bob" ]; then
    echo "You're not Bob"
fi

# String is empty
if [ -z "$maybe_empty" ]; then
    echo "Variable is empty or unset"
fi

# String is not empty
if [ -n "$name" ]; then
    echo "Variable has content"
fi

# Important: Always quote variables in tests!
empty=""
if [ -z "$empty" ]; then  # Correct
    echo "Empty string detected"
fi

if [ -z $empty ]; then  # Wrong! This becomes [ -z ] which is always true
    echo "This always runs"
fi
```

### Numeric Comparisons
The shell has different operators for numbers because it likes to keep you on your toes:

```sh
#!/bin/sh

age=25

# Numeric comparisons (note: different from string comparisons!)
if [ "$age" -eq 25 ]; then
    echo "Quarter century!"
fi

if [ "$age" -ne 30 ]; then
    echo "Not 30"
fi

if [ "$age" -gt 18 ]; then
    echo "Adult"
fi

if [ "$age" -ge 18 ]; then
    echo "Adult or exactly 18"
fi

if [ "$age" -lt 65 ]; then
    echo "Not retirement age"
fi

if [ "$age" -le 65 ]; then
    echo "Not past retirement age"
fi
```

Remember:
- String comparison: `=`, `!=`
- Numeric comparison: `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le`

Using the wrong one leads to fun surprises:
```sh
#!/bin/sh

# DON'T DO THIS
if [ "10" > "9" ]; then  # WRONG! This creates a file named "9"
    echo "Math works"
fi

# DO THIS
if [ 10 -gt 9 ]; then
    echo "Math actually works"
fi
```

### File Tests: Interrogating the Filesystem
The shell can ask all sorts of questions about files:

```sh
#!/bin/sh

file="/etc/passwd"

# File exists
if [ -e "$file" ]; then
    echo "$file exists"
fi

# Is a regular file
if [ -f "$file" ]; then
    echo "$file is a regular file"
fi

# Is a directory
if [ -d "/etc" ]; then
    echo "/etc is a directory"
fi

# Is readable
if [ -r "$file" ]; then
    echo "$file is readable"
fi

# Is writable
if [ -w "$file" ]; then
    echo "$file is writable"
fi

# Is executable
if [ -x "/bin/sh" ]; then
    echo "/bin/sh is executable"
fi

# Is empty
if [ -s "$file" ]; then
    echo "$file has content (not empty)"
fi

# Is a symbolic link
if [ -L "/bin/sh" ]; then
    echo "/bin/sh is a symbolic link"
fi

# File is newer than another
if [ "file1.txt" -nt "file2.txt" ]; then
    echo "file1.txt is newer than file2.txt"
fi

# File is older than another
if [ "file1.txt" -ot "file2.txt" ]; then
    echo "file1.txt is older than file2.txt"
fi
```

## The else and elif Clauses: Plan B and Plan C

Life isn't binary, and neither are your scripts:

```sh
#!/bin/sh

hour=$(date +%H)

if [ "$hour" -lt 6 ]; then
    echo "Go back to sleep!"
elif [ "$hour" -lt 12 ]; then
    echo "Good morning!"
elif [ "$hour" -lt 17 ]; then
    echo "Good afternoon!"
elif [ "$hour" -lt 21 ]; then
    echo "Good evening!"
else
    echo "Good night!"
fi
```

The `elif` is "else if" for people who can't afford the extra three characters. The `else` is your catch-all, like the default case in a switch statement or the "other" box on a form.

## Boolean Logic: AND, OR, and NOT

### AND: Both Conditions Must Be True
```sh
#!/bin/sh

age=25
has_license="yes"

# Using -a (AND) inside test
if [ "$age" -ge 18 -a "$has_license" = "yes" ]; then
    echo "You can drive!"
fi

# Using && outside test (preferred for readability)
if [ "$age" -ge 18 ] && [ "$has_license" = "yes" ]; then
    echo "You can drive!"
fi
```

### OR: At Least One Condition Must Be True
```sh
#!/bin/sh

day="Saturday"

# Using -o (OR) inside test
if [ "$day" = "Saturday" -o "$day" = "Sunday" ]; then
    echo "It's the weekend!"
fi

# Using || outside test (preferred)
if [ "$day" = "Saturday" ] || [ "$day" = "Sunday" ]; then
    echo "It's the weekend!"
fi
```

### NOT: Inverse the Condition
```sh
#!/bin/sh

# Using ! to negate
if [ ! -f "/tmp/lockfile" ]; then
    echo "Lock file doesn't exist, proceeding..."
fi

# Negating a complex condition
if ! ([ "$user" = "root" ] || [ "$user" = "admin" ]); then
    echo "You're not an admin"
fi
```

## The case Statement: Multiple Choice Questions

When you have many conditions to check against a single variable, `case` is cleaner than a pile of `elif`s:

```sh
#!/bin/sh

read -p "Enter your choice (1-4): " choice

case "$choice" in
    1)
        echo "You chose option 1"
        ;;
    2)
        echo "You chose option 2"
        ;;
    3)
        echo "You chose option 3"
        ;;
    4)
        echo "You chose option 4"
        ;;
    *)
        echo "Invalid choice"
        ;;
esac
```

The `case` statement is like a restaurant menu—you pick one option, and that's what you get.

### Pattern Matching in case
The real power of `case` is pattern matching:

```sh
#!/bin/sh

file="$1"

case "$file" in
    *.txt)
        echo "Text file"
        ;;
    *.jpg|*.jpeg|*.png|*.gif)
        echo "Image file"
        ;;
    *.mp3|*.wav|*.flac)
        echo "Audio file"
        ;;
    *.sh)
        echo "Shell script"
        chmod +x "$file"  # Make it executable
        ;;
    /tmp/*)
        echo "Temporary file"
        ;;
    [0-9]*)
        echo "Starts with a number"
        ;;
    *)
        echo "Unknown file type"
        ;;
esac
```

### Real-World case Example: Options Parser
```sh
#!/bin/sh
# option_parser.sh - Parse command line options

verbose=0
output_file=""
mode="normal"

while [ $# -gt 0 ]; do
    case "$1" in
        -v|--verbose)
            verbose=1
            shift
            ;;
        -o|--output)
            output_file="$2"
            shift 2
            ;;
        -m|--mode)
            case "$2" in
                normal|fast|slow)
                    mode="$2"
                    ;;
                *)
                    echo "Invalid mode: $2"
                    exit 1
                    ;;
            esac
            shift 2
            ;;
        -h|--help)
            echo "Usage: $0 [-v] [-o file] [-m mode]"
            exit 0
            ;;
        --)
            shift
            break
            ;;
        -*)
            echo "Unknown option: $1"
            exit 1
            ;;
        *)
            break
            ;;
    esac
done

echo "Verbose: $verbose"
echo "Output: ${output_file:-stdout}"
echo "Mode: $mode"
echo "Remaining args: $@"
```

## Command Exit Status: The Hidden Conditional

Every command returns an exit status (0 for success, non-zero for failure). You can use this directly:

```sh
#!/bin/sh

# if directly uses command exit status
if grep -q "error" logfile.txt; then
    echo "Errors found in log!"
fi

# Checking if a command succeeded
if cp source.txt dest.txt; then
    echo "Copy successful"
else
    echo "Copy failed"
fi

# Using ! to check for failure
if ! ping -c 1 google.com >/dev/null 2>&1; then
    echo "No internet connection"
fi
```

## The && and || Operators: Lazy Evaluation

These operators are shortcuts for simple conditionals:

```sh
#!/bin/sh

# && runs the second command only if the first succeeds
mkdir -p /tmp/mydir && cd /tmp/mydir && echo "Now in /tmp/mydir"

# || runs the second command only if the first fails
cd /nonexistent 2>/dev/null || echo "Directory doesn't exist"

# Combining them for try-catch-like behavior
cp important.txt backup.txt && echo "Backup created" || echo "Backup failed"

# Be careful with order!
false && echo "Won't print" || echo "Will print"
true || echo "Won't print" && echo "Will print"
```

## Conditional Assignment

Using conditionals for variable assignment:

```sh
#!/bin/sh

# Ternary-like operation
status=$([ -f "$file" ] && echo "exists" || echo "missing")

# Setting defaults
[ -z "$DEBUG" ] && DEBUG=0
[ -z "$TIMEOUT" ] && TIMEOUT=30

# More readable with if
if [ -z "$CONFIG_FILE" ]; then
    CONFIG_FILE="/etc/myapp.conf"
fi
```

## Common Conditional Patterns

### Checking Command Availability
```sh
#!/bin/sh

if command -v git >/dev/null 2>&1; then
    echo "Git is installed"
else
    echo "Git is not installed"
    exit 1
fi
```

### Validating Input
```sh
#!/bin/sh

read -p "Enter a number: " num

# Check if it's a number
case "$num" in
    ''|*[!0-9]*)
        echo "That's not a number!"
        exit 1
        ;;
    *)
        echo "You entered: $num"
        ;;
esac
```

### File Safety Checks
```sh
#!/bin/sh

backup_file() {
    source="$1"

    # Multiple safety checks
    if [ ! -f "$source" ]; then
        echo "Error: $source is not a file"
        return 1
    fi

    if [ ! -r "$source" ]; then
        echo "Error: Cannot read $source"
        return 1
    fi

    backup="${source}.bak"

    if [ -e "$backup" ]; then
        echo "Error: Backup $backup already exists"
        return 1
    fi

    cp "$source" "$backup" && echo "Backup created: $backup"
}
```

## Advanced Conditionals: Beyond the Basics

### Nested Conditionals
```sh
#!/bin/sh

if [ -f "$file" ]; then
    if [ -w "$file" ]; then
        if [ -s "$file" ]; then
            echo "File is writable and has content"
        else
            echo "File is writable but empty"
        fi
    else
        echo "File exists but is not writable"
    fi
else
    echo "File doesn't exist"
fi
```

### Complex Conditions
```sh
#!/bin/sh

# Multiple conditions with grouping
if [ "$user" = "admin" ] || ([ "$user" = "root" ] && [ "$sudo" = "yes" ]); then
    echo "Administrative access granted"
fi

# Using test with multiple flags
if [ -f "$file" -a -r "$file" -a -w "$file" ]; then
    echo "File exists and is readable and writable"
fi
```

## Gotchas and How to Avoid Them

### The Empty Variable Trap
```sh
#!/bin/sh

# WRONG - syntax error if var is empty
if [ $var = "test" ]; then

# RIGHT - always quote variables
if [ "$var" = "test" ]; then
```

### The Word Splitting Surprise
```sh
#!/bin/sh

files="file1.txt file2.txt"

# WRONG - word splitting breaks this
if [ -f $files ]; then

# RIGHT - handle multiple files differently
for file in $files; do
    if [ -f "$file" ]; then
        echo "$file exists"
    fi
done
```

### The Numeric vs String Comparison Mix-up
```sh
#!/bin/sh

# WRONG - string comparison on numbers
if [ "10" < "9" ]; then  # Creates a file named "9"!

# RIGHT - use numeric comparison
if [ 10 -lt 9 ]; then
```

## Real-World Script: System Health Checker

Let's combine everything into a useful script:

```sh
#!/bin/sh
# health_check.sh - System health monitoring script

# Configuration
DISK_THRESHOLD=80
LOAD_THRESHOLD=4
LOG_FILE="/var/log/health_check.log"

# Functions
log_message() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" >> "$LOG_FILE"
}

check_disk_usage() {
    df -h | grep -vE '^Filesystem|tmpfs|udev' | awk '{print $5 " " $6}' | while read usage mount; do
        usage_num=${usage%\%}
        if [ "$usage_num" -ge "$DISK_THRESHOLD" ]; then
            message="WARNING: Disk usage on $mount is ${usage}"
            echo "$message"
            log_message "$message"
            return 1
        fi
    done
    return 0
}

check_load_average() {
    load=$(uptime | awk -F'load average:' '{print $2}' | awk '{print $1}' | tr -d ,)
    load_int=${load%.*}

    if [ "$load_int" -ge "$LOAD_THRESHOLD" ]; then
        message="WARNING: High load average: $load"
        echo "$message"
        log_message "$message"
        return 1
    fi
    return 0
}

check_critical_services() {
    services="sshd cron"

    for service in $services; do
        if ! pgrep "$service" >/dev/null 2>&1; then
            message="CRITICAL: Service $service is not running"
            echo "$message"
            log_message "$message"
            return 1
        fi
    done
    return 0
}

check_connectivity() {
    if ! ping -c 1 google.com >/dev/null 2>&1; then
        message="WARNING: No internet connectivity"
        echo "$message"
        log_message "$message"
        return 1
    fi
    return 0
}

# Main execution
main() {
    echo "=== System Health Check - $(date) ==="

    overall_status=0

    # Run all checks
    if check_disk_usage; then
        echo "✓ Disk usage OK"
    else
        overall_status=1
    fi

    if check_load_average; then
        echo "✓ System load OK"
    else
        overall_status=1
    fi

    if check_critical_services; then
        echo "✓ Critical services running"
    else
        overall_status=2  # Higher priority
    fi

    if check_connectivity; then
        echo "✓ Network connectivity OK"
    else
        overall_status=1
    fi

    # Report overall status
    echo
    case "$overall_status" in
        0)
            echo "STATUS: All systems operational ✓"
            log_message "Health check passed"
            ;;
        1)
            echo "STATUS: Minor issues detected ⚠"
            log_message "Health check completed with warnings"
            ;;
        2)
            echo "STATUS: Critical issues detected ✗"
            log_message "Health check failed - critical issues"
            ;;
    esac

    exit "$overall_status"
}

# Check if running as root for some checks
if [ "$(id -u)" -ne 0 ]; then
    echo "Note: Running as non-root, some checks may be limited"
fi

main "$@"
```

## Chapter Summary

Conditionals give your scripts a brain. They can now make decisions, handle different scenarios, and respond intelligently to their environment. Remember:

- **Spaces matter** in test conditions—`[` is a command that needs room
- **Quote your variables** to avoid word splitting disasters
- **Use the right comparison** - strings use `=`, numbers use `-eq`
- **case is cleaner** than multiple elif statements
- **Exit status is truth** - 0 is success/true, non-zero is failure/false
- **&& and || are shortcuts** for simple conditionals

Your scripts can now think! They're not quite at AI level (they won't write poetry or suggest what to watch on Netflix), but they can make logical decisions.

## Exercises

1. **Age Calculator**: Write a script that asks for a birth year and tells the user if they can vote, drink (21 in US), or get senior discounts.

2. **File Type Identifier**: Create a script that identifies file types based on extensions and magic numbers (first few bytes).

3. **Password Strength Checker**: Write a script that evaluates password strength based on length, character types, and common patterns.

4. **System Resource Monitor**: Build a script that checks CPU, memory, and disk usage, sending alerts when thresholds are exceeded.

5. **Interactive Menu System**: Create a menu-driven script using case statements for a simple task manager.

---

*"In shell scripting, as in life, it's not about avoiding all conditions—it's about handling them gracefully when they arise."*