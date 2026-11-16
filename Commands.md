# Artisan Commands

ChronoTrace provides a comprehensive set of Artisan commands for managing traces, controlling recording, and analyzing application behavior.

---

## 📋 Quick Reference

| Command | Purpose | Usage |
|---------|---------|-------|
| `chronotrace:list` | List captured traces | View and filter traces |
| `chronotrace:replay` | Replay a specific trace | Analyze request execution |
| `chronotrace:record` | Start manual recording | Control recording sessions |
| `chronotrace:export` | Export a trace to a zip archive | Move traces between machines |
| `chronotrace:import` | Import a trace archive | Replay production traces locally or in CI |
| `chronotrace:diff` | Compare two traces | Check for regressions after a deployment |
| `chronotrace:purge` | Clean up old traces | Manage storage space |
| `chronotrace:diagnose` | System diagnostics | Check configuration |
| `chronotrace:install` | Install ChronoTrace | Initial setup |
| `chronotrace:test-internal` | Test functionality | Verify installation |
| `chronotrace:middleware-test` | Test middleware | Debug middleware issues |

---

## 🔍 Listing & Analysis Commands

### `chronotrace:list`

List all captured traces with filtering options.

```bash
# Basic usage
php artisan chronotrace:list

# Show recent traces (default: 20)
php artisan chronotrace:list --limit=50

# Filter by status
php artisan chronotrace:list --status=error
php artisan chronotrace:list --status=success
php artisan chronotrace:list --status=422

# Filter by HTTP method
php artisan chronotrace:list --method=POST
php artisan chronotrace:list --method=GET,PUT

# Filter by route pattern
php artisan chronotrace:list --route="api/*"
php artisan chronotrace:list --route="admin/users/*"

# Filter by minimum duration (in milliseconds)
php artisan chronotrace:list --min-duration=1000

# Filter by date range
php artisan chronotrace:list --since="2024-08-01"
php artisan chronotrace:list --since="yesterday"
php artisan chronotrace:list --before="2024-08-06"

# Combine filters
php artisan chronotrace:list --status=error --method=POST --since="yesterday"
```

**Example Output:**
```
┌────────────┬─────────────────────┬────────┬──────────┬─────────────────────────┬──────────┐
│ Trace ID   │ Timestamp           │ Method │ Status   │ Route                   │ Duration │
├────────────┼─────────────────────┼────────┼──────────┼─────────────────────────┼──────────┤
│ abc123...  │ 2024-08-06 14:30:15 │ POST   │ 500      │ api/users               │ 245ms    │
│ def456...  │ 2024-08-06 14:28:42 │ GET    │ 200      │ dashboard               │ 89ms     │
│ ghi789...  │ 2024-08-06 14:25:18 │ PUT    │ 422      │ api/users/123           │ 156ms    │
└────────────┴─────────────────────┴────────┴──────────┴─────────────────────────┴──────────┘

Found 3 traces matching criteria.
```

### `chronotrace:replay`

Replay a specific trace to see detailed execution flow.

```bash
# Basic replay (shows all events)
php artisan chronotrace:replay abc123def456

# Filter by event types
php artisan chronotrace:replay abc123def456 --filter=database
php artisan chronotrace:replay abc123def456 --filter=database,http
php artisan chronotrace:replay abc123def456 --filter=cache,jobs

# Available filters
php artisan chronotrace:replay abc123def456 --filter=database  # SQL queries
php artisan chronotrace:replay abc123def456 --filter=cache     # Cache operations
php artisan chronotrace:replay abc123def456 --filter=http      # External HTTP calls
php artisan chronotrace:replay abc123def456 --filter=jobs      # Queue jobs
php artisan chronotrace:replay abc123def456 --filter=events    # Laravel events

# Show only slow events (>100ms)
php artisan chronotrace:replay abc123def456 --min-duration=100

# Export to JSON
php artisan chronotrace:replay abc123def456 --format=json

# Save to file
php artisan chronotrace:replay abc123def456 --output=/path/to/trace.log

# Analyze SQL queries (N+1, duplicates, slow queries)
php artisan chronotrace:replay abc123def456 --analyze
php artisan chronotrace:replay abc123def456 --analyze --slow-threshold=50
```

**SQL analysis (`--analyze`)** adds a `SQL ANALYSIS` section after the database events:

- **N+1**: the same query shape (values ignored) runs 3 or more times with different bindings.
- **Duplicate**: the exact same query with identical bindings runs more than once.
- **Slow**: a query takes at least the threshold, 100ms by default (change it with `--slow-threshold=<ms>`).

### `chronotrace:diff`

Compare two traces, for example the same request recorded before and after a deployment.

```bash
php artisan chronotrace:diff ct_before_1730000000 ct_after_1730003600

# Ignore duration differences up to 20 ms
php artisan chronotrace:diff ct_before_1730000000 ct_after_1730003600 --threshold=20

# Machine-readable output
php artisan chronotrace:diff ct_before_1730000000 ct_after_1730003600 --json
```

