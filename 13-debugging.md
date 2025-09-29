# Chapter 13: Debugging - Finding the Gremlins

*"Debugging is like being the detective in a crime movie where you're also the murderer."*

Welcome to the chapter where we hunt down the bugs you created! Debugging shell scripts is a unique adventure—there's no IDE with breakpoints, no stack traces (usually), and error messages that range from cryptic to completely misleading. It's like solving a mystery where the clues are written in ancient runes and the suspect is wearing an invisibility cloak.

## The set Command: Your X-Ray Vision

The `set` command is your primary debugging tool, like a Swiss Army knife for shell script troubleshooting:

```sh
#!/bin/sh

# set -x: Trace mode (xtrace) - Shows commands as they execute
set -x
name="Alice"
echo "Hello, $name"
set +x  # Turn off trace

# set -v: Verbose mode - Shows lines as they're read
set -v
echo "This line is shown before execution"
set +v

# set -e: Exit on error
set -e
false  # Script exits here
echo "Never reached"

# set -u: Error on undefined variables
set -u
echo "$UNDEFINED"  # Error!

# Combine them all for maximum debugging
set -eux

# Or use in the shebang
#!/bin/sh -x
```

### Advanced set Options
```sh
#!/bin/sh

# set -f: Disable globbing (useful for debugging wildcards)
set -f
echo *  # Prints literal asterisk
set +f

# set -n: Read commands but don't execute (syntax check)
set -n
echo "This is read but not executed"
# Useful for checking syntax: sh -n script.sh

# set -o pipefail: Pipeline fails if any command fails (Bash/not POSIX)
# set -o pipefail
# false | true  # Would return 1 instead of 0

# Show current options
set -o  # Show all options
echo $-  # Show active single-letter options
```

## Debug Output Techniques

### Strategic echo/printf Debugging
```sh
#!/bin/sh

# Debug function
debug() {
    [ "${DEBUG:-0}" -eq 1 ] && echo "DEBUG: $*" >&2
}

# Usage
DEBUG=1  # Enable debugging
debug "Starting processing"
debug "Variable x = $x"
debug "Function returned: $result"

# Conditional debug output
debug_var() {
    [ "${DEBUG:-0}" -eq 1 ] || return
    var_name="$1"
    eval "var_value=\"\$$var_name\""
    printf "DEBUG: %s = '%s'\n" "$var_name" "$var_value" >&2
}

# Usage
name="Alice"
debug_var name

# Debug levels
log_debug() {
    [ "${DEBUG_LEVEL:-0}" -ge 3 ] && echo "[DEBUG] $*" >&2
}

log_info() {
    [ "${DEBUG_LEVEL:-0}" -ge 2 ] && echo "[INFO] $*" >&2
}

log_error() {
    [ "${DEBUG_LEVEL:-0}" -ge 1 ] && echo "[ERROR] $*" >&2
}
```

### Tracing Function Calls
```sh
#!/bin/sh

# Function tracer
trace() {
    echo ">>> Entering: $* <<<" >&2
    "$@"
    local result=$?
    echo ">>> Exiting: $* (status: $result) <<<" >&2
    return $result
}

# Usage
my_function() {
    echo "Doing work..."
    return 0
}

trace my_function arg1 arg2

# Automatic function tracing
if [ "${TRACE:-0}" -eq 1 ]; then
    for func in $(grep '^[a-zA-Z_][a-zA-Z0-9_]*()' "$0" | sed 's/().*//'); do
        eval "original_$func=\$(declare -f $func)"
        eval "$func() { echo \">>> $func \$*\" >&2; original_$func \"\$@\"; }"
    done
fi
```

## The PS4 Prompt: Customizing Trace Output

```sh
#!/bin/sh

# Default PS4 shows '+ '
set -x
echo "Default trace"

# Customize PS4 for better debugging
PS4='+ ${LINENO}: '
echo "Shows line number"

# More detailed PS4
PS4='+ $(date "+%H:%M:%S") ${LINENO}: '
echo "Shows timestamp and line"

# Full debug info (bash-specific variables)
# Note: BASH_SOURCE and FUNCNAME are bash-only
PS4='+ [${BASH_SOURCE:-$0}:${LINENO}:${FUNCNAME[0]:-main}] '
echo "Shows file, line, and function (bash only)"

# Color-coded PS4 (if terminal supports it)
PS4='\033[33m+ ${LINENO}: \033[0m'
echo "Yellow trace output"
```

## Common Debugging Patterns

