# Chapter 10: Pattern Matching and Text Processing

*"Some people, when confronted with a problem, think 'I know, I'll use regular expressions.' Now they have two problems."* - Jamie Zawinski

Welcome to the chapter where we turn your shell into a text-processing ninja! Pattern matching is the art of finding needles in haystacks, except the needles are patterns, the haystacks are text files, and sometimes the needles are also haystacks. It's complicated, but powerful.

## Shell Globbing: The Gateway Drug to Pattern Matching

Before we dive into the deep end of regular expressions, let's start with shell globbing—pattern matching's friendlier cousin:

```sh
#!/bin/sh

# * matches any string (including empty)
ls *.txt          # All .txt files
rm temp*          # All files starting with "temp"

# ? matches any single character
ls file?.txt      # file1.txt, file2.txt, but not file10.txt
cp data?.csv backup/

# [...] matches any character in the set
ls file[123].txt  # file1.txt, file2.txt, file3.txt
rm log[0-9].txt   # log0.txt through log9.txt

# [!...] matches any character NOT in the set
ls [!.]*.txt      # All .txt files not starting with .

# Combining patterns
ls *.{txt,log,csv}  # Not POSIX! Use: ls *.txt *.log *.csv
```

### Glob Patterns in case Statements
```sh
#!/bin/sh

check_file() {
    case "$1" in
        *.txt|*.text)
            echo "Text file"
            ;;
        *.jpg|*.jpeg|*.png|*.gif)
            echo "Image file"
            ;;
        *.[ch])
            echo "C source file"
            ;;
        [0-9]*)
            echo "Starts with a number"
            ;;
        .*)
            echo "Hidden file"
            ;;
        *)
            echo "Other file type"
            ;;
    esac
}
```

## Parameter Expansion Pattern Matching

The shell's parameter expansion has powerful pattern matching built in:

### Removing Patterns
```sh
#!/bin/sh

filepath="/home/user/documents/report.txt"

# Remove from beginning (# = shortest, ## = longest)
echo "${filepath#*/}"    # home/user/documents/report.txt
echo "${filepath##*/}"   # report.txt (basename)

# Remove from end (% = shortest, %% = longest)
echo "${filepath%/*}"    # /home/user/documents (dirname)
echo "${filepath%%/*}"   # (empty - removes everything)

# Practical examples
filename="backup-2024-03-15.tar.gz"
echo "${filename%.tar.gz}"     # backup-2024-03-15
echo "${filename%.*}"          # backup-2024-03-15.tar
echo "${filename%%.*}"         # backup-2024-03-15
```

### Pattern Replacement (Not POSIX!)
```sh
#!/bin/bash  # Note: Not POSIX

string="hello world world"
echo "${string/world/universe}"   # hello universe world
echo "${string//world/universe}"  # hello universe universe

# POSIX alternatives using sed
echo "$string" | sed 's/world/universe/'     # First occurrence
echo "$string" | sed 's/world/universe/g'    # All occurrences
```

## grep: The Pattern Matching Workhorse

grep (Global Regular Expression Print) is your primary tool for finding patterns:

### Basic grep Usage
```sh
#!/bin/sh

# Simple string search
grep "error" logfile.txt

# Case insensitive
grep -i "error" logfile.txt

# Inverse match (lines NOT containing pattern)
grep -v "^#" config.txt  # Non-comment lines

# Count matches
grep -c "TODO" *.sh

# Show line numbers
grep -n "FIXME" script.sh

# Recursive search
grep -r "password" /etc 2>/dev/null

# List only filenames
grep -l "main" *.c

# Word boundaries
grep -w "log" file.txt  # Matches "log" but not "login"
```