| Option | Description |
|--------|-------------|
| `--threshold=` | Ignore duration differences of up to this many milliseconds (default `0`). |
| `--json` | Print the differences as JSON. |

The command reports:
- a change of the main request (method or URL),
- a change of the response status,
- the duration difference,
- outgoing HTTP calls (keyed by method and URL) that were added, removed, or whose status changed. A failed connection counts as status `0`.

The command fails if either trace does not exist; it exits successfully whether or not differences are found.

---

## 📦 Export & Import Commands

Use these commands to move a trace from one machine to another, for example to replay a production trace locally or in CI.

### `chronotrace:export`

Export a stored trace to a self-contained zip archive (the trace bundle as stored, including the manifest and any large payload blobs).

```bash
# Write <id>.zip in the current directory
php artisan chronotrace:export ct_abc123_1730000000

# Write into a directory (the file is named <id>.zip)
php artisan chronotrace:export ct_abc123_1730000000 --output=/tmp/traces

# Write to a specific file
php artisan chronotrace:export ct_abc123_1730000000 --output=/tmp/failing-checkout.zip

# Overwrite an existing archive
php artisan chronotrace:export ct_abc123_1730000000 --output=/tmp/failing-checkout.zip --force
```

| Option | Description |
|--------|-------------|
| `--output=` | Archive file or existing directory to write to. Defaults to `<id>.zip` in the current directory. |
| `--force` | Overwrite the archive if the file already exists. |

The trace is found whatever the day it was stored on. The command fails if the trace does not exist or if the destination file already exists without `--force`.

### `chronotrace:import`

Import an archive produced by `chronotrace:export` into the configured storage (local or S3/MinIO).

```bash
# Import an archive
php artisan chronotrace:import /tmp/failing-checkout.zip

# Replace a trace that already exists with the same ID
php artisan chronotrace:import /tmp/failing-checkout.zip --force

# Then replay it
php artisan chronotrace:replay ct_abc123_1730000000
```

| Option | Description |
|--------|-------------|
| `--force` | Overwrite the trace if one with the same ID already exists. |

The archive is validated before it is stored: it must be a zip file containing a `manifest.json` with a `trace_id`, `timestamp` and `environment`, and the trace ID may only contain letters, digits, `.`, `_` and `-`. The archive is never extracted to disk during import. The imported trace keeps its original ID and is stored under today's date folder, so it can be replayed right away.

**Example workflow:**
```bash
# On the production server
php artisan chronotrace:export ct_abc123_1730000000 --output=/tmp

# Copy the file (scp, CI artifact, ...), then on your machine
php artisan chronotrace:import ct_abc123_1730000000.zip
php artisan chronotrace:replay ct_abc123_1730000000 --generate-test
```

> **Security:** archives contain the captured request, response and context data (after PII scrubbing). Treat them as sensitive files when you move them between machines.

---

## 🎥 Recording Commands

### `chronotrace:record`

Start manual recording session (overrides configuration).

```bash
# Record for 30 seconds
php artisan chronotrace:record --duration=30s

# Record for 5 minutes
php artisan chronotrace:record --duration=5m

# Record for 1 hour
php artisan chronotrace:record --duration=1h

# Record until stopped manually
php artisan chronotrace:record --continuous

# Record specific routes only
php artisan chronotrace:record --routes="api/*,admin/*" --duration=10m

# Record with custom sample rate
php artisan chronotrace:record --sample-rate=0.5 --duration=1h

# Record only errors during session
php artisan chronotrace:record --errors-only --duration=30m
```

**Example Output:**
```
🎬 Starting manual recording session...
   Duration: 30 seconds
   Routes: All routes
   Sample Rate: 100%
   
⏱️  Recording active... (Press Ctrl+C to stop early)

📊 Recording complete!
   Duration: 30.2 seconds
   Traces Captured: 15
   Errors: 2
   Average Duration: 124ms
```

### Stop Recording

```bash
# Stop any active recording session
php artisan chronotrace:record --stop
```

---

## 🧹 Maintenance Commands

### `chronotrace:purge`

Clean up old traces to manage storage space.

```bash
# Remove traces older than default retention (15 days)
php artisan chronotrace:purge

# Remove traces older than specific number of days
php artisan chronotrace:purge --days=7
php artisan chronotrace:purge --days=30

# Remove all traces (be careful!)
php artisan chronotrace:purge --all

# Remove only error traces
php artisan chronotrace:purge --status=error

# Remove only successful traces
php artisan chronotrace:purge --status=success

# Remove traces for specific routes
php artisan chronotrace:purge --route="api/test/*"

# Dry run (show what would be deleted)
php artisan chronotrace:purge --dry-run

# Force deletion without confirmation
php artisan chronotrace:purge --force

# Show detailed information during purge
php artisan chronotrace:purge --verbose
```

**Example Output:**
```
🧹 Purging traces older than 15 days...

Found 145 traces to purge:
- 98 successful traces (67%)
- 47 error traces (33%)
- Total size: 23.4 MB

Proceed with deletion? (yes/no) [no]: yes

✅ Purged 145 traces (23.4 MB freed)
```

