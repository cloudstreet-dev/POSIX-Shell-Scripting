# Chapter 15: Real-World Scripts - Putting It All Together

*"Theory is when you know everything but nothing works. Practice is when everything works but no one knows why. In shell scripting, we combine theory and practice: nothing works and no one knows why... until you debug it."*

Welcome to the grand finale! This is where we take everything you've learned and build real, production-ready scripts that you might actually use. These aren't toy examples—they're battle-tested patterns that solve actual problems. Time to graduate from script kiddie to script adult!

## Project 1: System Backup Manager

A comprehensive backup solution that handles rotation, compression, and verification.

```sh
#!/bin/sh
# backup_manager.sh - Enterprise-grade backup system

set -eu

# Configuration
BACKUP_SOURCE="${1:-}"
BACKUP_DEST="${2:-/backup}"
RETENTION_DAYS="${RETENTION_DAYS:-7}"
COMPRESSION="${COMPRESSION:-gzip}"
EXCLUDE_FILE="${EXCLUDE_FILE:-$HOME/.backup_exclude}"
LOG_FILE="/var/log/backup_manager.log"
EMAIL_TO="${EMAIL_TO:-}"
BACKUP_TYPE="${BACKUP_TYPE:-incremental}"  # full, incremental, differential

# Constants
readonly SCRIPT_NAME=$(basename "$0")
readonly DATE_STAMP=$(date +%Y%m%d_%H%M%S)
readonly HOSTNAME=$(hostname)

# State files
LAST_FULL_BACKUP="$BACKUP_DEST/.last_full_backup"
LAST_BACKUP="$BACKUP_DEST/.last_backup"

# Functions
log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') [$1] $2" | tee -a "$LOG_FILE"
}

die() {
    log "ERROR" "$1"
    send_notification "Backup Failed" "$1"
    exit "${2:-1}"
}

send_notification() {
    subject="$1"
    message="$2"

    [ -z "$EMAIL_TO" ] && return

    if command -v mail >/dev/null 2>&1; then
        echo "$message" | mail -s "[$HOSTNAME] $subject" "$EMAIL_TO"
    elif command -v sendmail >/dev/null 2>&1; then
        {
            echo "To: $EMAIL_TO"
            echo "Subject: [$HOSTNAME] $subject"
            echo ""
            echo "$message"
        } | sendmail "$EMAIL_TO"
    fi
}

check_prerequisites() {
    # Check source
    [ -n "$BACKUP_SOURCE" ] || die "No source specified" 1
    [ -e "$BACKUP_SOURCE" ] || die "Source not found: $BACKUP_SOURCE" 2
    [ -r "$BACKUP_SOURCE" ] || die "Cannot read source: $BACKUP_SOURCE" 3

    # Check destination
    mkdir -p "$BACKUP_DEST" || die "Cannot create destination: $BACKUP_DEST" 4
    [ -w "$BACKUP_DEST" ] || die "Cannot write to destination: $BACKUP_DEST" 5

    # Check compression tool
    case "$COMPRESSION" in
        gzip)  command -v gzip >/dev/null 2>&1 || die "gzip not found" 6 ;;
        bzip2) command -v bzip2 >/dev/null 2>&1 || die "bzip2 not found" 6 ;;
        xz)    command -v xz >/dev/null 2>&1 || die "xz not found" 6 ;;
        none)  ;;
        *)     die "Unknown compression: $COMPRESSION" 7 ;;
    esac

    # Check space
    source_size=$(du -sk "$BACKUP_SOURCE" | cut -f1)
    dest_free=$(df -k "$BACKUP_DEST" | awk 'NR==2 {print $4}')

    # Need at least 1.5x source size for safety
    required=$((source_size * 3 / 2))

    if [ "$dest_free" -lt "$required" ]; then
        die "Insufficient space. Need ${required}KB, have ${dest_free}KB" 8
    fi
}

determine_backup_type() {
    # Force full backup if no previous backup exists
    if [ ! -f "$LAST_FULL_BACKUP" ]; then
        BACKUP_TYPE="full"
        return
    fi

    # Check age of last full backup
    if [ "$BACKUP_TYPE" = "incremental" ] || [ "$BACKUP_TYPE" = "differential" ]; then
        last_full_date=$(cat "$LAST_FULL_BACKUP")
        days_since=$(($(date +%s) - last_full_date))
        days_since=$((days_since / 86400))

        # Force full backup weekly
        if [ $days_since -ge 7 ]; then
            log "INFO" "Last full backup $days_since days ago, forcing full backup"
            BACKUP_TYPE="full"
        fi
    fi
}

create_backup() {
    backup_name="${HOSTNAME}_${BACKUP_TYPE}_${DATE_STAMP}"
    backup_file="$BACKUP_DEST/$backup_name.tar"
    exclude_opts=""

    # Build exclude options
    if [ -f "$EXCLUDE_FILE" ]; then
        while IFS= read -r pattern; do
            [ -z "$pattern" ] && continue
            case "$pattern" in
                \#*) continue ;;
                *) exclude_opts="$exclude_opts --exclude='$pattern'" ;;
            esac
        done < "$EXCLUDE_FILE"
    fi

    log "INFO" "Creating $BACKUP_TYPE backup: $backup_name"

    # Create tar archive based on backup type
    case "$BACKUP_TYPE" in
        full)
            eval tar cf "$backup_file" $exclude_opts "$BACKUP_SOURCE" 2>/dev/null
            date +%s > "$LAST_FULL_BACKUP"
            ;;

        incremental)
            last_backup_date=$(cat "$LAST_BACKUP" 2>/dev/null || echo 0)
            find "$BACKUP_SOURCE" -newer "$LAST_BACKUP" -print0 2>/dev/null |
                eval tar cf "$backup_file" $exclude_opts --null -T - 2>/dev/null
            ;;

        differential)
            find "$BACKUP_SOURCE" -newer "$LAST_FULL_BACKUP" -print0 2>/dev/null |
                eval tar cf "$backup_file" $exclude_opts --null -T - 2>/dev/null
            ;;
    esac

    # Compress if requested
    case "$COMPRESSION" in
        gzip)
            log "INFO" "Compressing with gzip"
            gzip "$backup_file"
            backup_file="${backup_file}.gz"
            ;;
        bzip2)
            log "INFO" "Compressing with bzip2"
            bzip2 "$backup_file"
            backup_file="${backup_file}.bz2"
            ;;
        xz)
            log "INFO" "Compressing with xz"
            xz "$backup_file"
            backup_file="${backup_file}.xz"
            ;;
    esac

    # Verify backup
    log "INFO" "Verifying backup"
    case "$COMPRESSION" in
        gzip)  gzip -t "$backup_file" || die "Backup verification failed" 10 ;;
        bzip2) bzip2 -t "$backup_file" || die "Backup verification failed" 10 ;;
        xz)    xz -t "$backup_file" || die "Backup verification failed" 10 ;;
        none)  tar tf "$backup_file" >/dev/null || die "Backup verification failed" 10 ;;
    esac

    # Update last backup timestamp
    date +%s > "$LAST_BACKUP"

    # Calculate size
    size=$(du -h "$backup_file" | cut -f1)
    log "INFO" "Backup complete: $backup_file ($size)"

    echo "$backup_file"
}

rotate_backups() {
    log "INFO" "Rotating old backups (keeping $RETENTION_DAYS days)"

    find "$BACKUP_DEST" -name "${HOSTNAME}_*.tar*" -mtime "+$RETENTION_DAYS" -print |
    while read old_backup; do
        log "INFO" "Removing old backup: $(basename "$old_backup")"
        rm -f "$old_backup"
    done
}

generate_report() {
    backup_file="$1"

    report=$(cat << EOF
Backup Report
=============
Date: $(date)
Hostname: $HOSTNAME
Type: $BACKUP_TYPE
Source: $BACKUP_SOURCE
Destination: $backup_file
Size: $(du -h "$backup_file" | cut -f1)
Compression: $COMPRESSION
Files: $(tar tf "$backup_file" 2>/dev/null | wc -l)

Recent Backups:
$(ls -lh "$BACKUP_DEST/${HOSTNAME}_"*.tar* 2>/dev/null | tail -5)

Disk Usage:
$(df -h "$BACKUP_DEST")
EOF
)

    echo "$report"
}

# Main execution
main() {
    log "INFO" "Starting backup manager v1.0"

    # Validate
    check_prerequisites

    # Determine backup type
    determine_backup_type

    # Create backup
    backup_file=$(create_backup)

    # Rotate old backups
    rotate_backups

    # Generate report
    report=$(generate_report "$backup_file")
    log "INFO" "$report"

    # Send notification
    send_notification "Backup Successful" "$report"

    log "INFO" "Backup manager completed successfully"
}

# Trap errors
trap 'die "Script interrupted" 130' INT TERM

# Run
main
```