### grep with Regular Expressions
```sh
#!/bin/sh

# Basic regex (BRE - Basic Regular Expression)
grep '^Start' file.txt         # Lines starting with "Start"
grep 'End$' file.txt           # Lines ending with "End"
grep '^$' file.txt             # Empty lines
grep '[0-9]' file.txt          # Lines containing digits
grep '[A-Z][a-z]*' file.txt    # Capitalized words

# Extended regex (ERE - with -E flag)
grep -E '[0-9]+' file.txt                    # One or more digits
grep -E '(error|warning|critical)' log.txt   # Multiple patterns
grep -E '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}$' emails.txt  # Email validation

# Practical patterns
grep -E '^\s*$' file.txt              # Blank lines (spaces/tabs only)
grep -E '^[^#]' config.txt            # Non-comment lines
grep -E '\b[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\b' file.txt  # IP addresses
```

## sed: The Stream Editor

sed is like a text surgeon—it can perform precise operations on text streams:

### Basic sed Operations
```sh
#!/bin/sh

# Substitution (s command)
echo "hello world" | sed 's/world/universe/'
sed 's/old/new/' file.txt           # First occurrence per line
sed 's/old/new/g' file.txt          # All occurrences
sed 's/old/new/2' file.txt          # Second occurrence only

# Delete lines (d command)
sed '/pattern/d' file.txt           # Delete lines matching pattern
sed '5d' file.txt                   # Delete line 5
sed '5,10d' file.txt               # Delete lines 5-10
sed '$d' file.txt                   # Delete last line

# Print lines (p command with -n)
sed -n '/pattern/p' file.txt        # Print only matching lines
sed -n '5p' file.txt                # Print line 5
sed -n '5,10p' file.txt            # Print lines 5-10

# Insert and append
sed '5i\New line' file.txt          # Insert before line 5
sed '5a\New line' file.txt          # Append after line 5

# Multiple operations
sed -e 's/old/new/' -e '/pattern/d' file.txt
```

### Advanced sed Techniques
```sh
#!/bin/sh

# In-place editing (backup original)
sed -i.bak 's/old/new/g' file.txt

# Using addresses
sed '1,5s/old/new/g' file.txt       # Lines 1-5 only
sed '/start/,/end/d' file.txt       # Delete between patterns

# Backreferences
echo "hello world" | sed 's/\(.*\) \(.*\)/\2 \1/'  # world hello

# Hold buffer operations
sed -n '1h;2,3H;4g;4p' file.txt     # Advanced buffer manipulation

# Real-world example: Clean up config file
sed -e 's/#.*//' \
    -e 's/^[[:space:]]*//' \
    -e 's/[[:space:]]*$//' \
    -e '/^$/d' config.txt > config.clean
```

## awk: The Pattern-Action Language

awk is like a programming language disguised as a command-line tool:

### Basic awk Patterns
```sh
#!/bin/sh

# Pattern-action structure
awk '/pattern/ { action }' file.txt

# Field processing
awk '{print $1, $3}' file.txt              # Print fields 1 and 3
awk -F: '{print $1, $7}' /etc/passwd       # Custom field separator

# Conditions
awk '$3 > 100 {print $1}' data.txt         # Print $1 if $3 > 100
awk 'NF > 0' file.txt                      # Non-empty lines
awk 'length($0) > 80' file.txt             # Lines longer than 80 chars

# Built-in variables
awk '{print NR, NF, $0}' file.txt          # Line number, field count, whole line
awk 'END {print NR}' file.txt              # Total line count
```

### Advanced awk Programming
```sh
#!/bin/sh

# Variables and arithmetic
awk '{sum += $1} END {print "Total:", sum}' numbers.txt

# Arrays
awk '{count[$1]++} END {for (i in count) print i, count[i]}' data.txt

# Functions
awk '
function abs(x) { return x < 0 ? -x : x }
{ print $1, abs($2) }
' data.txt

# Complex processing
awk '
BEGIN {
    FS = ","
    OFS = "\t"
    print "Name", "Average"
}
{
    sum = 0
    for (i = 2; i <= NF; i++) {
        sum += $i
    }
    avg = sum / (NF - 1)
    print $1, avg
}
' grades.csv
```

## Regular Expression Deep Dive

