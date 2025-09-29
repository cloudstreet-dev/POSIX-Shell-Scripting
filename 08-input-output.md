# Chapter 8: Input/Output - Talking to the World

*"In Unix, everything is a file. Except the things that aren't. But we pretend those are files too."*

Welcome to the communication chapter! Until now, your scripts have been like hermits living in caves—self-contained and isolated. It's time to teach them how to talk to the outside world, read user input, write to files, and juggle data streams like a circus performer with chainsaws.

## The Three Streams: stdin, stdout, and stderr

Every process in Unix is born with three file descriptors, like a trust fund baby with three bank accounts:

- **stdin (0)**: Standard input - where data comes from
- **stdout (1)**: Standard output - where normal output goes
- **stderr (2)**: Standard error - where complaints and errors go

```sh
#!/bin/sh

# Writing to stdout (normal)
echo "This goes to stdout"

# Writing to stderr
echo "This is an error!" >&2

# Reading from stdin
read input
echo "You typed: $input"
```

Think of it like a drive-through:
- stdin is the customer ordering
- stdout is the food you get
- stderr is the employee complaining that the ice cream machine is broken (again)

## Reading User Input: The read Command

The `read` command is how your script listens to users:

```sh
#!/bin/sh

# Basic read
echo "What's your name?"
read name
echo "Hello, $name!"

# Read with prompt (not all shells support -p)
printf "Enter your age: "
read age

# Read multiple variables
echo "Enter your first and last name:"
read first last
echo "First: $first, Last: $last"

# Read entire line into one variable
echo "Enter a sentence:"
read sentence
echo "You said: $sentence"

# Read with timeout (not POSIX!)
# read -t 5 answer  # Bash only

# POSIX timeout workaround
answer=""
(sleep 5; kill $$) 2>/dev/null &
timeout_pid=$!
read answer
kill $timeout_pid 2>/dev/null
```

### Reading Passwords (Secretly)
```sh
#!/bin/sh

# Turn off echo for password input
printf "Password: "
stty -echo  # Turn off echo
read password
stty echo   # Turn it back on
echo  # New line since user's Enter wasn't echoed
echo "Your password has ${#password} characters"
```

### Advanced read Techniques
```sh
#!/bin/sh

# Read with IFS for parsing
echo "Enter name:age:city (colon-separated):"
IFS=':' read name age city
echo "Name: $name, Age: $age, City: $city"

# Read character by character (sort of)
echo "Press any key to continue..."
old_tty=$(stty -g)
stty raw -echo
char=$(dd if=/dev/tty bs=1 count=1 2>/dev/null)
stty "$old_tty"
echo "You pressed: $char"

# Read with validation
while true; do
    printf "Enter a number (1-10): "
    read num
    case "$num" in
        [1-9]|10)
            echo "Valid: $num"
            break
            ;;
        *)
            echo "Invalid input. Try again." >&2
            ;;
    esac
done
```

## Output Redirection: Controlling the Flow

Redirection is like plumbing for data. You're the plumber, and `>`, `<`, and `|` are your tools:

### Basic Redirection
```sh
#!/bin/sh

# Redirect stdout to file (overwrite)
echo "New content" > file.txt

# Redirect stdout to file (append)
echo "More content" >> file.txt

# Redirect stderr to file
ls /nonexistent 2> errors.txt

# Redirect both stdout and stderr
ls /etc /nonexistent > output.txt 2>&1

# Redirect stderr to stdout
ls /nonexistent 2>&1 | grep "No such"

# Discard output
ls /nonexistent 2> /dev/null  # Discard errors
ls > /dev/null                # Discard output
ls > /dev/null 2>&1           # Discard everything
```

### The Order Matters!
```sh
#!/bin/sh

# WRONG - redirects stderr to stdout's OLD location
ls /nonexistent > file.txt 2>&1

# These are different!
cmd > file 2>&1  # Both go to file
cmd 2>&1 > file  # stderr goes to terminal, stdout to file
```

## Here Documents: Multi-line Input

Here documents are like writing a letter inside your script:

```sh
#!/bin/sh

# Basic here document
cat << EOF
This is a multi-line
text block that preserves
formatting and newlines.
EOF

# Here document with variable expansion
name="Alice"
cat << EOF
Hello, $name!
Today is $(date)
EOF

# Here document without expansion (quoted delimiter)
cat << 'EOF'
$name is not expanded
$(date) is literal
EOF

# Here document with indentation (<<-)
# Note: Only works with tabs, not spaces!
if true; then
    cat <<- EOF
	This text is indented with tabs
	But the tabs are removed
	EOF
fi

# Here document for input
mysql -u root << SQL
CREATE DATABASE myapp;
USE myapp;
CREATE TABLE users (id INT, name VARCHAR(50));
SQL

# Here document to variable
content=$(cat << EOF
Line 1
Line 2
Line 3
EOF
)
echo "$content"
```

## Here Strings: Single Line Convenience

Some shells support here strings (<<<), but they're not POSIX:

```sh
#!/bin/sh

# Not POSIX!
# grep "pattern" <<< "search in this string"

# POSIX alternative
echo "search in this string" | grep "pattern"

# Or use here document
grep "pattern" << EOF
search in this string
EOF
```

## File Descriptors: Beyond 0, 1, and 2

You can create your own file descriptors (3-9 are safe to use):

```sh
#!/bin/sh

# Open file descriptor 3 for reading
exec 3< input.txt

# Read from file descriptor 3
read line <&3
echo "First line: $line"

# Close file descriptor 3
exec 3<&-

# Open file descriptor 4 for writing
exec 4> output.txt

# Write to file descriptor 4
echo "Hello" >&4

# Close file descriptor 4
exec 4>&-

# Duplicate file descriptors
exec 5>&1  # Save stdout to fd 5
exec 1> logfile  # Redirect stdout to file
echo "This goes to logfile"
exec 1>&5  # Restore stdout from fd 5
echo "This goes to terminal"
```

## The Magic of /dev/null, /dev/zero, and Friends

Unix has special files that are incredibly useful:

```sh
#!/bin/sh

# /dev/null - The black hole
echo "Gone forever" > /dev/null
# Reading from /dev/null gives EOF immediately
cat /dev/null  # Nothing

# /dev/zero - Infinite zeros
# Create a 1MB file of zeros
dd if=/dev/zero of=zeros.bin bs=1024 count=1024

# /dev/random and /dev/urandom - Random data
# Generate random password
tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 12

# /dev/stdin, /dev/stdout, /dev/stderr - The streams as files
echo "Hello" > /dev/stderr  # Same as >&2

# /dev/tty - Direct terminal access
# Always goes to terminal, even if redirected
echo "This goes to terminal" > /dev/tty
```

## printf: The Better echo

While `echo` is simple, `printf` is powerful and portable:

```sh
#!/bin/sh

# Basic printf
printf "Hello, World!\n"

# Formatted output
name="Alice"
age=30
printf "Name: %s, Age: %d\n" "$name" "$age"

# Format specifiers
printf "String: %s\n" "text"
printf "Decimal: %d\n" 42
printf "Float: %f\n" 3.14159  # May not work in all shells
printf "Hex: %x\n" 255
printf "Octal: %o\n" 8
printf "Character: %c\n" A

# Field width and alignment
printf "|%10s|\n" "right"   # Right-aligned
printf "|%-10s|\n" "left"   # Left-aligned
printf "|%5d|\n" 42         # Padded number

# Multiple items
printf "%s: %d\n" "Alice" 30 "Bob" 25 "Charlie" 35

# Special characters
printf "Tab:\tNewline:\nQuote:\"Backslash:\\\n"

# No newline (unlike echo)
printf "No newline"
printf " - same line\n"
```

## Working with Files

### Reading Files Line by Line
```sh
#!/bin/sh

# Method 1: While read loop
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt

# Method 2: Cat with while
cat file.txt | while IFS= read -r line; do
    echo "Line: $line"
done

# Method 3: Process specific fields
while read user pass uid gid desc home shell; do
    echo "User $user has UID $uid"
done < /etc/passwd
```