## Project 2: Service Health Monitor

A comprehensive monitoring system that checks services, resources, and sends alerts.

```sh
#!/bin/sh
# health_monitor.sh - Service and system health monitoring

set -eu

# Configuration file
CONFIG_FILE="${1:-/etc/health_monitor.conf}"

# Default configuration
CHECK_INTERVAL="${CHECK_INTERVAL:-60}"
ALERT_THRESHOLD="${ALERT_THRESHOLD:-3}"
LOG_FILE="${LOG_FILE:-/var/log/health_monitor.log}"
STATE_FILE="${STATE_FILE:-/var/run/health_monitor.state}"
NOTIFICATION_METHOD="${NOTIFICATION_METHOD:-email}"

# Service states
SERVICE_OK=0
SERVICE_WARNING=1
SERVICE_CRITICAL=2
SERVICE_UNKNOWN=3

# Load configuration
[ -f "$CONFIG_FILE" ] && . "$CONFIG_FILE"

# State tracking (Note: This uses bash associative arrays, not POSIX)
# For POSIX compliance, use file-based state tracking instead
# Example: echo "service_name:failure_count" >> state.txt

# Functions
log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') [$1] $2" >> "$LOG_FILE"
}

send_alert() {
    service="$1"
    status="$2"
    message="$3"

    case "$NOTIFICATION_METHOD" in
        email)
            echo "$message" | mail -s "ALERT: $service is $status" "$ALERT_EMAIL"
            ;;
        slack)
            curl -X POST -H 'Content-type: application/json' \
                --data "{\"text\":\"ALERT: $service is $status\n$message\"}" \
                "$SLACK_WEBHOOK"
            ;;
        log)
            log "ALERT" "$service is $status: $message"
            ;;
    esac
}

check_service() {
    service_name="$1"
    check_command="$2"

    if eval "$check_command" >/dev/null 2>&1; then
        return $SERVICE_OK
    else
        return $SERVICE_CRITICAL
    fi
}

check_process() {
    process_name="$1"
    expected_count="${2:-1}"

    actual_count=$(pgrep -c "$process_name" 2>/dev/null || echo 0)

    if [ "$actual_count" -ge "$expected_count" ]; then
        return $SERVICE_OK
    else
        return $SERVICE_CRITICAL
    fi
}

check_port() {
    host="$1"
    port="$2"
    timeout="${3:-5}"

    if command -v nc >/dev/null 2>&1; then
        nc -z -w"$timeout" "$host" "$port" 2>/dev/null
    elif command -v telnet >/dev/null 2>&1; then
        timeout "$timeout" bash -c "echo > /dev/tcp/$host/$port" 2>/dev/null
    else
        return $SERVICE_UNKNOWN
    fi
}

check_http() {
    url="$1"
    expected_code="${2:-200}"

    if command -v curl >/dev/null 2>&1; then
        actual_code=$(curl -o /dev/null -s -w "%{http_code}" "$url")
        [ "$actual_code" = "$expected_code" ]
    elif command -v wget >/dev/null 2>&1; then
        wget -q --spider "$url"
    else
        return $SERVICE_UNKNOWN
    fi
}

check_disk() {
    mount_point="$1"
    threshold="${2:-90}"

    usage=$(df "$mount_point" | awk 'NR==2 {print int($5)}')

    if [ "$usage" -lt "$threshold" ]; then
        return $SERVICE_OK
    elif [ "$usage" -lt $((threshold + 5)) ]; then
        return $SERVICE_WARNING
    else
        return $SERVICE_CRITICAL
    fi
}

check_memory() {
    threshold="${1:-90}"

    if [ -f /proc/meminfo ]; then
        total=$(grep MemTotal /proc/meminfo | awk '{print $2}')
        available=$(grep MemAvailable /proc/meminfo | awk '{print $2}')
        used=$((total - available))
        usage=$((used * 100 / total))

        if [ "$usage" -lt "$threshold" ]; then
            return $SERVICE_OK
        elif [ "$usage" -lt $((threshold + 5)) ]; then
            return $SERVICE_WARNING
        else
            return $SERVICE_CRITICAL
        fi
    else
        return $SERVICE_UNKNOWN
    fi
}

check_load() {
    threshold="${1:-4}"

    load=$(uptime | awk -F'load average:' '{print $2}' | awk '{print int($1)}')

    if [ "$load" -lt "$threshold" ]; then
        return $SERVICE_OK
    elif [ "$load" -lt $((threshold * 2)) ]; then
        return $SERVICE_WARNING
    else
        return $SERVICE_CRITICAL
    fi
}

update_state() {
    service="$1"
    status="$2"

    # Get previous state
    prev_state=$(grep "^$service:" "$STATE_FILE" 2>/dev/null | cut -d: -f2 || echo "$SERVICE_UNKNOWN")

    # Update state file
    grep -v "^$service:" "$STATE_FILE" 2>/dev/null > "${STATE_FILE}.tmp" || true
    echo "$service:$status:$(date +%s)" >> "${STATE_FILE}.tmp"
    mv "${STATE_FILE}.tmp" "$STATE_FILE"

    # Check for state change
    if [ "$prev_state" != "$status" ]; then
        case "$status" in
            $SERVICE_OK)
                [ "$prev_state" != "$SERVICE_UNKNOWN" ] &&
                    send_alert "$service" "RECOVERED" "$service has recovered"
                ;;
            $SERVICE_WARNING)
                send_alert "$service" "WARNING" "$service is in warning state"
                ;;
            $SERVICE_CRITICAL)
                send_alert "$service" "CRITICAL" "$service is in critical state"
                ;;
        esac
    fi
}

run_checks() {
    log "INFO" "Starting health checks"

    # Check services from config
    if [ -n "${SERVICES:-}" ]; then
        echo "$SERVICES" | while IFS=: read service_name check_type check_params; do
            case "$check_type" in
                process)
                    check_process $check_params
                    status=$?
                    ;;
                port)
                    check_port $check_params
                    status=$?
                    ;;
                http)
                    check_http $check_params
                    status=$?
                    ;;
                command)
                    check_service "$service_name" "$check_params"
                    status=$?
                    ;;
                *)
                    status=$SERVICE_UNKNOWN
                    ;;
            esac

            update_state "$service_name" "$status"

            case "$status" in
                $SERVICE_OK) log "INFO" "$service_name is OK" ;;
                $SERVICE_WARNING) log "WARN" "$service_name is WARNING" ;;
                $SERVICE_CRITICAL) log "ERROR" "$service_name is CRITICAL" ;;
                *) log "ERROR" "$service_name is UNKNOWN" ;;
            esac
        done
    fi

    # System checks
    check_disk "/" 90
    update_state "disk_root" $?

    check_memory 90
    update_state "memory" $?

    check_load 4
    update_state "load" $?

    log "INFO" "Health checks complete"
}

generate_status_page() {
    cat << EOF > /var/www/html/status.html
<!DOCTYPE html>
<html>
<head>
    <title>System Status</title>
    <meta http-equiv="refresh" content="60">
    <style>
        .ok { color: green; }
        .warning { color: orange; }
        .critical { color: red; }
        .unknown { color: gray; }
    </style>
</head>
<body>
    <h1>System Status - $(hostname)</h1>
    <p>Last updated: $(date)</p>
    <table border="1">
        <tr><th>Service</th><th>Status</th><th>Last Check</th></tr>
EOF

    while IFS=: read service status timestamp; do
        case "$status" in
            0) status_text="<span class='ok'>OK</span>" ;;
            1) status_text="<span class='warning'>WARNING</span>" ;;
            2) status_text="<span class='critical'>CRITICAL</span>" ;;
            *) status_text="<span class='unknown'>UNKNOWN</span>" ;;
        esac

        check_time=$(date -d "@$timestamp" 2>/dev/null || echo "$timestamp")

        echo "<tr><td>$service</td><td>$status_text</td><td>$check_time</td></tr>"
    done < "$STATE_FILE" >> /var/www/html/status.html

    cat << EOF >> /var/www/html/status.html
    </table>
</body>
</html>
EOF
}

# Main monitoring loop
main() {
    log "INFO" "Health monitor started"

    # Initialize state file
    : > "$STATE_FILE"

    # Set up signal handlers
    trap 'log "INFO" "Health monitor stopped"; exit 0' INT TERM

    # Main loop
    while true; do
        run_checks
        generate_status_page
        sleep "$CHECK_INTERVAL"
    done
}

# Run in daemon mode if requested
if [ "${1:-}" = "-d" ]; then
    main </dev/null >/dev/null 2>&1 &
    echo $! > /var/run/health_monitor.pid
    echo "Health monitor started with PID $!"
else
    main
fi
```

