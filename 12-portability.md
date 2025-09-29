# Chapter 12: Portability - Write Once, Run Anywhere

*"The great thing about standards is that there are so many to choose from."* - Andrew Tanenbaum

Welcome to the chapter where we chase the unicorn of truly portable shell scripts! Writing portable scripts is like packing for a trip to multiple climates—you need to be prepared for anything while keeping your luggage light. POSIX is our guide, but even POSIX-compliant systems have their quirks, like siblings who all follow the same family rules but interpret them... creatively.

## Understanding POSIX: The Common Ground

POSIX (Portable Operating System Interface) defines what commands and features should be available. It's like the Geneva Convention for Unix systems—everyone agrees to it, mostly follows it, but interprets some parts differently.

### What POSIX Guarantees
```sh
#!/bin/sh

# POSIX utilities that should always exist
# These are your reliable friends:
commands="
    basename cat chmod chown cp date dd df echo ed
    expr false grep kill ln ls mkdir mv ps pwd rm
    rmdir sed sh sleep sort tail test touch tr true
    uname wc
"

# POSIX shell features always available
features="
    - Parameter expansion: \${var:-default}
    - Command substitution: \$(command)
    - Arithmetic: \$((2 + 2))
    - Functions: name() { commands; }
    - for/while/until/if/case statements
    - Redirections and pipes
    - Exit status: \$?
    - Positional parameters: \$1, \$2, \$@
"
```

### What POSIX Does NOT Guarantee
```sh
#!/bin/sh

# These popular features are NOT POSIX:
non_posix="
    - Arrays: array=(one two three)
    - [[ ]] test construct
    - (( )) arithmetic
    - Local variables in functions
    - Process substitution: <(command)
    - Brace expansion: {1..10}
    - \$RANDOM variable
    - select loops
    - +=  append operator
    - Here strings: <<< 'string'
"
```

## Common Portability Pitfalls

### The echo Problem
```sh
#!/bin/sh

# Problem: echo behaves differently across systems
echo -n "No newline"     # Works in some shells
echo "Line with\ttab"    # \t might be literal

# Solution: Use printf (POSIX and predictable)
printf "No newline"
printf "Line with\ttab\n"

# Portable echo replacement function
echo_n() {
    printf %s "$*"
}

echo_e() {
    printf '%b\n' "$*"
}
```

### The Path Problem
```sh
#!/bin/sh

# Problem: Commands in different locations
/usr/bin/python    # Might be /usr/local/bin/python elsewhere
/bin/bash          # Might be /usr/local/bin/bash on BSD

# Solution: Use env or PATH
#!/usr/bin/env python
#!/usr/bin/env sh

# Or use command search
python_cmd=$(command -v python3 || command -v python)
```

### The sed Problem
```sh
#!/bin/sh

# Problem: sed -i (in-place edit) syntax varies
sed -i 's/old/new/' file.txt      # GNU sed
sed -i '' 's/old/new/' file.txt   # BSD sed

# Solution: Use temporary file
sed 's/old/new/' file.txt > file.tmp && mv file.tmp file.txt

# Portable in-place edit function
sed_inplace() {
    sed_script="$1"
    file="$2"
    tmp_file=$(mktemp)

    sed "$sed_script" "$file" > "$tmp_file" && mv "$tmp_file" "$file"
}
```

## Testing for Features and Commands

```sh
#!/bin/sh

# Check if command exists
has_command() {
    command -v "$1" >/dev/null 2>&1
}

# Check shell features
check_features() {
    # Test for local variables
    if (eval 'f() { local x=1; }; f' 2>/dev/null); then
        echo "Shell supports 'local'"
    fi

    # Test for arrays (not POSIX)
    if (eval 'x=(1 2 3)' 2>/dev/null); then
        echo "Shell supports arrays"
    fi

    # Test for [[ ]]
    if (eval '[[ 1 = 1 ]]' 2>/dev/null); then
        echo "Shell supports [[ ]]"
    fi
}

# Detect OS
detect_os() {
    case "$(uname -s)" in
        Linux*)
            OS="Linux"
            if [ -f /etc/os-release ]; then
                . /etc/os-release
                DISTRO="$ID"
            fi
            ;;
        Darwin*)
            OS="macOS"
            ;;
        FreeBSD*)
            OS="FreeBSD"
            ;;
        CYGWIN*|MINGW*)
            OS="Windows"
            ;;
        *)
            OS="Unknown"
            ;;
    esac
}
```

## Portable Alternatives to Common Bashisms