### Writing Files Safely
```sh
#!/bin/sh

# Atomic write with temp file
temp_file=$(mktemp)
trap 'rm -f "$temp_file"' EXIT

# Write to temp file
cat > "$temp_file" << EOF
Important data
EOF

# Move atomically
mv "$temp_file" "final_file.txt"

# Append with locking (sort of)
(
    flock -x 200 || exit 1
    echo "New line" >> shared.log
) 200> shared.log.lock
```

## Interactive Scripts: Menus and Prompts

```sh
#!/bin/sh

# Simple menu system
show_menu() {
    cat << EOF
======================
    File Manager
======================
1. List files
2. Create file
3. Delete file
4. Exit
======================
EOF
}

# Interactive file manager
while true; do
    show_menu
    printf "Choice: "
    read choice

    case "$choice" in
        1)
            ls -la
            ;;
        2)
            printf "Filename: "
            read filename
            touch "$filename"
            echo "Created $filename"
            ;;
        3)
            printf "File to delete: "
            read filename
            if [ -f "$filename" ]; then
                rm "$filename"
                echo "Deleted $filename"
            else
                echo "File not found" >&2
            fi
            ;;
        4)
            echo "Goodbye!"
            exit 0
            ;;
        *)
            echo "Invalid choice" >&2
            ;;
    esac

    printf "\nPress Enter to continue..."
    read dummy
done
```

## Advanced I/O Patterns

### The Select Loop (Not POSIX!)
```sh
#!/bin/sh

# Bash has select, but it's not POSIX
# Here's a POSIX alternative

select_option() {
    options="$@"
    count=0
    for opt in $options; do
        count=$((count + 1))
        echo "$count) $opt"
    done

    while true; do
        printf "Select (1-$count): "
        read choice
        if [ "$choice" -ge 1 ] 2>/dev/null && [ "$choice" -le "$count" ]; then
            selected=$(echo "$options" | cut -d' ' -f"$choice")
            echo "$selected"
            return 0
        fi
        echo "Invalid selection" >&2
    done
}

# Usage
result=$(select_option "Apple" "Banana" "Cherry")
echo "You selected: $result"
```

### Logging with Timestamps
```sh
#!/bin/sh

# Logging function
log() {
    level="$1"
    shift
    message="$@"

    timestamp=$(date '+%Y-%m-%d %H:%M:%S')

    # Log to file and stderr
    case "$level" in
        ERROR)
            printf "[%s] ERROR: %s\n" "$timestamp" "$message" | tee -a error.log >&2
            ;;
        WARN)
            printf "[%s] WARN: %s\n" "$timestamp" "$message" | tee -a app.log >&2
            ;;
        INFO)
            printf "[%s] INFO: %s\n" "$timestamp" "$message" | tee -a app.log
            ;;
        DEBUG)
            [ "${DEBUG:-0}" -eq 1 ] &&
                printf "[%s] DEBUG: %s\n" "$timestamp" "$message" >> debug.log
            ;;
    esac
}

# Usage
log INFO "Application started"
log ERROR "Failed to connect to database"
log DEBUG "Variable x = $x"
```

### Progress Monitoring
```sh
#!/bin/sh

# File processing with progress
process_files_with_progress() {
    total=$(ls -1 *.txt 2>/dev/null | wc -l)
    current=0

    for file in *.txt; do
        [ -f "$file" ] || continue

        current=$((current + 1))
        percent=$((current * 100 / total))

        # Progress bar
        printf "\r[%3d%%] Processing: %-30s" "$percent" "$file"

        # Actual processing
        sleep 0.1  # Simulate work

        # Clear line for next iteration
        printf "\r%-60s\r" ""
    done

    echo "Processed $current files"
}
```

## Real-World Script: Log File Analyzer