## Project 3: Deployment Pipeline

An automated deployment system with rollback capability.

```sh
#!/bin/sh
# deploy.sh - Zero-downtime deployment system

set -eu

# Configuration
APP_NAME="${APP_NAME:-myapp}"
DEPLOY_USER="${DEPLOY_USER:-deploy}"
DEPLOY_HOST="${DEPLOY_HOST:-production.example.com}"
DEPLOY_PATH="${DEPLOY_PATH:-/var/www/$APP_NAME}"
REPO_URL="${REPO_URL:-git@github.com:user/repo.git}"
BRANCH="${BRANCH:-main}"

# Deployment settings
KEEP_RELEASES="${KEEP_RELEASES:-5}"
SHARED_DIRS="${SHARED_DIRS:-uploads logs}"
SHARED_FILES="${SHARED_FILES:-.env}"
PRE_DEPLOY_HOOK="${PRE_DEPLOY_HOOK:-}"
POST_DEPLOY_HOOK="${POST_DEPLOY_HOOK:-}"

# Paths
RELEASES_PATH="$DEPLOY_PATH/releases"
CURRENT_PATH="$DEPLOY_PATH/current"
SHARED_PATH="$DEPLOY_PATH/shared"
REPO_PATH="$DEPLOY_PATH/repo"

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

# Functions
output() {
    echo "$(date '+%H:%M:%S') $*"
}

success() {
    echo "${GREEN}✓${NC} $*"
}

error() {
    echo "${RED}✗${NC} $*" >&2
}

warning() {
    echo "${YELLOW}⚠${NC} $*"
}

run_remote() {
    ssh "$DEPLOY_USER@$DEPLOY_HOST" "$@"
}

setup_directories() {
    output "Setting up deployment directories"

    run_remote "
        mkdir -p '$RELEASES_PATH'
        mkdir -p '$SHARED_PATH'
        mkdir -p '$REPO_PATH'
    "

    # Create shared directories
    for dir in $SHARED_DIRS; do
        run_remote "mkdir -p '$SHARED_PATH/$dir'"
    done

    success "Directory structure ready"
}

update_code() {
    output "Updating code repository"

    # Clone or update repository
    run_remote "
        if [ -d '$REPO_PATH/.git' ]; then
            cd '$REPO_PATH'
            git fetch origin '$BRANCH'
            git reset --hard origin/'$BRANCH'
        else
            git clone '$REPO_URL' '$REPO_PATH'
            cd '$REPO_PATH'
            git checkout '$BRANCH'
        fi
    "

    # Get current commit
    commit=$(run_remote "cd '$REPO_PATH' && git rev-parse --short HEAD")
    output "Current commit: $commit"

    echo "$commit"
}

create_release() {
    commit="$1"
    timestamp=$(date +%Y%m%d%H%M%S)
    release_path="$RELEASES_PATH/$timestamp"

    output "Creating release $timestamp"

    # Copy code to release directory
    run_remote "
        cp -r '$REPO_PATH' '$release_path'
        cd '$release_path'
        rm -rf .git
        echo '$commit' > REVISION
        echo '$timestamp' > RELEASE
    "

    # Create symlinks to shared resources
    output "Linking shared resources"

    for dir in $SHARED_DIRS; do
        run_remote "
            rm -rf '$release_path/$dir'
            ln -nfs '$SHARED_PATH/$dir' '$release_path/$dir'
        "
    done

    for file in $SHARED_FILES; do
        run_remote "
            rm -f '$release_path/$file'
            ln -nfs '$SHARED_PATH/$file' '$release_path/$file'
        "
    done

    echo "$release_path"
}

run_build() {
    release_path="$1"

    output "Running build tasks"

    run_remote "
        cd '$release_path'

        # Install dependencies
        if [ -f package.json ]; then
            npm ci --production
        fi

        if [ -f requirements.txt ]; then
            python3 -m venv venv
            . venv/bin/activate
            pip install -r requirements.txt
        fi

        if [ -f composer.json ]; then
            composer install --no-dev --optimize-autoloader
        fi

        # Run build commands
        if [ -f Makefile ]; then
            make build
        fi

        # Compile assets
        if [ -f webpack.config.js ]; then
            npm run build
        fi
    "

    success "Build complete"
}

run_migrations() {
    release_path="$1"

    output "Running database migrations"

    run_remote "
        cd '$release_path'

        # Run migrations based on framework
        if [ -f artisan ]; then
            php artisan migrate --force
        elif [ -f manage.py ]; then
            python manage.py migrate
        elif [ -f bin/rails ]; then
            RAILS_ENV=production bin/rails db:migrate
        fi
    "

    success "Migrations complete"
}

health_check() {
    release_path="$1"

    output "Running health checks"

    # Check if application responds
    if ! run_remote "
        cd '$release_path'

        # Framework-specific health checks
        if [ -f artisan ]; then
            php artisan tinker --execute='echo \"OK\";'
        elif [ -f manage.py ]; then
            python manage.py check
        else
            # Generic check - ensure index file exists
            [ -f index.html ] || [ -f index.php ] || [ -f app.py ]
        fi
    "; then
        error "Health check failed"
        return 1
    fi

    success "Health check passed"
}

switch_symlink() {
    release_path="$1"

    output "Switching to new release"

    # Atomic symlink switch
    run_remote "
        ln -nfs '$release_path' '${CURRENT_PATH}.tmp'
        mv -Tf '${CURRENT_PATH}.tmp' '$CURRENT_PATH'
    "

    success "Switched to new release"
}

restart_services() {
    output "Restarting application services"

    run_remote "
        # Restart web server
        sudo systemctl reload nginx || sudo service nginx reload || true

        # Restart application server
        if [ -f '$CURRENT_PATH/tmp/pids/server.pid' ]; then
            kill -USR2 \$(cat '$CURRENT_PATH/tmp/pids/server.pid')
        fi

        # Restart process manager
        if command -v pm2 >/dev/null; then
            pm2 reload '$APP_NAME'
        elif command -v supervisorctl >/dev/null; then
            supervisorctl restart '$APP_NAME'
        fi

        # Clear caches
        if [ -f '$CURRENT_PATH/artisan' ]; then
            cd '$CURRENT_PATH' && php artisan cache:clear
        fi
    "

    success "Services restarted"
}

cleanup_old_releases() {
    output "Cleaning up old releases"

    run_remote "
        cd '$RELEASES_PATH'
        ls -1dt */ | tail -n +$((KEEP_RELEASES + 1)) | xargs rm -rf
    "

    success "Cleanup complete"
}

rollback() {
    output "Rolling back to previous release"

    previous=$(run_remote "ls -1dt '$RELEASES_PATH'/*/ | head -2 | tail -1")

    if [ -z "$previous" ]; then
        error "No previous release found"
        exit 1
    fi

    switch_symlink "$previous"
    restart_services

    success "Rolled back to $(basename "$previous")"
}

# Main deployment flow
deploy() {
    output "Starting deployment of $APP_NAME"

    # Setup
    setup_directories

    # Update code
    commit=$(update_code)

    # Create release
    release_path=$(create_release "$commit")

    # Pre-deploy hook
    if [ -n "$PRE_DEPLOY_HOOK" ]; then
        output "Running pre-deploy hook"
        run_remote "cd '$release_path' && $PRE_DEPLOY_HOOK"
    fi

    # Build
    run_build "$release_path"

    # Migrations
    run_migrations "$release_path"

    # Health check
    if ! health_check "$release_path"; then
        error "Deployment failed health check"
        rm -rf "$release_path"
        exit 1
    fi

    # Switch
    switch_symlink "$release_path"

    # Restart
    restart_services

    # Post-deploy hook
    if [ -n "$POST_DEPLOY_HOOK" ]; then
        output "Running post-deploy hook"
        run_remote "cd '$CURRENT_PATH' && $POST_DEPLOY_HOOK"
    fi

    # Cleanup
    cleanup_old_releases

    success "Deployment complete!"
    output "Release: $(basename "$release_path")"
    output "Commit: $commit"
}

# Command handling
case "${1:-deploy}" in
    deploy)
        deploy
        ;;
    rollback)
        rollback
        ;;
    setup)
        setup_directories
        ;;
    status)
        run_remote "
            echo 'Current release:'
            readlink '$CURRENT_PATH'
            echo ''
            echo 'All releases:'
            ls -ldt '$RELEASES_PATH'/*/ | head -10
        "
        ;;
    *)
        cat << EOF
Usage: $0 [command]

Commands:
    deploy    - Deploy latest code (default)
    rollback  - Rollback to previous release
    setup     - Setup deployment structure
    status    - Show deployment status

Configuration:
    APP_NAME=$APP_NAME
    DEPLOY_HOST=$DEPLOY_HOST
    DEPLOY_PATH=$DEPLOY_PATH
    BRANCH=$BRANCH
EOF
        exit 1
        ;;
esac
```