### Arrays Without Arrays
```sh
#!/bin/sh

# Bash array (not portable)
# arr=(one two three)
# echo "${arr[0]}"

# Portable alternative using strings
arr="one|two|three"
IFS='|'
set -- $arr
echo "$1"  # First element
echo "$2"  # Second element
echo "$@"  # All elements

# Or use positional parameters
set -- "one" "two" "three"
for item; do
    echo "$item"
done

# Simulate associative arrays with functions
set_value() {
    eval "map_$1=\"$2\""
}

get_value() {
    eval "echo \"\$map_$1\""
}

set_value "name" "Alice"
set_value "age" "30"
echo "Name: $(get_value name)"
```

### Arithmetic Without (( ))
```sh
#!/bin/sh

# Bash arithmetic (not portable)
# ((x++))
# ((result = 5 * 3))

# Portable arithmetic
x=$((x + 1))
result=$((5 * 3))

# Floating point (no native support in POSIX)
# Use bc or awk
result=$(echo "scale=2; 10 / 3" | bc)
result=$(awk 'BEGIN { printf "%.2f", 10/3 }')
```

### String Operations Portably
```sh
#!/bin/sh

# Bash string operations (not portable)
# if [[ "$str" =~ regex ]]; then

# Portable alternatives
# Pattern matching with case
case "$string" in
    *pattern*) echo "Match" ;;
esac

# Regex with grep
if echo "$string" | grep -q "pattern"; then
    echo "Match"
fi

# String length portably
length=${#string}  # This IS POSIX
# Or
length=$(expr length "$string")
# Or
length=$(printf %s "$string" | wc -c)
```

## Working with Different Tools

### Finding the Right Tool
```sh
#!/bin/sh

# Portable tool finder
find_tool() {
    for tool in "$@"; do
        if command -v "$tool" >/dev/null 2>&1; then
            echo "$tool"
            return 0
        fi
    done
    return 1
}

# Find a download tool
DOWNLOAD_CMD=$(find_tool curl wget fetch)
if [ -z "$DOWNLOAD_CMD" ]; then
    echo "No download tool found" >&2
    exit 1
fi

# Find an editor
EDITOR=$(find_tool "$EDITOR" vim vi nano emacs ed)

# Find a pager
PAGER=$(find_tool "$PAGER" less more cat)
```

### Portable Command Options
```sh
#!/bin/sh

# Use POSIX-compliant options
ls -la           # Good: POSIX
ls --all --long  # Bad: GNU-specific

# Portable df usage
df -k            # POSIX: 1024-byte blocks
df -h            # Not POSIX (human-readable)

# Portable ps usage
ps -e            # POSIX: all processes
ps aux           # Not strictly POSIX

# Portable grep
grep -E          # POSIX extended regex
grep -P          # Not POSIX (Perl regex)
```

## System Differences and Workarounds

### Handling Different Date Commands
```sh
#!/bin/sh

# Date is notoriously non-portable
portable_date() {
    # Try GNU date first
    if date --version >/dev/null 2>&1; then
        # GNU date
        date "$@"
    else
        # BSD date - adjust syntax
        case "$1" in
            -d*)
                # Convert -d to BSD syntax
                shift
                date -j "$@"
                ;;
            *)
                date "$@"
                ;;
        esac
    fi
}

# Get yesterday's date portably
get_yesterday() {
    if date --version >/dev/null 2>&1; then
        # GNU
        date -d "yesterday" +%Y-%m-%d
    elif date -v -1d >/dev/null 2>&1; then
        # BSD
        date -v -1d +%Y-%m-%d
    else
        # Fallback using Perl
        perl -e 'use POSIX; print strftime("%Y-%m-%d\n", localtime(time - 86400))'
    fi
}
```

### Handling Different stat Commands
```sh
#!/bin/sh

# stat is very different between systems
portable_file_size() {
    file="$1"

    # Try GNU stat
    if stat --version >/dev/null 2>&1; then
        stat -c%s "$file"
    # Try BSD stat
    elif stat -f%z "$file" >/dev/null 2>&1; then
        stat -f%z "$file"
    # Fallback to wc
    else
        wc -c < "$file"
    fi
}

portable_file_mtime() {
    file="$1"

    # Try GNU stat
    if stat --version >/dev/null 2>&1; then
        stat -c%Y "$file"
    # Try BSD stat
    elif stat -f%m "$file" >/dev/null 2>&1; then
        stat -f%m "$file"
    # Fallback to ls and awk
    else
        ls -l --time-style=+%s "$file" 2>/dev/null | awk '{print $6}' ||
        echo "0"
    fi
}
```

## Testing Portability