### The Binary Search Debug
```sh
#!/bin/sh

# When script fails somewhere in the middle
debug_binary_search() {
    echo "=== CHECKPOINT 1 ===" >&2
    # First half of code

    echo "=== CHECKPOINT 2 ===" >&2
    # Second quarter of code

    echo "=== CHECKPOINT 3 ===" >&2
    # Third quarter of code

    echo "=== CHECKPOINT 4 ===" >&2
    # Last quarter of code
}

# Narrow down the problem area by moving checkpoints
```

### Variable Dump
```sh
#!/bin/sh

# Dump all variables
dump_vars() {
    echo "=== Variable Dump ===" >&2
    set | grep -v '^_' | sort >&2
    echo "===================" >&2
}

# Dump specific variables
dump_important_vars() {
    for var in PATH HOME USER PWD SHELL; do
        eval "echo \"$var = \$$var\"" >&2
    done
}

# Watch variable changes
watch_var() {
    var_name="$1"
    eval "old_value=\"\$$var_name\""

    while true; do
        eval "new_value=\"\$$var_name\""
        if [ "$old_value" != "$new_value" ]; then
            echo "Variable $var_name changed: '$old_value' -> '$new_value'" >&2
            old_value="$new_value"
        fi
        sleep 0.1
    done
}
```

### Command Wrapper for Debugging
```sh
#!/bin/sh

# Wrap commands to debug them
debug_cmd() {
    echo "Executing: $*" >&2
    echo "  In directory: $(pwd)" >&2
    echo "  As user: $(whoami)" >&2

    # Run command and capture output
    output=$("$@" 2>&1)
    result=$?

    echo "  Exit code: $result" >&2
    echo "  Output: $output" >&2

    # Re-output for pipeline
    echo "$output"
    return $result
}

# Usage
result=$(debug_cmd ls -la /tmp)
```

## Debugging Tools and Techniques

### Using trap for Debugging
```sh
#!/bin/sh

# Debug trap - show every command (Bash specific)
# trap 'echo "Line $LINENO: $BASH_COMMAND"' DEBUG

# Error trap - catch failures (Note: ERR trap is bash-specific, not POSIX)
# For POSIX, check $? after each command or use set -e
error_handler() {
    echo "Error on line $1" >&2
    echo "Last command: $2" >&2
    exit 1
}

# This is bash-specific:
# trap 'error_handler $LINENO "$BASH_COMMAND"' ERR

# POSIX alternative - check after commands:
command || error_handler $LINENO "command"

# Exit trap - always runs
cleanup_debug() {
    echo "Script exiting..." >&2
    echo "Final exit code: $?" >&2
    # Dump state
    dump_vars
}

trap cleanup_debug EXIT
```

### Creating Debug Logs
```sh
#!/bin/sh

# Redirect all output to log file
DEBUG_LOG="/tmp/debug_$$.log"
exec 3>&1 4>&2  # Save stdout and stderr
exec 1>"$DEBUG_LOG" 2>&1  # Redirect to log

# Enable tracing to log
set -x

# Your script here
echo "This goes to log"

# Restore output
exec 1>&3 2>&4

echo "Check debug log at: $DEBUG_LOG"
```

### Interactive Debugging
```sh
#!/bin/sh

# Pause for debugging
debug_pause() {
    echo "=== DEBUG PAUSE ===" >&2
    echo "Press Enter to continue, or type command to execute:" >&2
    while read -r cmd; do
        case "$cmd" in
            "") break ;;
            vars) set | less ;;
            pwd) pwd ;;
            *) eval "$cmd" ;;
        esac
        echo "Next command (empty to continue):" >&2
    done
}

# Conditional breakpoint
breakpoint() {
    condition="$1"
    if eval "$condition"; then
        echo "Breakpoint hit: $condition" >&2
        debug_pause
    fi
}

# Usage
x=10
breakpoint '[ $x -gt 5 ]'
```

## Common Bugs and How to Find Them

### The Unquoted Variable Bug
```sh
#!/bin/sh

# Bug: Word splitting
file="my file.txt"
rm $file  # Tries to remove "my" and "file.txt"

# Debug technique
set -x  # Shows: + rm my file.txt
rm $file

# Fix
rm "$file"  # Shows: + rm 'my file.txt'
```

### The Globbing Surprise
```sh
#!/bin/sh

# Bug: Unexpected globbing
pattern="*.txt"
if [ $pattern = "*.txt" ]; then  # Expands!

# Debug technique
set -x
set -f  # Disable globbing temporarily
if [ $pattern = "*.txt" ]; then

# Fix
if [ "$pattern" = "*.txt" ]; then
```