## Project 4: Log Analyzer and Reporter

A comprehensive log analysis system with reporting and alerting.

```sh
#!/bin/sh
# log_analyzer.sh - Smart log analysis and reporting system

set -eu

# Configuration
LOG_PATHS="${LOG_PATHS:-/var/log/*.log}"
REPORT_DIR="${REPORT_DIR:-/var/reports}"
PATTERNS_FILE="${PATTERNS_FILE:-/etc/log_patterns.conf}"
REPORT_FORMAT="${REPORT_FORMAT:-html}"  # text, html, json
TIME_RANGE="${TIME_RANGE:-24h}"  # 1h, 24h, 7d, 30d

# Analysis settings
ERROR_THRESHOLD="${ERROR_THRESHOLD:-10}"
ANOMALY_DETECTION="${ANOMALY_DETECTION:-true}"
SEND_ALERTS="${SEND_ALERTS:-true}"

# Create comprehensive log analysis system
analyze_logs() {
    start_time=$(calculate_start_time "$TIME_RANGE")

    echo "=== Log Analysis Report ===" > "$REPORT_DIR/report.txt"
    echo "Generated: $(date)" >> "$REPORT_DIR/report.txt"
    echo "Time Range: $TIME_RANGE" >> "$REPORT_DIR/report.txt"

    for log_file in $LOG_PATHS; do
        [ -f "$log_file" ] || continue

        analyze_single_log "$log_file" "$start_time"
    done

    generate_summary

    if [ "$SEND_ALERTS" = "true" ]; then
        check_thresholds_and_alert
    fi
}

# ... Additional implementation continues ...
```