### Multi-Platform Testing Script
```sh
#!/bin/sh
# portability_test.sh - Test script portability

echo "=== Portability Test Report ==="
echo "Date: $(date)"
echo "System: $(uname -a)"
echo

# Test shell
echo "Shell Information:"
echo "  \$SHELL: $SHELL"
echo "  \$0: $0"
sh -c 'echo "  sh version: $(/bin/sh --version 2>&1 | head -1)"' 2>/dev/null ||
    echo "  sh version: unknown"
echo

# Test commands
echo "Command Availability:"
for cmd in bash dash ksh zsh sed awk grep find xargs; do
    if command -v "$cmd" >/dev/null 2>&1; then
        printf "  %-10s: found at %s\n" "$cmd" "$(command -v "$cmd")"
    else
        printf "  %-10s: not found\n" "$cmd"
    fi
done
echo

# Test features
echo "Shell Features:"
features="
    'local variables::(){ local x=1; }'
    'arrays::x=(1 2 3)'
    '[[ ]] construct::[[ 1 = 1 ]]'
    'printf builtin::printf test'
    '$(()) arithmetic::$((1+1))'
    'parameter expansion::${x:-default}'
"

echo "$features" | while IFS=: read -r name test; do
    if [ -n "$test" ]; then
        if (eval "$test" 2>/dev/null); then
            printf "  %-20s: supported\n" "$name"
        else
            printf "  %-20s: not supported\n" "$name"
        fi
    fi
done
```

## Building a Portability Library

```sh
#!/bin/sh
# portable.sh - Portability function library

# Detect platform
detect_platform() {
    PLATFORM=$(uname -s | tr '[:upper:]' '[:lower:]')
    case "$PLATFORM" in
        linux*)   PLATFORM="linux" ;;
        darwin*)  PLATFORM="macos" ;;
        freebsd*) PLATFORM="freebsd" ;;
        cygwin*)  PLATFORM="cygwin" ;;
        mingw*)   PLATFORM="mingw" ;;
        *)        PLATFORM="unknown" ;;
    esac
    export PLATFORM
}

# Portable readlink
portable_readlink() {
    if command -v readlink >/dev/null 2>&1; then
        readlink "$@"
    elif command -v greadlink >/dev/null 2>&1; then
        greadlink "$@"
    else
        # Fallback using ls -l
        ls -l "$1" | sed 's/.*-> //'
    fi
}

# Portable realpath
portable_realpath() {
    if command -v realpath >/dev/null 2>&1; then
        realpath "$@"
    elif command -v grealpath >/dev/null 2>&1; then
        grealpath "$@"
    else
        # Fallback
        echo "$(cd "$(dirname "$1")" && pwd)/$(basename "$1")"
    fi
}

# Portable timeout
portable_timeout() {
    duration="$1"
    shift

    if command -v timeout >/dev/null 2>&1; then
        timeout "$duration" "$@"
    elif command -v gtimeout >/dev/null 2>&1; then
        gtimeout "$duration" "$@"
    else
        # Fallback implementation
        "$@" &
        pid=$!
        (
            sleep "$duration"
            kill -TERM $pid 2>/dev/null
        ) &
        wait $pid
        return $?
    fi
}

# Portable mktemp
portable_mktemp() {
    if command -v mktemp >/dev/null 2>&1; then
        mktemp "$@"
    else
        # Fallback
        tmp="/tmp/tmp.$$.$RANDOM"
        touch "$tmp"
        echo "$tmp"
    fi
}

# Portable sed in-place
portable_sed_i() {
    sed_expr="$1"
    file="$2"

    # Detect sed type
    if sed --version 2>&1 | grep -q GNU; then
        # GNU sed
        sed -i "$sed_expr" "$file"
    else
        # BSD sed
        sed -i '' "$sed_expr" "$file" 2>/dev/null ||
        # Fallback
        {
            tmp=$(portable_mktemp)
            sed "$sed_expr" "$file" > "$tmp" && mv "$tmp" "$file"
        }
    fi
}
```

## Real-World Portable Script

