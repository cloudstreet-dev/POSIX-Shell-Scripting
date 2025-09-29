# Chapter 6: Loops - Making Your Script Do the Heavy Lifting

*"The definition of insanity is doing the same thing over and over again and expecting different results. The definition of a loop is doing the same thing over and over again and getting exactly the results you want."*

Welcome to the chapter where we teach your scripts how to be productively lazy! Why do something once when you can write a loop to do it a thousand times? Loops are the workhorses of programming—they're like having an army of incredibly fast, never-tired interns who actually do what you tell them.

## The for Loop: The Organized Iterator

The `for` loop is like a tour guide—it takes you through a list of items, one at a time, in an orderly fashion:

```sh
#!/bin/sh

for fruit in apple banana cherry; do
    echo "I like $fruit"
done
```

The anatomy of a for loop:
- `for` - "I'm about to repeat something"
- `variable` - "This holds the current item"
- `in` - "Here comes the list"
- `list` - "These are the items"
- `do` - "Start doing stuff"
- `done` - "Stop doing stuff"

### Looping Over Files
The most common use of for loops is iterating over files:

```sh
#!/bin/sh

# Loop over all .txt files
for file in *.txt; do
    echo "Processing $file"
    # But what if no .txt files exist?
done

# Safer version
for file in *.txt; do
    [ -f "$file" ] || continue  # Skip if no match
    echo "Processing $file"
    wc -l "$file"
done
```

### Looping Over Command Output
Remember, the shell does word splitting, so this works:

```sh
#!/bin/sh

# Loop over words from command output
for user in $(cat /etc/passwd | cut -d: -f1); do
    echo "User: $user"
done

# But be careful with spaces!
for file in $(ls); do  # DON'T DO THIS!
    echo "$file"  # Breaks on filenames with spaces
done

# Better approach for files
for file in *; do
    [ -e "$file" ] || continue
    echo "$file"
done
```

### Generating Sequences (Without seq)
POSIX doesn't guarantee `seq`, but we can be creative:

```sh
#!/bin/sh

# Manual sequence
for i in 1 2 3 4 5; do
    echo "Count: $i"
done

# Using shell expansion (not POSIX, but common)
# for i in {1..5}; do  # Doesn't work in pure POSIX

# Portable sequence generation
i=1
while [ $i -le 5 ]; do
    echo "Count: $i"
    i=$((i + 1))
done
```

## The while Loop: The Conditional Repeater

The `while` loop is like a bouncer who keeps letting people in as long as they meet the criteria:

```sh
#!/bin/sh

count=1
while [ $count -le 5 ]; do
    echo "Count is $count"
    count=$((count + 1))
done
```

### Reading Files Line by Line
This is where `while` really shines:

```sh
#!/bin/sh

# Read a file line by line
while IFS= read -r line; do
    echo "Processing: $line"
done < input.txt

# Read from command output
ls -l | while read perms links owner group size date time name; do
    echo "File $name is owned by $owner"
done

# Read from here-document
while IFS=',' read name age city; do
    echo "$name is $age years old and lives in $city"
done << EOF
Alice,30,New York
Bob,25,Los Angeles
Charlie,35,Chicago
EOF
```

### The IFS Variable: The Field Separator
IFS (Internal Field Separator) is crucial for parsing:

```sh
#!/bin/sh

# Default IFS is space, tab, newline
string="one two three"
for word in $string; do
    echo "Word: $word"
done

# Change IFS for different splitting
IFS=':'
path="/usr/local/bin:/usr/bin:/bin"
for dir in $path; do
    echo "Directory: $dir"
done

# Always save and restore IFS
oldIFS="$IFS"
IFS=','
# Do comma-separated processing
IFS="$oldIFS"
```

## The until Loop: The Pessimistic while

The `until` loop is like `while`'s pessimistic twin—it runs until something becomes true:

```sh
#!/bin/sh

count=1
until [ $count -gt 5 ]; do
    echo "Count is $count"
    count=$((count + 1))
done

# Practical example: Wait for a service to start
until pgrep "httpd" > /dev/null; do
    echo "Waiting for httpd to start..."
    sleep 1
done
echo "httpd is running!"
```

Most people forget `until` exists. It's like the middle child of loops—technically part of the family but rarely gets attention.

## Loop Control: break and continue

Sometimes you need to escape a loop early or skip an iteration:

### break: The Emergency Exit
```sh
#!/bin/sh

# Find the first .conf file
for file in *; do
    if [ "${file##*.}" = "conf" ]; then
        echo "Found config file: $file"
        break
    fi
done

# Break out of nested loops
for i in 1 2 3; do
    for j in a b c; do
        echo "$i$j"
        if [ "$i$j" = "2b" ]; then
            break 2  # Break out of both loops
        fi
    done
done
```

### continue: The Skip Button
```sh
#!/bin/sh

# Process only regular files
for item in *; do
    if [ ! -f "$item" ]; then
        continue  # Skip directories and special files
    fi
    echo "Processing file: $item"
done

# Skip certain patterns
for num in 1 2 3 4 5; do
    if [ $((num % 2)) -eq 0 ]; then
        continue  # Skip even numbers
    fi
    echo "Odd number: $num"
done
```

## Infinite Loops: Forever and Ever

Sometimes you want a loop that runs until the heat death of the universe (or until someone hits Ctrl+C):

```sh
#!/bin/sh

# The classic infinite loop
while true; do
    echo "Press Ctrl+C to stop"
    sleep 1
done

# Alternative using :
while :; do
    echo "Still running..."
    sleep 1
done

# Daemon-style loop
while true; do
    # Check for work
    if [ -f /tmp/work_queue ]; then
        # Process work
        mv /tmp/work_queue /tmp/work_queue.processing
        # ... do work ...
        rm /tmp/work_queue.processing
    fi
    sleep 5
done
```

## Nested Loops: Loops Within Loops

Like Russian nesting dolls, but with more iterations:

```sh
#!/bin/sh

# Multiplication table
for i in 1 2 3 4 5; do
    for j in 1 2 3 4 5; do
        result=$((i * j))
        printf "%4d" $result
    done
    echo  # Newline after each row
done

# Processing files in directories
for dir in */; do
    [ -d "$dir" ] || continue
    echo "Directory: $dir"
    for file in "$dir"*.txt; do
        [ -f "$file" ] || continue
        echo "  File: $file"
    done
done
```

## Loop Patterns: Common Recipes

### The Counter Loop
```sh
#!/bin/sh

# Count from 1 to n
n=10
i=1
while [ $i -le $n ]; do
    echo "Iteration $i"
    i=$((i + 1))
done

# Count down
n=10
while [ $n -ge 1 ]; do
    echo "$n..."
    n=$((n - 1))
done
echo "Blastoff!"
```

### The Menu Loop
```sh
#!/bin/sh

while true; do
    echo "
    1) Option One
    2) Option Two
    3) Option Three
    Q) Quit
    "
    printf "Choose: "
    read choice

    case "$choice" in
        1) echo "You chose One" ;;
        2) echo "You chose Two" ;;
        3) echo "You chose Three" ;;
        [Qq]) echo "Goodbye!"; break ;;
        *) echo "Invalid choice" ;;
    esac
done
```

### The Retry Loop
```sh
#!/bin/sh

max_attempts=3
attempt=1

until [ $attempt -gt $max_attempts ]; do
    echo "Attempt $attempt of $max_attempts"

    if ping -c 1 google.com >/dev/null 2>&1; then
        echo "Success!"
        break
    fi

    attempt=$((attempt + 1))
    [ $attempt -le $max_attempts ] && sleep 2
done

if [ $attempt -gt $max_attempts ]; then
    echo "Failed after $max_attempts attempts"
    exit 1
fi
```

