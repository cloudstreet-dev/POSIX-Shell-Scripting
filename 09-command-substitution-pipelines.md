# Chapter 9: Command Substitution and Pipelines

*"Unix is user-friendly. It's just very selective about who its friends are."*

Welcome to the chapter where commands have babies and data flows like water through pipes! Command substitution lets you capture command output and use it as data, while pipelines let you chain commands together like a data processing assembly line. Together, they're the peanut butter and jelly of shell scripting—each good alone, but magical together.

## Command Substitution: Commands Within Commands

Command substitution is like Inception for shell commands—you run a command inside another command, and use its output as part of the outer command. It's commands all the way down!

### The Modern Way: $()
```sh
#!/bin/sh

# Basic command substitution
current_date=$(date)
echo "Today is $current_date"

# Nested command substitution (yes, you can!)
file_count=$(echo "You have $(ls | wc -l) files")
echo "$file_count"

# Using in variable assignment
hostname=$(hostname)
kernel=$(uname -r)
greeting="Welcome to $hostname running kernel $kernel"

# In conditionals
if [ "$(whoami)" = "root" ]; then
    echo "With great power comes great responsibility"
fi

# Multiple lines work too
system_info=$(
    echo "Hostname: $(hostname)"
    echo "Kernel: $(uname -r)"
    echo "Uptime: $(uptime)"
)
echo "$system_info"
```

### The Old Way: Backticks `
```sh
#!/bin/sh

# Backticks also work but are harder to read and nest
current_date=`date`
echo "Today is $current_date"

# Nesting with backticks is painful
# Don't do this:
result=`echo \`ls | wc -l\` files`  # Escape nightmare!

# Do this instead:
result=$(echo $(ls | wc -l) files)  # Much cleaner
```

**Pro tip**: Always use `$()` instead of backticks. Your eyes and your colleagues will thank you.

## Pipelines: The Unix Philosophy in Action

Pipelines connect the stdout of one command to the stdin of another. It's like a digital assembly line where each worker (command) does one thing well:

```sh
#!/bin/sh

# Basic pipeline
cat file.txt | grep "error" | wc -l

# Multi-stage pipeline
ps aux | grep httpd | grep -v grep | awk '{print $2}' | xargs kill

# Pipeline with redirection
ls -la | tee directory_list.txt | grep "^d" > directories.txt
```

### How Pipelines Work

When you create a pipeline, the shell:
1. Creates a pipe (a buffer in memory)
2. Forks processes for each command
3. Connects stdout of command N to stdin of command N+1
4. Runs all commands simultaneously

```sh
#!/bin/sh

# This demonstrates pipeline buffering
# All three commands run at the same time!
(echo "Starting sleep"; sleep 5; echo "Done sleeping") |
(echo "Starting cat"; cat; echo "Done with cat") |
(echo "Starting wc"; wc -l; echo "Done with wc")
```

## The Power of Combining Both

Command substitution and pipelines together are unstoppable:

```sh
#!/bin/sh

# Count errors in the most recent log file
error_count=$(ls -t *.log | head -1 | xargs grep -c "ERROR")
echo "Latest log has $error_count errors"

# Find the largest file in a directory
largest=$(ls -la | grep "^-" | sort -k5 -n | tail -1 | awk '{print $9}')
echo "Largest file: $largest"

# Get the process using the most memory
memory_hog=$(ps aux | sort -k4 -rn | head -2 | tail -1 | awk '{print $11}')
echo "Memory hog: $memory_hog"
```

## Common Pipeline Commands

### The Magnificent Seven

1. **grep** - The searcher
```sh
# Find lines containing pattern
cat log.txt | grep "ERROR"

# Inverse match
ps aux | grep -v "grep"

# Count matches
grep -c "TODO" *.sh
```

2. **sed** - The editor
```sh
# Replace text
echo "Hello World" | sed 's/World/Universe/'

# Delete lines
cat file.txt | sed '/^#/d'  # Remove comments

# Multiple operations
echo "hello" | sed 's/h/H/; s/o/0/g'  # Hell0
```

3. **awk** - The data extractor
```sh
# Print specific fields
ls -l | awk '{print $9, $5}'  # filename and size

