# Chapter 11: Error Handling - When Things Go Wrong

*"Error handling is like wearing a seatbelt. You hope you'll never need it, but when you do, you'll be really glad it's there."*

Welcome to the chapter about Murphy's Law: "Anything that can go wrong will go wrong." In shell scripting, this isn't pessimism—it's Tuesday. Files disappear, networks fail, disks fill up, and users input things that would make your validator cry. Let's learn how to handle these situations gracefully instead of letting our scripts explode like fireworks.

## Exit Status: The Universal Language of Success and Failure

Every command returns an exit status—a number between 0 and 255 that tells you how things went:
- **0**: Success! Everything is awesome!
- **1-255**: Failure (with different numbers meaning different things)

```sh
#!/bin/sh

# Check exit status explicitly
ls /exists
echo "Exit status: $?"  # Probably 0

ls /does-not-exist 2>/dev/null
echo "Exit status: $?"  # Probably 1 or 2

# Use exit status in conditionals
if cp source.txt dest.txt; then
    echo "Copy successful"
else
    echo "Copy failed with status $?"
fi

# Chain commands based on success
mkdir newdir && cd newdir && echo "Now in newdir"

# Continue on failure
cd /nonexistent || echo "Couldn't change directory, continuing anyway"
```

## The trap Command: Your Safety Net

The `trap` command lets you specify what happens when your script receives signals or exits:

```sh
#!/bin/sh

# Clean up on exit
cleanup() {
    echo "Cleaning up temporary files..."
    rm -f /tmp/mytempfile.*
    echo "Cleanup complete"
}

trap cleanup EXIT

# Handle interrupts (Ctrl+C)
trap 'echo "Interrupted! Cleaning up..."; cleanup; exit 130' INT TERM

# Create temp files (they'll be cleaned up automatically)
touch /tmp/mytempfile.$$

# Ignore signals (dangerous!)
trap '' HUP  # Ignore hangup signal

# Reset traps
trap - EXIT  # Remove EXIT trap
```

### Common Signals to Trap
```sh
#!/bin/sh

# Signal reference
show_signals() {
    cat << EOF
Common signals:
  HUP  (1)  - Hangup
  INT  (2)  - Interrupt (Ctrl+C)
  QUIT (3)  - Quit (Ctrl+\)
  TERM (15) - Terminate (default for kill command)
  EXIT      - Script exit (not a real signal)
  ERR       - Command error (Bash only, not POSIX)
  DEBUG     - Before each command (Bash only)
EOF
}

# Comprehensive trap setup
trap 'echo "Hangup received"' HUP
trap 'echo "Interrupted"; exit 130' INT
trap 'echo "Quit signal"; exit 131' QUIT
trap 'echo "Terminated"; exit 143' TERM
trap 'echo "Exiting normally"' EXIT
```

## Defensive Programming: Expect the Unexpected

### The set Command: Your Best Friend
```sh
#!/bin/sh

# Exit on error (errexit)
set -e
false  # Script exits here
echo "This never runs"

# But be careful with pipelines
set -e
false | true  # Doesn't exit! (exit status from last command)

# Exit on undefined variable (nounset)
set -u
echo "$UNDEFINED_VAR"  # Script exits here

# Show commands as they execute (xtrace)
set -x
echo "This command is shown"
name="Alice"
echo "Hello, $name"
set +x  # Turn off

# Combine options
set -eu  # Exit on error and undefined variables
set -eux # Also show commands

# Using in shebang
#!/bin/sh -eu
# Script starts with these options
```

### Checking Prerequisites
```sh
#!/bin/sh

# Check for required commands
check_requirements() {
    missing=""
    for cmd in git curl jq; do
        if ! command -v "$cmd" >/dev/null 2>&1; then
            missing="$missing $cmd"
        fi
    done

    if [ -n "$missing" ]; then
        echo "Error: Required commands not found:$missing" >&2
        echo "Please install missing commands and try again." >&2
        exit 1
    fi
}

# Check for required files
check_files() {
    for file in config.ini data.csv template.html; do
        if [ ! -f "$file" ]; then
            echo "Error: Required file not found: $file" >&2
            exit 1
        fi
    done
}

# Check for write permissions
check_permissions() {
    if [ ! -w "$target_dir" ]; then
        echo "Error: No write permission for $target_dir" >&2
        exit 1
    fi
}
```

## Error Messages: Communicating Problems