```sh
#!/bin/sh
# portable_installer.sh - Cross-platform installation script

set -eu

# Portability library
command_exists() {
    command -v "$1" >/dev/null 2>&1
}

detect_os() {
    if [ -f /etc/os-release ]; then
        . /etc/os-release
        OS="$ID"
        VERSION="$VERSION_ID"
    elif command_exists lsb_release; then
        OS=$(lsb_release -si | tr '[:upper:]' '[:lower:]')
        VERSION=$(lsb_release -sr)
    elif [ -f /etc/debian_version ]; then
        OS="debian"
        VERSION=$(cat /etc/debian_version)
    elif [ -f /etc/redhat-release ]; then
        OS="rhel"
    elif [ "$(uname)" = "Darwin" ]; then
        OS="macos"
        VERSION=$(sw_vers -productVersion)
    else
        OS="unknown"
    fi
}

install_package() {
    package="$1"

    echo "Installing $package..."

    case "$OS" in
        ubuntu|debian)
            sudo apt-get update && sudo apt-get install -y "$package"
            ;;
        rhel|centos|fedora)
            sudo yum install -y "$package" || sudo dnf install -y "$package"
            ;;
        arch)
            sudo pacman -S --noconfirm "$package"
            ;;
        alpine)
            sudo apk add "$package"
            ;;
        macos)
            if command_exists brew; then
                brew install "$package"
            else
                echo "Please install Homebrew first"
                exit 1
            fi
            ;;
        *)
            echo "Unsupported OS: $OS"
            exit 1
            ;;
    esac
}

# Main installation
main() {
    echo "=== Portable Installer ==="

    detect_os
    echo "Detected OS: $OS ${VERSION:-unknown}"

    # Check prerequisites
    for cmd in curl tar gzip; do
        if ! command_exists "$cmd"; then
            echo "Installing $cmd..."
            install_package "$cmd"
        fi
    done

    # Download application
    echo "Downloading application..."
    URL="https://example.com/app.tar.gz"

    if command_exists curl; then
        curl -L -o app.tar.gz "$URL"
    elif command_exists wget; then
        wget -O app.tar.gz "$URL"
    else
        echo "No download tool available"
        exit 1
    fi

    # Extract
    echo "Extracting..."
    tar xzf app.tar.gz

    # Install
    echo "Installing..."
    PREFIX="${PREFIX:-/usr/local}"

    # Ensure directories exist
    for dir in "$PREFIX/bin" "$PREFIX/share/man/man1"; do
        [ -d "$dir" ] || sudo mkdir -p "$dir"
    done

    # Copy files
    sudo cp app/bin/* "$PREFIX/bin/"
    sudo cp app/man/*.1 "$PREFIX/share/man/man1/" 2>/dev/null || true

    # Set permissions
    sudo chmod 755 "$PREFIX/bin/"*

    # Verify installation
    if [ -x "$PREFIX/bin/app" ]; then
        echo "Installation successful!"
        echo "Run 'app --version' to verify"
    else
        echo "Installation failed"
        exit 1
    fi
}

# Run main
main "$@"
```

## Portability Checklist

```sh
#!/bin/sh

# Before declaring your script portable, check:

portable_checklist() {
    cat << 'EOF'
Portability Checklist:
======================

Shell:
[ ] Use #!/bin/sh, not #!/bin/bash
[ ] Avoid bashisms (arrays, [[, ((, etc.)
[ ] Test with dash, ash, and busybox sh

Commands:
[ ] Use POSIX command options only
[ ] Check command availability with command -v
[ ] Provide fallbacks for non-POSIX commands

Variables:
[ ] Always quote variables: "$var"
[ ] Use ${var:-default} for defaults
[ ] Avoid += operator

Tests:
[ ] Use [ ], not [[ ]]
[ ] Use =, not ==
[ ] Quote variables in tests

Arithmetic:
[ ] Use $((...)), not ((...)
[ ] No floating point without bc/awk

Input/Output:
[ ] Use printf instead of echo -n or echo -e
[ ] Avoid here-strings (<<<)

Functions:
[ ] Don't use 'local' (not POSIX)
[ ] Don't use 'function' keyword

Paths:
[ ] Don't hardcode paths
[ ] Use command -v to find programs

Testing:
[ ] Test on Linux (GNU coreutils)
[ ] Test on macOS (BSD utils)
[ ] Test on minimal systems (Alpine, BusyBox)
[ ] Test with shellcheck -s sh
EOF
}
```

## Chapter Summary

Writing portable shell scripts is an art of compromise and careful testing:

- **POSIX is your guide** but not your guarantee
- **Test everywhere** - Linux, macOS, BSD, minimal systems
- **Avoid bashisms** - stick to POSIX features
- **Use portable alternatives** for common operations
- **Provide fallbacks** for system-specific commands
- **Quote everything** to avoid word splitting issues
- **Test with minimal shells** like dash or busybox

Portability is like diplomacy—it's about finding common ground and avoiding controversial topics. Your scripts might not be as elegant as they could be with bash features, but they'll run everywhere, and that's worth its weight in gold-plated USB drives.

## Exercises

1. **Portability Auditor**: Write a script that analyzes other scripts for portability issues and suggests fixes.

2. **Cross-Platform Installer**: Create an installer that works on Linux, macOS, and BSD systems.

3. **Feature Detector**: Build a comprehensive feature detection library for different shells and systems.

4. **Portable Build System**: Write a build script that compiles software across different platforms.

5. **Compatibility Layer**: Create a library that provides bash-like features in pure POSIX shell.

---

*"Write once, debug everywhere. That's the promise of portable shell scripting!"*