# Sum a column
cat numbers.txt | awk '{sum += $1} END {print sum}'

# Conditional processing
ps aux | awk '$3 > 50 {print $11}'  # High CPU processes
```

4. **sort** - The organizer
```sh
# Alphabetical sort
cat names.txt | sort

# Numerical sort
cat numbers.txt | sort -n

# Reverse sort
ls -la | sort -k5 -rn  # Sort by size, descending
```

5. **uniq** - The de-duplicator
```sh
# Remove consecutive duplicates
cat file.txt | sort | uniq

# Count occurrences
cat access.log | cut -d' ' -f1 | sort | uniq -c

# Show only duplicates
cat emails.txt | sort | uniq -d
```

6. **cut** - The slicer
```sh
# Extract fields
echo "one:two:three" | cut -d: -f2  # "two"

# Extract characters
echo "Hello" | cut -c1-3  # "Hel"

# Multiple fields
cat /etc/passwd | cut -d: -f1,3  # username and UID
```

7. **xargs** - The argument builder
```sh
# Convert stdin to arguments
echo "file1 file2 file3" | xargs rm

# Parallel execution
find . -name "*.txt" | xargs -P 4 -I {} gzip {}

# With confirmation
echo "file1 file2" | xargs -p rm
```

## Advanced Pipeline Techniques

### Process Substitution (Not POSIX!)
```sh
#!/bin/bash  # Note: Not POSIX!

# Compare two command outputs
diff <(ls dir1) <(ls dir2)

# Feed command output as a file
while read line; do
    echo "Line: $line"
done < <(grep "pattern" file.txt)
```

### POSIX Alternative to Process Substitution
```sh
#!/bin/sh

# Use named pipes (FIFOs)
mkfifo pipe1 pipe2
ls dir1 > pipe1 &
ls dir2 > pipe2 &
diff pipe1 pipe2
rm pipe1 pipe2

# Or use temporary files
tmp1=$(mktemp)
tmp2=$(mktemp)
ls dir1 > "$tmp1"
ls dir2 > "$tmp2"
diff "$tmp1" "$tmp2"
rm "$tmp1" "$tmp2"
```

### tee: The Pipeline Splitter
```sh
#!/bin/sh

# Save intermediate results
cat large_file.txt |
    tee original.txt |
    grep "ERROR" |
    tee errors.txt |
    wc -l

# Multiple outputs
echo "Important message" | tee -a log1.txt log2.txt log3.txt

# Debug pipelines
command1 |
    tee debug1.txt |
    command2 |
    tee debug2.txt |
    command3
```

## Pipeline Pitfalls and Solutions

### The Broken Pipe Problem
```sh
#!/bin/sh

# This might cause "Broken pipe" if head exits early
seq 1 1000000 | head -5

# Solution: Ignore SIGPIPE
trap '' PIPE
seq 1 1000000 | head -5
```

### Pipeline Exit Status
```sh
#!/bin/sh

# Problem: Only gets exit status of last command
false | true
echo $?  # 0 (from true, not false!)

# Solution 1: Check PIPESTATUS (Bash only)
# echo ${PIPESTATUS[@]}

# Solution 2: Use intermediate files
if ! command1 > temp.txt; then
    echo "command1 failed"
    exit 1
fi
cat temp.txt | command2
```

### Buffering Issues
```sh
#!/bin/sh

# Problem: Line buffering might delay output
tail -f logfile | grep "pattern"  # Might not show immediately

# Solution: Use unbuffered tools or stdbuf (if available)
# stdbuf -oL tail -f logfile | grep "pattern"

# POSIX solution: Use a loop
tail -f logfile | while IFS= read -r line; do
    echo "$line" | grep "pattern" && echo "$line"
done
```

## Real-World Pipeline Examples

### Log Analysis Pipeline
```sh
#!/bin/sh

# Find top 10 IP addresses in access log
cat access.log |
    awk '{print $1}' |           # Extract IP addresses
    sort |                        # Sort for uniq
    uniq -c |                     # Count occurrences
    sort -rn |                    # Sort by count, descending
    head -10 |                    # Top 10
    while read count ip; do       # Format output
        printf "%6d  %s\n" "$count" "$ip"
    done
