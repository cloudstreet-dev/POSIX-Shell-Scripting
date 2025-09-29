# Chapter 14: Best Practices and Common Pitfalls

*"Good judgment comes from experience. Experience comes from bad judgment."*

Welcome to the chapter that could save you from yourself! This is where we discuss the difference between code that works and code that works well. It's like the difference between a house made of cards and one made of bricks—both provide shelter until the first strong wind.

## The Golden Rules of Shell Scripting

### Rule 1: Always Quote Your Variables
```sh
#!/bin/sh

# BAD - The road to hell
rm $file
cp $source $dest
if [ $var = "value" ]; then

# GOOD - The path to enlightenment
rm "$file"
cp "$source" "$dest"
if [ "$var" = "value" ]; then

# EXCEPTION - When you actually want word splitting
for word in $sentence; do  # Intentional splitting
```

### Rule 2: Use set -eu at the Start
```sh
#!/bin/sh
set -eu  # Exit on error, undefined variable

# Or even better
set -euo pipefail  # Also fail on pipe errors (Bash)

# POSIX alternative for pipefail
command1 || exit 1
command2 || exit 1
```

### Rule 3: Check Return Values
```sh
#!/bin/sh

# BAD - Assuming success
mkdir /important/dir
cd /important/dir
rm -rf *

# GOOD - Checking each step
if ! mkdir /important/dir; then
    echo "Failed to create directory" >&2
    exit 1
fi

cd /important/dir || exit 1

# Even better - use && for dependent commands
mkdir /important/dir && cd /important/dir && rm -rf * || {
    echo "Operation failed" >&2
    exit 1
}
```

## Script Structure Best Practices

### The Template Script
```sh
#!/bin/sh
#
# script_name.sh - Brief description of what this script does
#
# Usage: script_name.sh [options] arguments
#
# Options:
#   -h    Show this help message
#   -v    Verbose mode
#
# Examples:
#   script_name.sh -v file.txt
#
# Author: Your Name
# Date: 2024-03-15
# Version: 1.0.0

set -eu

# Constants
readonly SCRIPT_NAME=$(basename "$0")
readonly SCRIPT_DIR=$(cd "$(dirname "$0")" && pwd)
readonly VERSION="1.0.0"

# Default values
VERBOSE=0
DEBUG=0

# Functions
usage() {
    cat << EOF
Usage: $SCRIPT_NAME [options] arguments

Brief description of what this script does.

Options:
    -h      Show this help message
    -v      Verbose mode
    -d      Debug mode

Examples:
    $SCRIPT_NAME file.txt
    $SCRIPT_NAME -v file.txt

EOF
    exit "${1:-0}"
}

error() {
    echo "Error: $1" >&2
    exit "${2:-1}"
}

cleanup() {
    # Clean up temporary files, restore settings, etc.
    [ -n "${TEMP_FILE:-}" ] && rm -f "$TEMP_FILE"
}

# Set up cleanup trap
trap cleanup EXIT INT TERM

# Parse options
while getopts "hvd" opt; do
    case "$opt" in
        h) usage ;;
        v) VERBOSE=1 ;;
        d) DEBUG=1; set -x ;;
        *) usage 1 ;;
    esac
done
shift $((OPTIND - 1))

# Validate arguments
[ $# -eq 0 ] && error "No arguments provided" 1

# Main logic
main() {
    # Your code here
    echo "Processing $1"
}

# Run main function
main "$@"
```

## Naming Conventions

### Variables
```sh
#!/bin/sh

# Constants - UPPERCASE with underscores
readonly MAX_RETRIES=3
readonly DEFAULT_TIMEOUT=30

# Regular variables - lowercase with underscores
user_name="alice"
file_count=0
is_ready=false

# Environment variables - UPPERCASE
export PATH="/usr/local/bin:$PATH"
export EDITOR="vim"

# Local/temporary variables - lowercase with meaningful names
temp_file="/tmp/process_$$.tmp"
loop_counter=0

# Avoid these
x=5  # Too short, not descriptive
myVariable=5  # camelCase not typical in shell
my-variable=5  # Hyphens not allowed
```