### Writing Good Error Messages
```sh
#!/bin/sh

# Bad error message
echo "Error!"  # What error? Where? Why?

# Good error message
echo "Error: Cannot read file '/etc/config.ini': Permission denied" >&2

# Excellent error message with context
error() {
    echo "Error in $0 at line $1: $2" >&2
    exit "${3:-1}"
}

# Usage
[ -f "$file" ] || error $LINENO "File not found: $file" 2

# Function for consistent error reporting
report_error() {
    local exit_code=$1
    shift
    echo "ERROR: $*" >&2
    echo "  Script: $0" >&2
    echo "  Time: $(date '+%Y-%m-%d %H:%M:%S')" >&2
    echo "  Exit Code: $exit_code" >&2
    exit "$exit_code"
}
```

## Input Validation: Trust No One

```sh
#!/bin/sh

# Validate number input
validate_number() {
    case "$1" in
        ''|*[!0-9]*)
            echo "Error: '$1' is not a valid number" >&2
            return 1
            ;;
        *)
            return 0
            ;;
    esac
}

# Validate file path (no directory traversal)
validate_path() {
    case "$1" in
        *..*)
            echo "Error: Path cannot contain '..'" >&2
            return 1
            ;;
        /*)
            echo "Error: Absolute paths not allowed" >&2
            return 1
            ;;
        *)
            return 0
            ;;
    esac
}

# Validate email
validate_email() {
    case "$1" in
        *@*.*) return 0 ;;
        *)
            echo "Error: Invalid email format" >&2
            return 1
            ;;
    esac
}

# Sanitize input for safety
sanitize_input() {
    # Remove potentially dangerous characters
    echo "$1" | tr -d '\r\n\t;<>|&$`\\'
}
```

## Retry Logic: If at First You Don't Succeed

```sh
#!/bin/sh

# Simple retry
retry() {
    max_attempts="${1:-3}"
    delay="${2:-1}"
    shift 2
    attempt=1

    until "$@"; do
        exit_code=$?
        attempt=$((attempt + 1))

        if [ "$attempt" -gt "$max_attempts" ]; then
            echo "Failed after $max_attempts attempts" >&2
            return $exit_code
        fi

        echo "Attempt $attempt/$max_attempts failed, retrying in ${delay}s..." >&2
        sleep "$delay"
    done
}

# Usage
retry 5 2 curl -O https://example.com/file.zip

# Exponential backoff
retry_with_backoff() {
    max_attempts="${1:-3}"
    shift
    attempt=1
    delay=1

    until "$@"; do
        exit_code=$?
        attempt=$((attempt + 1))

        if [ "$attempt" -gt "$max_attempts" ]; then
            echo "Failed after $max_attempts attempts" >&2
            return $exit_code
        fi

        echo "Attempt $attempt failed, retrying in ${delay}s..." >&2
        sleep "$delay"
        delay=$((delay * 2))  # Double the delay
    done
}
```

## Logging: The Black Box Recorder

```sh
#!/bin/sh

# Simple logging
LOG_FILE="${LOG_FILE:-/var/log/myscript.log}"
LOG_LEVEL="${LOG_LEVEL:-INFO}"

log() {
    level="$1"
    shift
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')

    # Check log level
    case "$LOG_LEVEL" in
        ERROR)
            [ "$level" != "ERROR" ] && return
            ;;
        WARN)
            [ "$level" = "DEBUG" ] || [ "$level" = "INFO" ] && return
            ;;
        INFO)
            [ "$level" = "DEBUG" ] && return
            ;;
    esac

    # Log to file and optionally stderr
    message="[$timestamp] [$level] $*"
    echo "$message" >> "$LOG_FILE"

    # Also print errors to stderr
    [ "$level" = "ERROR" ] && echo "$message" >&2
}

# Usage
log INFO "Script started"
log DEBUG "Variable x = $x"
log WARN "File not found, using default"
log ERROR "Critical failure!"

# Advanced logging with rotation
setup_logging() {
    LOG_DIR="/var/log/myapp"
    LOG_FILE="$LOG_DIR/app-$(date +%Y%m%d).log"
    MAX_LOG_SIZE=$((10 * 1024 * 1024))  # 10MB
    MAX_LOG_FILES=7

    # Create log directory
    mkdir -p "$LOG_DIR"

    # Rotate if needed
    if [ -f "$LOG_FILE" ]; then
        size=$(wc -c < "$LOG_FILE")
        if [ "$size" -gt "$MAX_LOG_SIZE" ]; then
            mv "$LOG_FILE" "$LOG_FILE.$(date +%H%M%S)"

            # Clean old logs
            find "$LOG_DIR" -name "app-*.log.*" -mtime +$MAX_LOG_FILES -delete
        fi
    fi
}
```

## Timeout Handling: Don't Wait Forever

```sh
#!/bin/sh

# Simple timeout using background process
timeout_command() {
    timeout=$1
    shift

    "$@" &
    pid=$!

    # Start timeout killer in background
    (sleep "$timeout" && kill -TERM "$pid" 2>/dev/null) &
    timeout_pid=$!

    # Wait for command to finish
    if wait "$pid" 2>/dev/null; then
        kill -TERM "$timeout_pid" 2>/dev/null
        wait "$timeout_pid" 2>/dev/null
        return 0
    else
        return 1
    fi
}