```

### System Monitor Pipeline
```sh
#!/bin/sh

# Monitor system resources
monitor_system() {
    echo "=== System Resource Monitor ==="

    # CPU top 5
    echo "\nTop 5 CPU consumers:"
    ps aux |
        sort -k3 -rn |
        head -6 |
        tail -5 |
        awk '{printf "  %-20s %5s%%\n", $11, $3}'

    # Memory top 5
    echo "\nTop 5 Memory consumers:"
    ps aux |
        sort -k4 -rn |
        head -6 |
        tail -5 |
        awk '{printf "  %-20s %5s%%\n", $11, $4}'

    # Disk usage
    echo "\nDisk usage over 80%:"
    df -h |
        grep -v "^Filesystem" |
        awk '{
            gsub(/%/, "", $5)
            if ($5 > 80) printf "  %-20s %s%%\n", $6, $5
        }'
}
```

### Data Processing Pipeline
```sh
#!/bin/sh

# Process CSV data
analyze_sales() {
    file="$1"

    # Skip header, sum by category
    tail -n +2 "$file" |
        cut -d',' -f2,4 |        # category,amount
        sort -t',' -k1 |         # Sort by category
        awk -F',' '
            {
                sum[$1] += $2
                count[$1]++
            }
            END {
                for (cat in sum) {
                    avg = sum[cat] / count[cat]
                    printf "%-20s Total: %10.2f  Avg: %8.2f  Count: %5d\n",
                           cat, sum[cat], avg, count[cat]
                }
            }
        ' |
        sort -t':' -k2 -rn       # Sort by total, descending
}
```

## Command Substitution Best Practices

### Quote Your Substitutions
```sh
#!/bin/sh

# Bad - word splitting happens
files=$(ls *.txt)
for f in $files; do  # Breaks on spaces!

# Good - preserve spaces
files="$(ls *.txt)"
for f in $files; do  # Still might break

# Better - use glob directly
for f in *.txt; do
    [ -f "$f" ] || continue
```

### Capture stderr Too
```sh
#!/bin/sh

# Capture only stdout
output=$(command 2>/dev/null)

# Capture stdout and stderr
output=$(command 2>&1)

# Capture separately
output=$(command 2>error.txt)
errors=$(cat error.txt)
```

### Check Success
```sh
#!/bin/sh

# Check if command succeeded
if output=$(command 2>&1); then
    echo "Success: $output"
else
    echo "Failed: $output"
fi
```

## Performance Considerations

### Minimize Subshells
```sh
#!/bin/sh

# Slow - creates many subshells
for file in *.txt; do
    lines=$(wc -l < "$file")
    echo "$file has $lines lines"
done

# Faster - one pipeline
wc -l *.txt
```

### Use Built-ins When Possible
```sh
#!/bin/sh

# Slow - external command
basename=$(basename "$filepath")

# Fast - parameter expansion
basename="${filepath##*/}"

# Slow - external command
count=$(echo "$string" | wc -c)