### Functions
```sh
#!/bin/sh

# Good function names - verb_noun pattern
validate_input() { }
create_backup() { }
parse_config() { }
send_notification() { }

# Utility functions - descriptive names
is_number() { }
file_exists() { }
string_contains() { }

# Private functions - prefix with underscore (convention)
_internal_helper() { }
```

## Common Pitfalls and How to Avoid Them

### Pitfall 1: Parsing ls Output
```sh
#!/bin/sh

# NEVER DO THIS
for file in $(ls *.txt); do  # Breaks on spaces!
    process "$file"
done

# DO THIS INSTEAD
for file in *.txt; do
    [ -e "$file" ] || continue  # Handle no matches
    process "$file"
done

# Or use find for complex cases
find . -name "*.txt" -type f -exec process {} \;
```

### Pitfall 2: Using Backticks
```sh
#!/bin/sh

# OLD AND PROBLEMATIC
result=`command`
nested=`echo \`inner\``  # Escaping nightmare

# MODERN AND CLEAN
result=$(command)
nested=$(echo $(inner))  # Much clearer
```

### Pitfall 3: Useless Use of Cat (UUOC)
```sh
#!/bin/sh

# INEFFICIENT
cat file.txt | grep "pattern"
cat file.txt | while read line; do

# EFFICIENT
grep "pattern" file.txt
while read line; do
    # ...
done < file.txt
```

### Pitfall 4: Not Handling Filenames with Spaces
```sh
#!/bin/sh

# BROKEN
touch my file.txt  # Creates two files!
rm my file.txt     # Tries to remove two files!

# CORRECT
touch "my file.txt"
rm "my file.txt"

# With variables
filename="my file.txt"
rm "$filename"  # Always quote!
```

### Pitfall 5: Comparing Numbers as Strings
```sh
#!/bin/sh

# WRONG - String comparison
if [ "10" > "9" ]; then  # Creates a file named "9"!

# CORRECT - Numeric comparison
if [ 10 -gt 9 ]; then

# Remember the operators
# Strings: =, !=, <, > (careful with < and >!)
# Numbers: -eq, -ne, -lt, -le, -gt, -ge
```

## Security Best Practices

### Never Trust User Input
```sh
#!/bin/sh

# BAD - Command injection vulnerability
user_input="$1"
eval "ls $user_input"  # User could input "; rm -rf /"

# GOOD - Validate and sanitize
user_input="$1"
# Remove dangerous characters
clean_input=$(echo "$user_input" | tr -cd '[:alnum:]._-')

# Or better - whitelist approach
case "$user_input" in
    *[!A-Za-z0-9._-]*)
        echo "Invalid input" >&2
        exit 1
        ;;
esac
```

### Avoid eval When Possible
```sh
#!/bin/sh

# DANGEROUS
eval "$user_command"

# SAFER - Use specific commands
case "$user_command" in
    start) start_service ;;
    stop)  stop_service ;;
    *)     echo "Unknown command" ;;
esac

# If eval is necessary, validate thoroughly
if expr "$command" : '^[A-Za-z_][A-Za-z0-9_]*$' >/dev/null; then
    eval "$command"
fi
```

### Use Absolute Paths for Critical Operations
```sh
#!/bin/sh

# RISKY - Depends on PATH
rm important_file

# SAFER - Use absolute path
/bin/rm important_file

# Or verify command location
RM_CMD=$(command -v rm)
"$RM_CMD" important_file
```

### Handle Sensitive Data Carefully
```sh
#!/bin/sh

# BAD - Password visible in process list
mysql -u root -pSecretPassword123

# BETTER - Read from file
mysql -u root -p < password_file

# BEST - Use environment or prompt
read -s -p "Password: " password
mysql -u root -p"$password"

# Clear sensitive variables
password="secret"
# ... use password ...
password=""  # Clear it
unset password
```

## Performance Best Practices

### Minimize External Commands
```sh
#!/bin/sh