### The Batch Processor
```sh
#!/bin/sh

batch_size=5
count=0

for file in *.log; do
    [ -f "$file" ] || continue

    echo "Processing $file"
    # Process file here

    count=$((count + 1))

    # Take a break every batch_size files
    if [ $((count % batch_size)) -eq 0 ]; then
        echo "Processed $count files, pausing..."
        sleep 1
    fi
done
```

## Advanced Loop Techniques

### Parallel-ish Processing
```sh
#!/bin/sh

# Process multiple files in background
for file in *.txt; do
    [ -f "$file" ] || continue
    (
        # Process in subshell
        echo "Processing $file"
        sleep 2  # Simulate work
        echo "Done with $file"
    ) &

    # Limit parallel jobs
    while [ $(jobs -r | wc -l) -ge 4 ]; do
        sleep 0.1
    done
done

# Wait for all background jobs
wait
echo "All files processed"
```

### Progress Indicators
```sh
#!/bin/sh

# Simple progress bar
total=50
current=0

echo -n "Progress: ["
while [ $current -lt $total ]; do
    echo -n "#"
    current=$((current + 1))
    sleep 0.1
done
echo "] Done!"

# Percentage progress
total=100
for i in $(seq 1 $total 2>/dev/null || echo 1 2 3 4 5); do
    percent=$((i * 100 / total))
    printf "\rProgress: %d%%" $percent
    sleep 0.1
done
echo
```

## Loop Pitfalls and How to Avoid Them

### The Empty Glob Problem
```sh
#!/bin/sh

# Problem: If no .txt files exist
for file in *.txt; do
    rm "$file"  # Tries to remove '*.txt' literally!
done

# Solution: Check if file exists
for file in *.txt; do
    [ -f "$file" ] || continue
    rm "$file"
done
```

### The Word Splitting Trap
```sh
#!/bin/sh

files="file1.txt file with spaces.txt"

# Wrong: Splits on spaces
for file in $files; do
    echo "File: $file"  # Prints 4 items!
done

# Better: Use different separator
IFS='|'
files="file1.txt|file with spaces.txt"
for file in $files; do
    echo "File: $file"
done
```

### The Infinite Loop Accident
```sh
#!/bin/sh

# Forgot to increment!
i=1
while [ $i -le 10 ]; do
    echo "This will run forever"
    # i=$((i + 1))  # Oops, commented out
done

# Always have an escape plan
timeout=0
while [ $i -le 10 ]; do
    echo "Iteration $i"
    # ... work ...

    timeout=$((timeout + 1))
    if [ $timeout -gt 1000 ]; then
        echo "Timeout reached, breaking"
        break
    fi
done
```

## Real-World Script: Bulk File Processor

Let's combine everything into a practical script:

```sh
#!/bin/sh
# bulk_processor.sh - Process files in batches with logging

# Configuration
WORK_DIR="${1:-.}"
LOG_FILE="processing.log"
BATCH_SIZE=10
DRY_RUN="${DRY_RUN:-0}"

# Statistics
total_files=0
processed_files=0
failed_files=0
skipped_files=0

# Logging function
log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" | tee -a "$LOG_FILE"
}

# Process a single file
process_file() {
    file="$1"

    # Skip if not a regular file
    if [ ! -f "$file" ]; then
        log "Skipping non-file: $file"
        skipped_files=$((skipped_files + 1))
        return 1
    fi

    # Skip if already processed (has .processed extension)
    if [ -f "${file}.processed" ]; then
        log "Already processed: $file"
        skipped_files=$((skipped_files + 1))
        return 1
    fi

    log "Processing: $file"

    if [ "$DRY_RUN" -eq 1 ]; then
        log "  [DRY RUN] Would process $file"
        return 0
    fi

    # Actual processing here
    # Example: Convert to uppercase and save
    if tr '[:lower:]' '[:upper:]' < "$file" > "${file}.tmp"; then
        mv "${file}.tmp" "${file}.processed"
        log "  Success: Created ${file}.processed"
        return 0
    else
        log "  ERROR: Failed to process $file"
        rm -f "${file}.tmp"
        return 1
    fi
}

# Main processing loop
main() {
    log "=== Bulk Processing Started ==="
    log "Directory: $WORK_DIR"
    log "Batch size: $BATCH_SIZE"
    [ "$DRY_RUN" -eq 1 ] && log "MODE: DRY RUN"

    # Count total files
    for file in "$WORK_DIR"/*.txt; do
        [ -f "$file" ] && total_files=$((total_files + 1))
    done

    log "Found $total_files files to process"

    # Process files in batches
    batch_count=0
    current_batch=0

    for file in "$WORK_DIR"/*.txt; do
        [ -f "$file" ] || continue

        # Process the file
        if process_file "$file"; then
            processed_files=$((processed_files + 1))
        else
            if [ $? -eq 2 ]; then
                failed_files=$((failed_files + 1))
            fi
        fi

        batch_count=$((batch_count + 1))

        # Batch complete?
        if [ $batch_count -ge $BATCH_SIZE ]; then
            current_batch=$((current_batch + 1))
            log "Batch $current_batch complete. Processed $batch_count files."

            # Pause between batches
            if [ "$DRY_RUN" -eq 0 ]; then
                log "Pausing before next batch..."
                sleep 2
            fi

            batch_count=0
        fi

        # Progress indicator
        if [ $((processed_files % 10)) -eq 0 ] && [ $processed_files -gt 0 ]; then
            percent=$((processed_files * 100 / total_files))
            log "Progress: $percent% ($processed_files/$total_files)"
        fi
    done

    # Final statistics
    log "=== Processing Complete ==="
    log "Total files: $total_files"
    log "Processed: $processed_files"
    log "Failed: $failed_files"
    log "Skipped: $skipped_files"

    # Exit with appropriate code
    if [ $failed_files -gt 0 ]; then
        exit 1
    fi
}

# Handle interrupts gracefully
trap 'log "Processing interrupted!"; exit 130' INT TERM

# Run main function
main

# Cleanup
log "Cleaning up temporary files..."
find "$WORK_DIR" -name "*.tmp" -type f -delete

log "Done!"
```

## Loop Performance Tips

### Minimize External Commands
```sh
#!/bin/sh

# Slow: Calls external command each iteration
for i in 1 2 3 4 5; do
    count=$(echo "$i + 1" | bc)
done

# Fast: Uses shell arithmetic
for i in 1 2 3 4 5; do
    count=$((i + 1))
done
```

### Process in Bulk When Possible
```sh
#!/bin/sh

# Slow: One file at a time
for file in *.txt; do
    grep "pattern" "$file"
done

# Fast: All files at once
grep "pattern" *.txt
```

### Avoid Useless Use of Cat
```sh
#!/bin/sh

# Slow and wasteful
cat file.txt | while read line; do
    echo "$line"
done

# Better
while read line; do
    echo "$line"
done < file.txt
```

## Chapter Summary

Loops are the automation engines of shell scripting. They turn repetitive tasks into single commands and make batch processing possible. Remember:

- **for loops** iterate over lists of items
- **while loops** continue as long as a condition is true
- **until loops** continue until a condition becomes true
- **break and continue** control loop flow
- **Always quote variables** in loops to handle spaces
- **Check file existence** when using globs
- **IFS controls splitting** for word and line processing

Loops are like having a tireless assistant who never complains about repetitive work. Use them wisely, and they'll save you hours of manual labor.

## Exercises

1. **File Renamer**: Write a script that renames all files in a directory by adding a timestamp prefix.

2. **Log Analyzer**: Create a loop that processes log files and counts occurrences of different error levels.

3. **Directory Tree**: Build a script that displays a directory structure using nested loops.

4. **Number Guesser**: Implement a number guessing game using loops for the game logic.

5. **Batch Image Converter**: Write a script that converts all images in a directory to a different format (using ImageMagick or similar).

---

*"A loop is just a straight line that got creative. It goes around and around, but somehow still gets you to your destination—usually faster than walking the straight line manually."*