# Fast - built-in
count=${#string}
```

## Complex Pipeline Patterns

### The Filter-Map-Reduce Pattern
```sh
#!/bin/sh

# Filter-Map-Reduce for word frequency
cat document.txt |
    tr -s '[:space:]' '\n' |      # Map: Split into words
    tr '[:upper:]' '[:lower:]' |   # Map: Lowercase
    grep -E '^[a-z]+$' |          # Filter: Only words
    sort |                         # Prepare for reduce
    uniq -c |                      # Reduce: Count
    sort -rn |                     # Sort by frequency
    head -20                       # Top 20
```

### The Join Pattern
```sh
#!/bin/sh

# Join data from two sources
{
    echo "=== Users ==="
    cut -d: -f1,3 /etc/passwd | head -5
    echo "=== Groups ==="
    cut -d: -f1,3 /etc/group | head -5
} | column -t
```

### The Validation Pipeline
```sh
#!/bin/sh

# Validate and process data
validate_emails() {
    cat "$1" |
        tr '[:upper:]' '[:lower:]' |                    # Normalize
        grep -E '^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$' |  # Validate
        sort -u |                                        # Deduplicate
        while read email; do
            domain="${email#*@}"
            echo "$email -> $domain"
        done
}
```

## Real-World Script: Pipeline Builder

```sh
#!/bin/sh
# pipeline_builder.sh - Interactive pipeline builder

# Test data
test_file="/tmp/pipeline_test.txt"
cat > "$test_file" << EOF
apple 5
banana 3
apple 2
cherry 8
banana 7
date 1
apple 4
EOF

echo "=== Interactive Pipeline Builder ==="
echo "Test file created at: $test_file"
echo

# Start with base command
pipeline="cat $test_file"
echo "Starting pipeline: $pipeline"
echo "Output:"
eval "$pipeline" | head -10
echo

while true; do
    cat << EOF

Choose operation to add:
1) grep - Filter lines
2) sed - Transform text
3) awk - Extract fields
4) sort - Sort lines
5) uniq - Remove duplicates
6) head/tail - Limit output
7) wc - Count
8) Custom command
9) Reset pipeline
0) Exit

EOF

    printf "Choice: "
    read choice

    case "$choice" in
        1)
            printf "Enter grep pattern: "
            read pattern
            pipeline="$pipeline | grep '$pattern'"
            ;;
        2)
            printf "Enter sed expression (e.g., s/old/new/): "
            read expr
            pipeline="$pipeline | sed '$expr'"
            ;;
        3)
            printf "Enter awk program (e.g., {print \$1}): "
            read prog
            pipeline="$pipeline | awk '$prog'"
            ;;
        4)
            echo "Sort options: -n (numeric), -r (reverse), -k2 (by field 2)"
            printf "Enter sort options: "
            read opts
            pipeline="$pipeline | sort $opts"
            ;;
        5)
            echo "Uniq options: -c (count), -d (duplicates only)"
            printf "Enter uniq options: "
            read opts
            pipeline="$pipeline | uniq $opts"
            ;;
        6)
            printf "head or tail? "
            read ht
            printf "How many lines? "
            read n
            pipeline="$pipeline | $ht -$n"
            ;;
        7)
            echo "wc options: -l (lines), -w (words), -c (bytes)"
            printf "Enter wc options: "
            read opts
            pipeline="$pipeline | wc $opts"
            ;;
        8)
            printf "Enter custom command: "
            read cmd
            pipeline="$pipeline | $cmd"
            ;;
        9)
            pipeline="cat $test_file"
            echo "Pipeline reset"
            ;;
        0)
            echo "Goodbye!"
            exit 0
            ;;
        *)
            echo "Invalid choice"
            continue
            ;;
    esac

    echo
    echo "Current pipeline: $pipeline"
    echo "Output:"
    eval "$pipeline" 2>&1 | head -20

    lines=$(eval "$pipeline" 2>/dev/null | wc -l)
    echo "(Total lines: $lines)"
done
```

## Chapter Summary

Command substitution and pipelines are the power tools of shell scripting:

- **Command substitution** `$()` captures command output for use as data
- **Pipelines** `|` connect commands into data processing chains
- **Together** they enable complex data transformations
- **Common pipeline commands**: grep, sed, awk, sort, uniq, cut, xargs
- **tee** splits pipelines for debugging and logging
- **Performance matters**: minimize subshells and use built-ins

Master these techniques and you'll write scripts that process data like a production line—efficiently, elegantly, and powerfully.

## Exercises

1. **Log Analyzer**: Build a pipeline that finds the most common error messages in log files and ranks them by frequency.

2. **CSV Processor**: Create a script that uses pipelines to sort, filter, and aggregate CSV data.

3. **System Dashboard**: Write a script using command substitution to create a system status dashboard.

4. **Pipeline Debugger**: Build a tool that shows intermediate results at each stage of a pipeline.

5. **Data Transformer**: Create a script that chains multiple text transformations (uppercase, remove spaces, add prefixes, etc.).

---

*"In Unix, we don't solve problems. We pipe them to someone else who's better at that specific part."*