# Usage
if timeout_command 5 long_running_command; then
    echo "Command completed"
else
    echo "Command timed out or failed"
fi

# Using external timeout command (if available)
if command -v timeout >/dev/null 2>&1; then
    timeout 10 slow_command
else
    echo "Warning: timeout command not available"
fi
```

## Atomic Operations: All or Nothing

```sh
#!/bin/sh

# Atomic file write
atomic_write() {
    file="$1"
    temp_file=$(mktemp "${file}.XXXXXX")

    # Write to temp file
    cat > "$temp_file"

    # Atomic move
    if [ -s "$temp_file" ]; then
        mv -f "$temp_file" "$file"
    else
        echo "Error: No data written" >&2
        rm -f "$temp_file"
        return 1
    fi
}

# Atomic directory update
atomic_deploy() {
    target_dir="$1"
    new_dir="${target_dir}.new"
    old_dir="${target_dir}.old"

    # Prepare new version
    rm -rf "$new_dir"
    cp -r source_dir "$new_dir"

    # Atomic swap
    if [ -d "$target_dir" ]; then
        mv "$target_dir" "$old_dir"
    fi
    mv "$new_dir" "$target_dir"

    # Clean up old version
    rm -rf "$old_dir"
}
```

## Error Recovery Strategies

```sh
#!/bin/sh

# Checkpoint and rollback
checkpoint_file="/tmp/checkpoint.$$"

save_checkpoint() {
    echo "$1" > "$checkpoint_file"
}

restore_checkpoint() {
    if [ -f "$checkpoint_file" ]; then
        checkpoint=$(cat "$checkpoint_file")
        echo "Restoring from checkpoint: $checkpoint"
        # Restoration logic here
    fi
}

# Note: ERR trap is bash-specific, not POSIX
# For POSIX, use:
trap restore_checkpoint EXIT
# And check command success explicitly

# Transaction-like operations
begin_transaction() {
    TRANSACTION_DIR=$(mktemp -d)
    export TRANSACTION_DIR
}