### Regex Metacharacters
```sh
#!/bin/sh

# Position anchors
^    # Start of line
$    # End of line
\b   # Word boundary (GNU extension)
\B   # Not a word boundary

# Character classes
.    # Any single character
[abc]    # Any of a, b, or c
[^abc]   # Any except a, b, or c
[a-z]    # Range a to z
[0-9]    # Any digit

# Predefined classes (POSIX)
[[:alnum:]]  # Alphanumeric
[[:alpha:]]  # Alphabetic
[[:digit:]]  # Digits
[[:space:]]  # Whitespace
[[:upper:]]  # Uppercase
[[:lower:]]  # Lowercase

# Quantifiers
*    # Zero or more
+    # One or more (ERE)
?    # Zero or one (ERE)
{n}  # Exactly n (ERE)
{n,} # n or more (ERE)
{n,m} # Between n and m (ERE)
```

### Practical Regex Examples
```sh
#!/bin/sh

# Validate patterns
validate_email() {
    echo "$1" | grep -E '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$' > /dev/null
}

validate_phone() {
    # US phone format
    echo "$1" | grep -E '^\([0-9]{3}\) [0-9]{3}-[0-9]{4}$' > /dev/null
}

validate_ip() {
    echo "$1" | grep -E '^([0-9]{1,3}\.){3}[0-9]{1,3}$' > /dev/null
}

# Extract data
extract_urls() {
    grep -Eo 'https?://[^[:space:]]+' "$1"
}

extract_emails() {
    grep -Eo '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' "$1"
}
```

## Text Processing Patterns

### Log File Analysis
```sh
#!/bin/sh

analyze_logs() {
    logfile="$1"

    echo "=== Error Summary ==="
    grep -i "error\|fail\|critical" "$logfile" |
        sed 's/.*ERROR[: ]*//' |
        sort | uniq -c | sort -rn | head -10

    echo "\n=== Time Distribution ==="
    awk '{print $1}' "$logfile" |
        cut -d: -f1 |
        sort | uniq -c |
        awk '{printf "%02d:00 - %02d:59 : %d events\n", $2, $2, $1}'

    echo "\n=== Response Times ==="
    grep "response time" "$logfile" |
        sed 's/.*response time: \([0-9.]*\).*/\1/' |
        awk '{sum+=$1; count++} END {printf "Average: %.2fms\n", sum/count}'
}
```

### Configuration File Parser
```sh
#!/bin/sh

parse_config() {
    config_file="$1"

    # Clean and parse key=value pairs
    grep -v '^#' "$config_file" |
        grep -v '^[[:space:]]*$' |
        sed 's/[[:space:]]*=[[:space:]]*/=/' |
        while IFS='=' read -r key value; do
            # Remove quotes if present
            value=$(echo "$value" | sed 's/^["'"'"']\(.*\)["'"'"']$/\1/')
            echo "export $key='$value'"
        done
}

# Usage
eval "$(parse_config config.ini)"
```

### CSV Processing
```sh
#!/bin/sh

process_csv() {
    file="$1"

    # Header
    head -1 "$file"

    # Sort by column 3, numeric
    tail -n +2 "$file" | sort -t',' -k3 -n

    # Sum column 4
    awk -F',' 'NR>1 {sum+=$4} END {print "Total:", sum}' "$file"

    # Group by column 2
    awk -F',' 'NR>1 {count[$2]++} END {
        for (key in count) print key":", count[key]
    }' "$file"
}
```

## Real-World Script: Text Processing Toolkit