### The Pipeline Exit Status Bug
```sh
#!/bin/sh

# Bug: Only gets last command's exit status
false | true
echo $?  # 0, not 1!

# Debug technique
set -x
false | true
echo "Pipeline status: $?"

# Fix (not POSIX)
# set -o pipefail  # Bash only

# POSIX workaround
if ! command1 | command2; then
    echo "Pipeline failed"
fi
```

## Advanced Debugging Strategies

### Debugging Loops
```sh
#!/bin/sh

# Debug loops with counters
debug_loop() {
    counter=0
    for item in "$@"; do
        counter=$((counter + 1))
        echo "Loop iteration $counter: processing '$item'" >&2

        # Your processing here
        process_item "$item"

        # Check loop health
        if [ $counter -gt 1000 ]; then
            echo "ERROR: Loop runaway detected!" >&2
            break
        fi
    done
}

# Debug infinite loops
timeout_loop() {
    start_time=$(date +%s)
    max_duration=60

    while condition; do
        current_time=$(date +%s)
        elapsed=$((current_time - start_time))

        if [ $elapsed -gt $max_duration ]; then
            echo "Loop timeout after ${elapsed}s" >&2
            break
        fi

        # Your work here
    done
}
```

### Debugging Pipelines
```sh
#!/bin/sh

# Debug each stage of a pipeline
debug_pipeline() {
    echo "=== Pipeline Debug ===" >&2

    # Stage 1
    echo "Stage 1: input" >&2
    cat input.txt | tee /tmp/stage1.txt |

    # Stage 2
    ( echo "Stage 2: grep" >&2; grep "pattern" ) | tee /tmp/stage2.txt |

    # Stage 3
    ( echo "Stage 3: sort" >&2; sort ) | tee /tmp/stage3.txt |

    # Stage 4
    ( echo "Stage 4: uniq" >&2; uniq ) > output.txt

    echo "Pipeline complete. Check /tmp/stage*.txt for intermediate results" >&2
}
```

### Performance Debugging
```sh
#!/bin/sh

# Time individual parts
time_it() {
    label="$1"
    shift
    start=$(date +%s)
    "$@"
    result=$?
    end=$(date +%s)
    duration=$((end - start))
    echo "Timing: $label took ${duration}s" >&2
    return $result
}

# Usage
time_it "Database query" run_query
time_it "File processing" process_files

# Profile script sections
profile_script() {
    PS4='+ $(date "+%s.%N") ${LINENO}: '
    set -x
    # Your script here
    set +x

    # Process the output to find slow parts
}
```

## Real-World Debugging Script

```sh
#!/bin/sh
# debug_helper.sh - Comprehensive debugging toolkit

# Configuration
DEBUG_MODE="${DEBUG:-0}"
DEBUG_LOG="${DEBUG_LOG:-/tmp/debug_$$.log}"
BREAKPOINTS="${BREAKPOINTS:-}"

# Initialize debugging
init_debug() {
    if [ "$DEBUG_MODE" -eq 0 ]; then
        return
    fi

    # Set up debug log
    exec 3>&1 4>&2
    exec 1> >(tee -a "$DEBUG_LOG")
    exec 2> >(tee -a "$DEBUG_LOG" >&2)

    # Enable tracing
    case "$DEBUG_MODE" in
        1) set -x ;;
        2) set -xv ;;
        3) set -xveu ;;
    esac

    # Custom PS4
    PS4='+ [${SECONDS}s] ${LINENO}: '

    echo "=== Debug session started $(date) ===" >&2
    echo "PID: $$" >&2
    echo "Script: $0" >&2
    echo "Arguments: $*" >&2
    echo "PWD: $(pwd)" >&2
    echo "User: $(whoami)" >&2
}

# Debug output
debug() {
    [ "$DEBUG_MODE" -ge 1 ] && echo "[DEBUG] $*" >&2
}

# Variable watcher
watch() {
    var="$1"
    eval "value=\"\$$var\""
    debug "Watch: $var = '$value'"
}

# Assertion
assert() {
    condition="$1"
    message="${2:-Assertion failed: $condition}"

    if ! eval "$condition"; then
        echo "ASSERTION FAILED: $message" >&2
        echo "Condition: $condition" >&2
        echo "Line: ${BASH_LINENO[0]:-unknown}" >&2
        echo "Function: ${FUNCNAME[1]:-main}" >&2

        # Dump state
        echo "=== State dump ===" >&2
        set | grep -v '^_' >&2

        exit 99
    fi
}

# Breakpoint
breakpoint() {
    point="${1:-BP}"

    if echo "$BREAKPOINTS" | grep -q "$point"; then
        echo "=== Breakpoint: $point ===" >&2
        echo "Enter commands (empty line to continue):" >&2

        while IFS= read -r cmd; do
            [ -z "$cmd" ] && break
            eval "$cmd"
        done
    fi
}

# Stack trace (simulated)
stack_trace() {
    echo "=== Stack Trace ===" >&2
    local frame=0
    while caller $frame; do
        ((frame++))
    done | while read line func file; do
        echo "  at $func ($file:$line)" >&2
    done
}

# Error handler
on_error() {
    echo "=== ERROR DETECTED ===" >&2
    echo "Exit code: $?" >&2
    echo "Last command: ${BASH_COMMAND:-unknown}" >&2
    stack_trace
    exit 1
}

# Set up error trap (bash-specific)
# trap on_error ERR  # Not POSIX

# POSIX alternative: Use set -e or check each command

# Cleanup
cleanup_debug() {
    echo "=== Debug session ended $(date) ===" >&2
    echo "Debug log: $DEBUG_LOG" >&2

    # Restore file descriptors
    exec 1>&3 2>&4
}

trap cleanup_debug EXIT

# Example usage
main() {
    init_debug "$@"

    debug "Starting main function"
    watch PATH

    x=10
    assert '[ $x -eq 10 ]' "x should be 10"

    breakpoint "main_start"

    # Your actual script here
    process_data

    debug "Main function complete"
}

process_data() {
    debug "Processing data"

    # Simulate work
    for i in 1 2 3; do
        debug "Processing item $i"
        sleep 1
    done

    debug "Data processing complete"
}

# Run if executed directly
if [ "${BASH_SOURCE[0]}" = "${0}" ]; then
    main "$@"
fi
```