---

## 🔧 Diagnostic Commands

### `chronotrace:diagnose`

Check system status and configuration.

```bash
# Basic diagnostics
php artisan chronotrace:diagnose

# Include storage statistics
php artisan chronotrace:diagnose --storage

# Include detailed configuration
php artisan chronotrace:diagnose --config

# Check specific storage driver
php artisan chronotrace:diagnose --storage-driver=s3

# Verbose output with recommendations
php artisan chronotrace:diagnose --verbose
```

**Example Output:**
```
✅ ChronoTrace Diagnostics

📋 Configuration
   Enabled: Yes
   Mode: record_on_error
   Sample Rate: 0.1%
   Storage Driver: local

💾 Storage
   Driver: local
   Path: /app/storage/chronotrace
   Writable: Yes ✓
   Free Space: 15.2 GB
   
📊 Statistics
   Total Traces: 1,234
   Error Traces: 89 (7.2%)
   Average Size: 145 KB
   Total Size: 179 MB

⚡ Performance
   Queue Workers: 3 active ✓
   Async Storage: Enabled ✓
   Average Write Time: 12ms

⚠️  Recommendations
   - Consider increasing retention to 30 days
   - Enable Redis for better queue performance
   - Monitor storage growth rate
```

---

## 🛠️ Setup & Testing Commands

### `chronotrace:install`

Install and configure ChronoTrace.

```bash
# Basic installation
php artisan chronotrace:install

# Force reinstallation (overwrites existing config)
php artisan chronotrace:install --force

# Install with specific storage driver
php artisan chronotrace:install --storage=s3

# Install with custom configuration
php artisan chronotrace:install --config=production
```

### `chronotrace:test-internal`

Test ChronoTrace functionality.

```bash
# Basic functionality test
php artisan chronotrace:test-internal

# Test specific components
php artisan chronotrace:test-internal --component=storage
php artisan chronotrace:test-internal --component=recording
php artisan chronotrace:test-internal --component=replay

# Generate test traces for demo
php artisan chronotrace:test-internal --generate-samples=10
```

### `chronotrace:middleware-test`

Test middleware functionality and route detection.

```bash
# Test middleware on specific route
php artisan chronotrace:middleware-test /api/users

# Test with specific HTTP method
php artisan chronotrace:middleware-test /api/users --method=POST

# Test with request data
php artisan chronotrace:middleware-test /api/users --method=POST --data='{"name":"John"}'

# Test middleware chain
php artisan chronotrace:middleware-test /admin/dashboard --show-middleware
```

---

## 🎯 Advanced Usage Examples

### Debugging Production Issues

```bash
# Find error traces from last 24 hours
php artisan chronotrace:list --status=error --since="24 hours ago"

# Analyze a specific error
php artisan chronotrace:replay abc123def456 --filter=database,http

# Clean up after analysis
php artisan chronotrace:purge --status=error --days=1
```

### Performance Analysis

```bash
# Find slow requests (>1 second)
php artisan chronotrace:list --min-duration=1000

# Analyze bottlenecks
php artisan chronotrace:replay slow-trace-id --min-duration=50

# Record performance during load test
php artisan chronotrace:record --duration=10m --sample-rate=0.1
```

### Development Workflow

```bash
# Start debugging session
php artisan chronotrace:record --duration=5m

# Make test requests to your application
curl -X POST localhost:8000/api/test

# Review captured traces
php artisan chronotrace:list --limit=5

# Analyze specific trace
php artisan chronotrace:replay latest-trace-id

# Clean up when done
php artisan chronotrace:purge --days=0
```

---

## 🔗 Command Chaining

You can chain commands for complex workflows:

```bash
# Record, analyze, and clean up
php artisan chronotrace:record --duration=1m && \
php artisan chronotrace:list --limit=5 && \
php artisan chronotrace:purge --days=0

# Diagnostic workflow
php artisan chronotrace:diagnose && \
php artisan chronotrace:test-internal && \
php artisan chronotrace:list --limit=3
```

---

## 📝 Output Formats

Most commands support different output formats:

```bash
# Table format (default)
php artisan chronotrace:list

# JSON format
php artisan chronotrace:list --format=json

# CSV format
php artisan chronotrace:list --format=csv

# Save to file
php artisan chronotrace:list --format=json > traces.json
```

---

## 🚨 Common Issues

### Command Not Found
```bash
# Clear command cache
php artisan optimize:clear
composer dump-autoload
```

### Permission Denied
```bash
# Fix storage permissions
sudo chown -R www-data:www-data storage/chronotrace
```

### Memory Issues with Large Traces
```bash
# Increase memory limit temporarily
php -d memory_limit=512M artisan chronotrace:replay large-trace-id
```

---

## 📚 Related Documentation

- **[Basic Usage](Basic-Usage.md)** - Learn fundamental workflows
- **[Configuration](Configuration.md)** - Configure command behavior
- **[Troubleshooting](Troubleshooting.md)** - Solve common issues

---

**Need help with a specific command?** Use `php artisan help chronotrace:command-name` for detailed usage information.