## Conclusion

Congratulations! You've made it through the entire journey from shell scripting novice to someone who can write production-ready scripts. Let's recap what you've learned:

### Your Shell Scripting Toolkit

You now have the skills to:
- Write portable POSIX-compliant scripts
- Handle errors gracefully
- Process text like a Unix wizard
- Debug even the most stubborn scripts
- Create maintainable, professional code
- Build real-world solutions

### Key Takeaways

1. **Always quote your variables** (unless you specifically want word splitting)
2. **Check return values** and handle errors
3. **Use functions** to organize your code
4. **Document your scripts** for future you
5. **Test your code** before deployment
6. **Keep it simple** - clarity beats cleverness

### The Journey Continues

Shell scripting is a skill that improves with practice. Every script you write, every bug you fix, and every optimization you make adds to your expertise. Keep these resources handy:

- The POSIX specification
- ShellCheck for script validation
- This book (obviously!)
- The man pages (RTFM is real advice)

### Your Next Steps

1. **Practice**: Write scripts for your daily tasks
2. **Contribute**: Share your scripts with the community
3. **Learn**: Study other people's scripts
4. **Teach**: Help others learn what you've learned
5. **Automate**: If you do it twice, script it

### Final Words

Shell scripting is more than just automation—it's about understanding how Unix systems work, thinking in pipelines and filters, and creating elegant solutions to complex problems. You're now part of a tradition that goes back to the 1970s, yet remains as relevant today as ever.

Remember: Every expert was once a beginner. Every complex script started as a simple echo command. Every production system was once a prototype. Keep writing, keep learning, and keep scripting.

```sh
#!/bin/sh
# Your journey continues...

echo "Congratulations! You've completed the book!"
echo "Now go forth and script all the things!"
echo
echo "May your scripts be bug-free,"
echo "May your pipes never break,"
echo "May your variables always be quoted,"
echo "And may your exit codes always be zero."
echo
echo "Happy scripting!"
exit 0
```

## Exercises

1. **Build Your Own**: Take one of the projects and extend it with your own features.

2. **Script Library**: Create your own library of reusable functions.

3. **Automation Challenge**: Identify three manual tasks you do regularly and automate them.

4. **Code Review**: Find an open-source shell script and improve it using what you've learned.

5. **Teach Someone**: The best way to solidify knowledge is to teach it to someone else.

---

*"The shell is not just a tool, it's a philosophy. Master it, and you master the art of making computers do your bidding while you focus on more interesting problems."*

**THE END**

*Thank you for joining me on this journey through the wonderful world of POSIX shell scripting. May your terminals be forever responsive and your scripts forever functional!*