```sh
#!/bin/sh
# text_toolkit.sh - Comprehensive text processing utilities

# Function library
trim() {
    sed 's/^[[:space:]]*//;s/[[:space:]]*$//'
}

clean_whitespace() {
    sed 's/[[:space:]]\+/ /g' | trim
}

extract_between() {
    start="$1"
    end="$2"
    sed -n "/$start/,/$end/p" | sed "1s/.*$start//;$ s/$end.*//"
}

count_words() {
    tr -s '[:space:]' '\n' | grep -v '^$' | wc -l
}

unique_words() {
    tr -s '[:space:]' '\n' |
        tr '[:upper:]' '[:lower:]' |
        grep -v '^$' |
        sort -u
}

word_frequency() {
    tr -s '[:space:]' '\n' |
        tr '[:upper:]' '[:lower:]' |
        grep -v '^$' |
        sort |
        uniq -c |
        sort -rn
}

# Main menu
while true; do
    cat << EOF

Text Processing Toolkit
=======================
1. Clean whitespace
2. Extract between patterns
3. Count words
4. List unique words
5. Word frequency analysis
6. Find and replace
7. Remove blank lines
8. Number lines
9. Reverse lines
0. Exit

EOF

    printf "Choice: "
    read choice

    case "$choice" in
        1)
            printf "Enter text (Ctrl+D to finish): "
            clean_whitespace
            ;;
        2)
            printf "Start pattern: "
            read start_pat
            printf "End pattern: "
            read end_pat
            printf "Enter text (Ctrl+D to finish): "
            extract_between "$start_pat" "$end_pat"
            ;;
        3)
            printf "Enter text (Ctrl+D to finish): "
            count=$(count_words)
            echo "Word count: $count"
            ;;
        4)
            printf "Enter text (Ctrl+D to finish): "
            unique_words
            ;;
        5)
            printf "Enter text (Ctrl+D to finish): "
            word_frequency | head -20
            ;;
        6)
            printf "Find pattern: "
            read find_pat
            printf "Replace with: "
            read replace_pat
            printf "Enter text (Ctrl+D to finish): "
            sed "s/$find_pat/$replace_pat/g"
            ;;
        7)
            printf "Enter text (Ctrl+D to finish): "
            grep -v '^[[:space:]]*$'
            ;;
        8)
            printf "Enter text (Ctrl+D to finish): "
            nl -ba
            ;;
        9)
            printf "Enter text (Ctrl+D to finish): "
            sed '1!G;h;$!d'
            ;;
        0)
            echo "Goodbye!"
            exit 0
            ;;
        *)
            echo "Invalid choice"
            ;;
    esac
done
```

## Performance Tips

### Use the Right Tool
```sh
#!/bin/sh

# For simple patterns, use grep
grep "simple" file.txt

# For substitution, use sed
sed 's/old/new/g' file.txt

# For field extraction, use awk
awk '{print $3}' file.txt

# For character translation, use tr
tr '[:lower:]' '[:upper:]' < file.txt
```

### Optimize Regex
```sh
#!/bin/sh

# Slow - unnecessary backtracking
grep '.*pattern.*' file.txt

# Fast - direct search
grep 'pattern' file.txt

# Slow - complex regex
grep -E '(a|b|c|d|e)' file.txt

# Fast - character class
grep '[abcde]' file.txt
```

## Chapter Summary

Pattern matching and text processing are essential skills for shell scripting:

- **Globbing** provides simple filename pattern matching
- **Parameter expansion** offers built-in pattern manipulation
- **grep** searches for patterns in text
- **sed** performs stream editing with patterns
- **awk** combines patterns with programming
- **Regular expressions** provide powerful pattern description
- **Choose the right tool** for each task

Master these tools and you'll be able to slice and dice text data like a chef with a sharp knife set.

## Exercises

1. **Email Extractor**: Write a script that extracts all email addresses from a file and validates them.

2. **Log Analyzer**: Create a comprehensive log analysis tool that identifies patterns, errors, and statistics.

3. **Markdown to HTML**: Build a simple markdown to HTML converter using sed and awk.

4. **Data Cleanser**: Write a script that cleans and normalizes messy CSV data.

5. **Code Analyzer**: Create a tool that analyzes source code files for TODOs, FIXMEs, and other patterns.

---

*"Regular expressions are like violence: if they're not solving your problem, you're not using enough of them. Or maybe you're using too much. It's hard to tell."*