commit_transaction() {
    # Move transaction results to final location
    if [ -d "$TRANSACTION_DIR" ]; then
        mv "$TRANSACTION_DIR"/* "$target_dir"/
        rm -rf "$TRANSACTION_DIR"
    fi
}

rollback_transaction() {
    # Discard transaction
    rm -rf "$TRANSACTION_DIR"
}

# Usage
begin_transaction
# Note: ERR trap is bash-specific
# trap rollback_transaction ERR  # Bash only

# POSIX alternative:
trap rollback_transaction EXIT

# Do work in transaction
echo "data" > "$TRANSACTION_DIR/file.txt"

# If we get here, commit
commit_transaction
trap - EXIT  # Clear the rollback trap
```

## Real-World Script: Robust Backup System

```sh
#!/bin/sh
# robust_backup.sh - Production-ready backup script with error handling

set -eu  # Exit on error, undefined variable

# Configuration
BACKUP_SOURCE="${1:-/important/data}"
BACKUP_DEST="${2:-/backups}"
RETENTION_DAYS="${RETENTION_DAYS:-7}"
LOG_FILE="/var/log/backup.log"
EMAIL_ON_ERROR="${EMAIL_ON_ERROR:-admin@example.com}"
MAX_RETRIES=3

# Logging
log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') [$1] $2" | tee -a "$LOG_FILE"
}

error_exit() {
    log "ERROR" "$1"
    [ -n "$EMAIL_ON_ERROR" ] && echo "$1" | mail -s "Backup Error" "$EMAIL_ON_ERROR"
    exit "${2:-1}"
}

# Cleanup on exit
cleanup() {
    if [ -n "${temp_dir:-}" ] && [ -d "$temp_dir" ]; then
        log "INFO" "Cleaning up temporary files"
        rm -rf "$temp_dir"
    fi
}

trap cleanup EXIT
trap 'error_exit "Script interrupted" 130' INT TERM

# Pre-flight checks
log "INFO" "Starting backup of $BACKUP_SOURCE to $BACKUP_DEST"

# Check source
[ -d "$BACKUP_SOURCE" ] || error_exit "Source directory not found: $BACKUP_SOURCE" 2
[ -r "$BACKUP_SOURCE" ] || error_exit "Cannot read source: $BACKUP_SOURCE" 2

# Check destination
mkdir -p "$BACKUP_DEST" || error_exit "Cannot create backup directory: $BACKUP_DEST" 3
[ -w "$BACKUP_DEST" ] || error_exit "Cannot write to destination: $BACKUP_DEST" 3

# Check space
available_space=$(df "$BACKUP_DEST" | awk 'NR==2 {print $4}')
needed_space=$(du -s "$BACKUP_SOURCE" | awk '{print $1}')

if [ "$available_space" -lt "$needed_space" ]; then
    error_exit "Insufficient space. Need $needed_space KB, have $available_space KB" 4
fi

# Create backup with retry
backup_name="backup-$(date +%Y%m%d-%H%M%S).tar.gz"
temp_dir=$(mktemp -d)
temp_backup="$temp_dir/$backup_name"

attempt=1
while [ "$attempt" -le "$MAX_RETRIES" ]; do
    log "INFO" "Backup attempt $attempt/$MAX_RETRIES"

    if tar czf "$temp_backup" -C "$(dirname "$BACKUP_SOURCE")" "$(basename "$BACKUP_SOURCE")" 2>/dev/null; then
        log "INFO" "Backup created successfully"
        break
    else
        log "WARN" "Backup attempt $attempt failed"
        attempt=$((attempt + 1))

        if [ "$attempt" -gt "$MAX_RETRIES" ]; then
            error_exit "Backup failed after $MAX_RETRIES attempts" 5
        fi

        sleep 5
    fi
done

# Verify backup
log "INFO" "Verifying backup integrity"
if ! tar tzf "$temp_backup" >/dev/null 2>&1; then
    error_exit "Backup verification failed" 6
fi

# Move to final location
mv "$temp_backup" "$BACKUP_DEST/$backup_name" || error_exit "Failed to move backup to destination" 7

# Clean old backups
log "INFO" "Cleaning backups older than $RETENTION_DAYS days"
find "$BACKUP_DEST" -name "backup-*.tar.gz" -mtime "+$RETENTION_DAYS" -delete

# Success report
size=$(du -h "$BACKUP_DEST/$backup_name" | cut -f1)
log "INFO" "Backup completed successfully: $backup_name ($size)"

# Optional: Send success notification
[ -n "$EMAIL_ON_ERROR" ] && echo "Backup successful: $backup_name ($size)" |
    mail -s "Backup Success" "$EMAIL_ON_ERROR"

exit 0
```

## Error Handling Patterns

### The Guard Pattern
```sh
#!/bin/sh

process_file() {
    file="$1"

    # Guards - check prerequisites first
    [ -n "$file" ] || return 1
    [ -f "$file" ] || return 2
    [ -r "$file" ] || return 3
    [ -s "$file" ] || return 4

    # Main logic (only if all guards pass)
    # Process the file
    cat "$file" | process_data
}
```

### The Circuit Breaker Pattern
```sh
#!/bin/sh

# Prevent cascading failures
circuit_breaker() {
    failure_threshold=5
    failure_count=0
    circuit_state="closed"  # closed, open, half-open

    while true; do
        case "$circuit_state" in
            closed)
                if try_operation; then
                    failure_count=0
                else
                    failure_count=$((failure_count + 1))
                    if [ "$failure_count" -ge "$failure_threshold" ]; then
                        circuit_state="open"
                        echo "Circuit breaker opened after $failure_count failures"
                    fi
                fi
                ;;
            open)
                echo "Circuit open, skipping operation"
                sleep 30  # Wait before trying again
                circuit_state="half-open"
                ;;
            half-open)
                if try_operation; then
                    circuit_state="closed"
                    failure_count=0
                    echo "Circuit breaker reset"
                else
                    circuit_state="open"
                fi
                ;;
        esac

        sleep 1
    done
}
```

## Chapter Summary

Error handling separates professional scripts from amateur hour. Remember:

- **Exit status** is the universal success/failure indicator
- **trap** catches signals and cleans up messes
- **set -eu** makes scripts fail fast and loud
- **Validate everything** - trust no input, file, or assumption
- **Log errors** for debugging and audit trails
- **Retry with backoff** for transient failures
- **Use atomic operations** to prevent partial updates
- **Clean up always** - temp files don't clean themselves

Good error handling is like insurance—it seems unnecessary until everything goes wrong. Then it's the only thing standing between you and a 3 AM phone call.

## Exercises

1. **Retry Wrapper**: Create a universal retry function with configurable attempts, delays, and backoff strategies.

2. **Health Monitor**: Build a script that monitors system health and implements circuit breakers for failing services.

3. **Backup Validator**: Write a backup script that verifies backups, tests restoration, and reports issues.

4. **Error Logger**: Create a comprehensive logging system with levels, rotation, and remote logging capability.

5. **Transaction Manager**: Implement a transaction system that ensures operations either complete fully or roll back entirely.

---

*"There are two types of scripts: those that handle errors and those that are errors waiting to happen."*