```sh
#!/bin/sh
# log_analyzer.sh - Analyze and report on log files

# Configuration
LOG_FILE="${1:-/var/log/syslog}"
REPORT_FILE="log_report_$(date +%Y%m%d_%H%M%S).txt"

# Ensure log file exists
if [ ! -f "$LOG_FILE" ]; then
    echo "Error: Log file not found: $LOG_FILE" >&2
    exit 1
fi

# Create report
{
    echo "======================================"
    echo "Log Analysis Report"
    echo "======================================"
    echo "File: $LOG_FILE"
    echo "Date: $(date)"
    echo "Size: $(wc -c < "$LOG_FILE") bytes"
    echo "Lines: $(wc -l < "$LOG_FILE")"
    echo

    echo "Top 10 Most Common Messages:"
    echo "------------------------------"
    # Extract messages and count
    cut -d' ' -f5- "$LOG_FILE" |
        sort |
        uniq -c |
        sort -rn |
        head -10

    echo
    echo "Error Summary:"
    echo "---------------"
    grep -i "error\|fail\|critical" "$LOG_FILE" |
        cut -d' ' -f5- |
        sort |
        uniq -c |
        sort -rn |
        head -20

    echo
    echo "Time Distribution:"
    echo "------------------"
    # Count logs per hour
    grep -o '^[A-Za-z]* [0-9]* [0-9][0-9]:' "$LOG_FILE" |
        cut -d: -f1 |
        uniq -c

    echo
    echo "Service Summary:"
    echo "-----------------"
    # Extract service names (assuming format)
    grep -o '\[[^]]*\]' "$LOG_FILE" |
        sort |
        uniq -c |
        sort -rn |
        head -15

} | tee "$REPORT_FILE"

echo
echo "Report saved to: $REPORT_FILE"

# Interactive exploration
printf "Would you like to search for specific patterns? [y/N] "
read answer

case "$answer" in
    [Yy]*)
        while true; do
            printf "\nEnter search pattern (or 'quit'): "
            read pattern

            [ "$pattern" = "quit" ] && break

            echo "Searching for: $pattern"
            echo "------------------------"
            grep -n "$pattern" "$LOG_FILE" | head -20

            count=$(grep -c "$pattern" "$LOG_FILE")
            echo "Found $count matches"

            printf "Save results? [y/N] "
            read save
            case "$save" in
                [Yy]*)
                    output="search_${pattern}_$(date +%s).txt"
                    grep "$pattern" "$LOG_FILE" > "$output"
                    echo "Saved to $output"
                    ;;
            esac
        done
        ;;
esac

echo "Analysis complete!"
```

## Best Practices for I/O

### Always Quote Variables in Output
```sh
#!/bin/sh

# Bad
echo $var  # Word splitting happens

# Good
echo "$var"  # Preserves spaces and special chars

# Best for complex output
printf "%s\n" "$var"
```

### Check for File Operations
```sh
#!/bin/sh

# Before reading
if [ ! -r "$file" ]; then
    echo "Cannot read file: $file" >&2
    exit 1
fi

# Before writing
if [ ! -w "$dir" ]; then
    echo "Cannot write to directory: $dir" >&2
    exit 1
fi
```

### Use Meaningful Exit Codes
```sh
#!/bin/sh

# Define exit codes
EXIT_SUCCESS=0
EXIT_GENERAL_ERROR=1
EXIT_MISUSE=2
EXIT_CANNOT_EXECUTE=126
EXIT_COMMAND_NOT_FOUND=127

# Use them
[ -f "$1" ] || exit $EXIT_MISUSE
```

## Chapter Summary

Input/Output is how your scripts communicate with the world. You've learned:

- **The three streams**: stdin (0), stdout (1), stderr (2)
- **Reading input**: `read` command with various options
- **Output control**: Redirection with `>`, `>>`, `2>`, `2>&1`
- **Here documents**: Multi-line input with `<<`
- **File descriptors**: Creating and managing custom streams
- **printf**: Formatted, portable output
- **Interactive scripts**: Menus and user prompts

I/O is the bridge between your script and everything else. Master it, and your scripts can talk to files, users, and other programs fluently.

## Exercises

1. **Password Manager**: Create a script that reads passwords securely and stores them (encrypted) in a file.

2. **Log Rotator**: Write a script that rotates log files when they exceed a certain size, keeping N backups.

3. **Interactive Calculator**: Build a menu-driven calculator that reads expressions and shows results.

4. **File Monitor**: Create a script that watches a file and reports changes in real-time.

5. **Report Generator**: Write a script that reads CSV data and generates formatted reports with statistics.

---

*"In the beginning was the Word, and the Word was piped through stdout, and the Word was good. Until someone forgot to quote it, and then there was word splitting."*