# SLOW - Multiple external commands
for file in *.txt; do
    lines=$(wc -l < "$file")
    echo "$file has $lines lines"
done

# FASTER - One external command
wc -l *.txt

# SLOW - Calling sed multiple times
var=$(echo "$var" | sed 's/a/A/')
var=$(echo "$var" | sed 's/b/B/')

# FASTER - One sed call
var=$(echo "$var" | sed 's/a/A/; s/b/B/')
```

### Use Built-ins When Possible
```sh
#!/bin/sh

# SLOW - External basename
file="/path/to/file.txt"
name=$(basename "$file")

# FAST - Parameter expansion
name="${file##*/}"

# SLOW - External dirname
dir=$(dirname "$file")

# FAST - Parameter expansion
dir="${file%/*}"

# SLOW - External command for string length
length=$(echo "$string" | wc -c)

# FAST - Built-in
length=${#string}
```

### Avoid Unnecessary Loops
```sh
#!/bin/sh

# INEFFICIENT - Loop for simple task
for file in *.txt; do
    cp "$file" backup/
done

# EFFICIENT - Use glob directly
cp *.txt backup/

# INEFFICIENT - Loop to build string
result=""
for item in "$@"; do
    result="$result $item"
done

# EFFICIENT - Use $*
result="$*"
```

## Documentation Best Practices

### Self-Documenting Code
```sh
#!/bin/sh

# Good - Clear variable names
user_home_directory="/home/alice"
max_retry_attempts=3
is_file_processed=false

# Bad - Cryptic names
uhd="/home/alice"
mra=3
fp=false

# Good - Descriptive function names
check_disk_space() {
    # Returns 0 if enough space, 1 otherwise
    available=$(df "$1" | awk 'NR==2 {print $4}')
    required="$2"
    [ "$available" -ge "$required" ]
}

# Good - Explain complex logic
# Calculate fibonacci number iteratively to avoid
# stack overflow with large numbers
calculate_fibonacci() {
    n="$1"
    if [ "$n" -le 1 ]; then
        echo "$n"
        return
    fi

    # Use iteration instead of recursion
    prev=0
    curr=1
    for i in $(seq 2 "$n"); do
        temp=$((prev + curr))
        prev=$curr
        curr=$temp
    done
    echo "$curr"
}
```

### Header Comments
```sh
#!/bin/sh
#
# Purpose:
#   This script performs automated backups of critical system files
#
# Requirements:
#   - Bash 4.0 or higher
#   - rsync installed
#   - Root privileges for system file access
#
# Usage:
#   backup.sh [-v] [-n] source_dir dest_dir
#
# Options:
#   -v    Verbose output
#   -n    Dry run (don't actually copy files)
#
# Exit Codes:
#   0 - Success
#   1 - Invalid arguments
#   2 - Source directory not found
#   3 - Destination not writable
#   4 - Backup failed
#
# Notes:
#   - Creates incremental backups using hard links
#   - Maintains 7 days of backup history
#   - Logs all operations to /var/log/backup.log
```

## Testing Best Practices

### Write Testable Functions
```sh
#!/bin/sh

# Good - Pure function, testable
add_numbers() {
    echo $(($1 + $2))
}

# Test it
test_add_numbers() {
    result=$(add_numbers 2 3)
    [ "$result" -eq 5 ] || echo "Test failed: 2+3 != $result"
}

# Good - Dependency injection
process_file() {
    file="$1"
    processor="${2:-cat}"  # Default to cat, but injectable

    "$processor" "$file"
}

# Test with mock processor
test_process_file() {
    echo "test content" > test.txt
    result=$(process_file test.txt echo)
    [ "$result" = "test.txt" ] || echo "Test failed"
    rm test.txt
}
```

### Create Test Suites
```sh
#!/bin/sh
# test_suite.sh

# Source the script to test
. ./myscript.sh

# Test counter
TESTS_RUN=0
TESTS_PASSED=0
TESTS_FAILED=0

# Test framework
assert_equals() {
    TESTS_RUN=$((TESTS_RUN + 1))
    if [ "$1" = "$2" ]; then
        TESTS_PASSED=$((TESTS_PASSED + 1))
        echo "✓ Test $TESTS_RUN passed"
    else
        TESTS_FAILED=$((TESTS_FAILED + 1))
        echo "✗ Test $TESTS_RUN failed: expected '$2', got '$1'"
    fi
}

# Run tests
echo "Running test suite..."

# Test 1: Function returns correct value
result=$(my_function "input")
assert_equals "$result" "expected output"

# Test 2: Error handling works
result=$(my_function "")
assert_equals "$?" "1"

# Report
echo "
Tests run: $TESTS_RUN
Passed: $TESTS_PASSED
Failed: $TESTS_FAILED"

[ $TESTS_FAILED -eq 0 ]
```

## Code Organization Best Practices

### Modular Design
```sh
#!/bin/sh

# Separate concerns into functions
main() {
    validate_arguments "$@"
    setup_environment
    process_data
    cleanup
}

validate_arguments() {
    # Validation logic
}

setup_environment() {
    # Setup logic
}

process_data() {
    # Core logic
}

cleanup() {
    # Cleanup logic
}

# Single entry point
main "$@"
```

### Use Configuration Files
```sh
#!/bin/sh

# Default configuration
DEFAULT_CONFIG="/etc/myapp/config"
USER_CONFIG="$HOME/.myapp/config"

# Load configuration
load_config() {
    # System-wide config
    [ -f "$DEFAULT_CONFIG" ] && . "$DEFAULT_CONFIG"

    # User config (overrides system)
    [ -f "$USER_CONFIG" ] && . "$USER_CONFIG"

    # Environment variables (override everything)
    DATABASE="${DATABASE:-$DEFAULT_DATABASE}"
    TIMEOUT="${TIMEOUT:-$DEFAULT_TIMEOUT}"
}

# config file format:
# DEFAULT_DATABASE="localhost"
# DEFAULT_TIMEOUT=30
```

## The Hall of Shame: What Not to Do

```sh
#!/bin/sh

# DON'T: Parse ls output
for file in $(ls); do

# DON'T: Use unquoted variables
rm $file

# DON'T: Use eval with user input
eval $user_input

# DON'T: Ignore errors
cp source dest 2>/dev/null

# DON'T: Use magic numbers
sleep 86400  # What does this mean?

# DON'T: Modify IFS globally
IFS=,  # Affects everything after!

# DON'T: Use cd in scripts without checking
cd /some/dir
rm *  # What if cd failed?

# DON'T: Hardcode paths
/home/john/bin/script  # Won't work for other users

# DON'T: Store passwords in scripts
password="admin123"

# DON'T: Use recursive rm without checks
rm -rf $var/*  # What if var is empty?

# DON'T: Ignore shellcheck warnings
# shellcheck disable=all  # Living dangerously!
```

## The Hall of Fame: Patterns to Follow

```sh
#!/bin/sh

# DO: Check command availability
command -v required_command >/dev/null 2>&1 || {
    echo "required_command not found" >&2
    exit 1
}

# DO: Use meaningful exit codes
EXIT_SUCCESS=0
EXIT_BAD_ARGS=1
EXIT_FILE_NOT_FOUND=2
EXIT_PERMISSION_DENIED=3

# DO: Provide progress feedback
echo "Starting backup..." >&2
# ... do work ...
echo "Backup complete!" >&2

# DO: Use readonly for constants
readonly CONFIG_FILE="/etc/myapp.conf"

# DO: Clean up on exit
trap 'rm -f "$TEMP_FILE"' EXIT

# DO: Validate input
validate_email() {
    case "$1" in
        *@*.*) return 0 ;;
        *) return 1 ;;
    esac
}

# DO: Use functions for repeated code
log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') $*" >> "$LOG_FILE"
}

# DO: Handle signals gracefully
trap 'echo "Interrupted!"; cleanup; exit 130' INT TERM

# DO: Document complex logic
# Using binary search to find the value
# because the list is sorted and can be large
```

## Real-World Best Practices Script

```sh
#!/bin/sh
# best_practices_demo.sh - Demonstrates shell scripting best practices

set -eu

# Constants
readonly SCRIPT_NAME=$(basename "$0")
readonly SCRIPT_VERSION="1.0.0"
readonly DEFAULT_LOG_LEVEL="INFO"

# Configuration
LOG_LEVEL="${LOG_LEVEL:-$DEFAULT_LOG_LEVEL}"
DRY_RUN="${DRY_RUN:-false}"

# Logging functions
log() {
    level="$1"
    shift
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$timestamp] [$level] $*" >&2
}

log_debug() { [ "$LOG_LEVEL" = "DEBUG" ] && log "DEBUG" "$@"; }
log_info() { log "INFO" "$@"; }
log_error() { log "ERROR" "$@"; }

# Error handling
die() {
    log_error "$1"
    exit "${2:-1}"
}

# Cleanup
cleanup() {
    log_debug "Cleaning up..."
    # Remove temporary files, restore state, etc.
}

trap cleanup EXIT
trap 'die "Script interrupted" 130' INT TERM

# Input validation
validate_file() {
    file="$1"

    [ -n "$file" ] || die "No file specified" 1
    [ -e "$file" ] || die "File not found: $file" 2
    [ -r "$file" ] || die "Cannot read file: $file" 3

    log_debug "File validation passed: $file"
}

# Main function
main() {
    log_info "Starting $SCRIPT_NAME version $SCRIPT_VERSION"

    # Parse arguments
    while [ $# -gt 0 ]; do
        case "$1" in
            -h|--help)
                echo "Usage: $SCRIPT_NAME [options] file"
                exit 0
                ;;
            -v|--version)
                echo "$SCRIPT_VERSION"
                exit 0
                ;;
            -d|--debug)
                LOG_LEVEL="DEBUG"
                set -x
                ;;
            -n|--dry-run)
                DRY_RUN=true
                ;;
            -*)
                die "Unknown option: $1" 1
                ;;
            *)
                break
                ;;
        esac
        shift
    done

    # Validate input
    [ $# -eq 1 ] || die "Expected exactly one file argument" 1
    validate_file "$1"

    # Process file
    log_info "Processing file: $1"

    if [ "$DRY_RUN" = "true" ]; then
        log_info "DRY RUN - would process: $1"
    else
        # Actual processing here
        process_file "$1"
    fi

    log_info "Processing complete"
}

process_file() {
    file="$1"

    # Example processing
    line_count=$(wc -l < "$file")
    word_count=$(wc -w < "$file")

    log_info "File stats: $line_count lines, $word_count words"

    # More processing...
}

# Only run main if script is executed (not sourced)
if [ "${0##*/}" = "${SCRIPT_NAME}" ]; then
    main "$@"
fi
```

## Chapter Summary

Best practices aren't rules carved in stone—they're lessons learned from countless debugging sessions and 3 AM emergency fixes:

- **Quote everything** unless you specifically want word splitting
- **Check everything** - return values, file existence, permissions
- **Use set -eu** to fail fast and loud
- **Document your code** - future you will thank present you
- **Test your scripts** - better you find the bugs than your users
- **Keep it simple** - clever code is hard to debug
- **Be paranoid** - validate input, check assumptions, handle errors

Remember: The best script is not the one that works, but the one that continues to work when everything around it changes.

## Exercises

1. **Script Auditor**: Write a tool that checks scripts for common bad practices and suggests improvements.

2. **Template Generator**: Create a script that generates boilerplate for new scripts with best practices built in.

3. **Refactoring Practice**: Take a poorly written script and refactor it following best practices.

4. **Security Scanner**: Build a tool that scans scripts for potential security vulnerabilities.

5. **Style Guide Enforcer**: Create a linter that enforces coding standards and naming conventions.

---

*"The difference between a novice and an expert is that the expert has failed more times than the novice has tried."*