## Debugging Checklist

```sh
#!/bin/sh

debugging_checklist() {
    cat << 'EOF'
Shell Script Debugging Checklist
================================

Before Debugging:
[ ] Is the shebang correct?
[ ] Are file permissions correct (executable)?
[ ] Are line endings correct (LF not CRLF)?

Quick Checks:
[ ] Run with sh -n script.sh (syntax check)
[ ] Run with sh -x script.sh (trace mode)
[ ] Check for unquoted variables
[ ] Check for unset variables (set -u)

Common Issues:
[ ] Word splitting in unquoted variables
[ ] Globbing in unquoted patterns
[ ] Wrong comparison operators (= vs -eq)
[ ] Missing spaces in [ ] tests
[ ] Pipeline exit status
[ ] Variable scope issues
[ ] Path problems

Debugging Tools:
[ ] set -x (trace execution)
[ ] set -e (exit on error)
[ ] set -u (error on undefined)
[ ] echo/printf debugging
[ ] trap ERR/EXIT handlers
[ ] Custom debug functions

Advanced Techniques:
[ ] Binary search with checkpoints
[ ] Variable watching
[ ] Command wrapping
[ ] Pipeline stage debugging
[ ] Interactive breakpoints
[ ] Debug logging

Questions to Ask:
- What did I expect to happen?
- What actually happened?
- What's the simplest test case that reproduces it?
- Have I checked all assumptions?
- Am I debugging the right version?
EOF
}
```

## Chapter Summary

Debugging shell scripts requires patience, systematic thinking, and the right tools:

- **set -x is your friend** - Use it liberally
- **Strategic output** - Add debug messages at key points
- **Check assumptions** - Verify variables, files, and conditions
- **Use traps** - Catch errors and unexpected exits
- **Binary search** - Narrow down problem areas systematically
- **Log everything** - When in doubt, write it out
- **Test incrementally** - Debug small pieces, not entire scripts

Remember: Every bug is a lesson in disguise. The more you debug, the better you'll become at writing bug-free code in the first place. Or at least, bugs that are more interesting.

## Exercises

1. **Debug Logger**: Create a comprehensive logging system with levels, timestamps, and file rotation.

2. **Script Profiler**: Build a tool that profiles script execution and identifies performance bottlenecks.

3. **Interactive Debugger**: Write a simple interactive debugger for shell scripts with breakpoints and variable inspection.

4. **Error Reporter**: Create a system that captures and reports script errors with full context and state information.

5. **Test Framework**: Build a testing framework for shell scripts with assertions and test reporting.

---

*"The best debugger is still a good night's sleep and a fresh cup of coffee. The second best is set -x."*