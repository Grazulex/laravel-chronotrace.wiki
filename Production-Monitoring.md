# Production Monitoring

Learn how to effectively use ChronoTrace for production monitoring and issue detection.

## Production Setup

### Initial Installation and Validation

```bash
# Install and configure ChronoTrace
composer require --dev grazulex/laravel-chronotrace
php artisan chronotrace:install

# Validate production configuration
php artisan chronotrace:diagnose

# Test middleware in production environment
php artisan chronotrace:test-middleware
```

## Production Configuration

### Recommended Production Setup

```env
# Minimal performance impact
CHRONOTRACE_ENABLED=true
CHRONOTRACE_MODE=record_on_error
CHRONOTRACE_STORAGE=s3
CHRONOTRACE_S3_BUCKET=prod-chronotrace
CHRONOTRACE_S3_REGION=us-west-2
CHRONOTRACE_RETENTION_DAYS=30
CHRONOTRACE_AUTO_PURGE=true

# Optimize for performance
CHRONOTRACE_ASYNC_STORAGE=true
CHRONOTRACE_QUEUE_CONNECTION=redis
CHRONOTRACE_QUEUE=chronotrace

# Capture only essential events
CHRONOTRACE_CAPTURE_DATABASE=true
CHRONOTRACE_CAPTURE_CACHE=false
CHRONOTRACE_CAPTURE_HTTP=true
CHRONOTRACE_CAPTURE_JOBS=true
CHRONOTRACE_CAPTURE_EVENTS=false
```

### High-Traffic Configuration

For applications with high traffic, use sampling:

```env
CHRONOTRACE_MODE=sample
CHRONOTRACE_SAMPLE_RATE=0.0001  # 0.01% of requests
```

Or target specific critical endpoints:

```php
// config/chronotrace.php
'mode' => 'targeted',
'targets' => [
    'routes' => [
        'api/v1/payments/*',
        'api/v1/orders/*',
        'checkout/*',
    ],
],
```

## Error Monitoring

### Automatic Error Capture

With `record_on_error` mode, ChronoTrace automatically captures traces when 5xx errors occur:

```bash
# List recent error traces
php artisan chronotrace:list --limit=20

# Analyze a specific error
php artisan chronotrace:replay {error-trace-id}
```

### Error Analysis Workflow

**1. Get Error Overview:**
```bash
php artisan chronotrace:replay {trace-id}
```

Look for:
- Response status (500, 502, 503, etc.)
- Duration (timeouts?)
- Memory usage (memory issues?)

**2. Check Database Issues:**
```bash
php artisan chronotrace:replay {trace-id} --db
```

Common database problems:
- Deadlocks
- Connection timeouts
- Slow queries causing timeouts
- Failed transactions

**3. Check External Services:**
```bash
php artisan chronotrace:replay {trace-id} --http
```

External service issues:
- API timeouts
- Service unavailability (404, 503)
- Authentication failures (401, 403)

**4. Check Background Jobs:**
```bash
php artisan chronotrace:replay {trace-id} --jobs
```

Job-related issues:
- Job failures
- Queue connection problems
- Job timeouts

## Monitoring Scripts

### Daily Error Report

```bash
#!/bin/bash
# daily-error-report.sh

echo "=== Daily ChronoTrace Error Report ==="
echo "Date: $(date)"
echo

# First validate ChronoTrace is working
php artisan chronotrace:diagnose > /dev/null 2>&1
if [ $? -ne 0 ]; then
    echo "❌ ChronoTrace configuration issues detected"
    php artisan chronotrace:diagnose
    exit 1
fi

# Count traces from last 24 hours
TRACE_COUNT=$(php artisan chronotrace:list --limit=1000 | grep "$(date +%Y-%m-%d)" | wc -l)
echo "Total traces today: $TRACE_COUNT"

if [ $TRACE_COUNT -eq 0 ]; then
    echo "No errors recorded today!"
    exit 0
fi

echo
echo "Recent error traces:"
php artisan chronotrace:list --limit=10

echo
echo "=== Analysis Recommendations ==="
echo "Run these commands to analyze errors:"

php artisan chronotrace:list --limit=5 | tail -n +4 | head -n -1 | while read line; do
    trace_id=$(echo $line | awk '{print $2}')
    echo "php artisan chronotrace:replay $trace_id"
done
```

### Performance Alert Script

```bash
#!/bin/bash
# performance-alert.sh

THRESHOLD=5000  # 5 seconds in milliseconds

echo "Checking for slow requests..."

php artisan chronotrace:list --limit=50 | tail -n +4 | head -n -1 | while read line; do
    trace_id=$(echo $line | awk '{print $2}')
    
    # Get duration from trace
    duration=$(php artisan chronotrace:replay $trace_id | grep "Duration:" | awk '{print $3}' | sed 's/ms//')
    
    if [ "$duration" -gt "$THRESHOLD" ]; then
        echo "ALERT: Slow request detected"
        echo "Trace ID: $trace_id"
        echo "Duration: ${duration}ms"
        echo "Analyze with: php artisan chronotrace:replay $trace_id"
        echo "---"
    fi
done
```

### External Service Health Check

```bash
#!/bin/bash
# external-service-health.sh

echo "=== External Service Health Check ==="

# Get recent traces with HTTP events
php artisan chronotrace:list --limit=20 | tail -n +4 | head -n -1 | while read line; do
    trace_id=$(echo $line | awk '{print $2}')
    
    # Check for HTTP failures
    failures=$(php artisan chronotrace:replay $trace_id --http 2>/dev/null | grep -c -E "(Failed|[45][0-9][0-9])")
    
    if [ "$failures" -gt 0 ]; then
        echo "⚠️ External service failures in trace: $trace_id"
        php artisan chronotrace:replay $trace_id --http | grep -E "(Failed|[45][0-9][0-9])"
        echo "---"
    fi
done
```

## Real-Time Monitoring

### Log Integration

**Laravel log monitoring:**
```bash
# Monitor Laravel logs and correlate with traces
tail -f storage/logs/laravel.log | while read line; do
    if echo "$line" | grep -q "ERROR"; then
        echo "Error detected in logs - checking recent traces:"
        php artisan chronotrace:list --limit=3
    fi
done
```

### Slack Notifications

**Send alerts to Slack:**
```bash
#!/bin/bash
# slack-error-alert.sh

WEBHOOK_URL="https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK"

# Check for recent errors
ERROR_COUNT=$(php artisan chronotrace:list --limit=10 | grep -c "$(date +%Y-%m-%d)")

if [ "$ERROR_COUNT" -gt 5 ]; then
    message="🚨 High error rate detected: $ERROR_COUNT errors in the last 10 traces"
    
    curl -X POST -H 'Content-type: application/json' \
        --data "{\"text\":\"$message\"}" \
        $WEBHOOK_URL
fi
```

### Email Reports

**Automated email reports:**
```php
<?php
// app/Console/Commands/ChronoTraceReport.php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Mail;

class ChronoTraceReport extends Command
{
    protected $signature = 'chronotrace:email-report {email}';
    protected $description = 'Send ChronoTrace error report via email';

    public function handle()
    {
        $email = $this->argument('email');
        
        // Get recent traces
        $output = shell_exec('php artisan chronotrace:list --limit=50');
        $traceCount = substr_count($output, '│') - 2; // Exclude header/footer
        
        if ($traceCount > 0) {
            Mail::raw("ChronoTrace Report\n\nErrors detected: $traceCount\n\n$output", 
                function ($message) use ($email) {
                    $message->to($email)
                           ->subject('ChronoTrace Error Report - ' . date('Y-m-d'));
                });
            
            $this->info("Report sent to $email");
        } else {
            $this->info("No errors to report");
        }
    }
}
```

## Performance Monitoring

### Database Performance

```bash
#!/bin/bash
# database-performance-monitor.sh

echo "=== Database Performance Monitor ==="

# Check recent traces for database issues
php artisan chronotrace:list --limit=20 | tail -n +4 | head -n -1 | while read line; do
    trace_id=$(echo $line | awk '{print $2}')
    
    # Count database queries
    query_count=$(php artisan chronotrace:replay $trace_id --db 2>/dev/null | grep -c "Query:")
    
    # Check for slow queries
    slow_queries=$(php artisan chronotrace:replay $trace_id --db 2>/dev/null | grep -c "[0-9]{3,}ms")
    
    if [ "$query_count" -gt 50 ]; then
        echo "⚠️ High query count in trace $trace_id: $query_count queries"
    fi
    
    if [ "$slow_queries" -gt 0 ]; then
        echo "🐌 Slow queries detected in trace $trace_id: $slow_queries slow queries"
        echo "Analyze with: php artisan chronotrace:replay $trace_id --db"
    fi
done
```

### Memory Usage Monitoring

```bash
#!/bin/bash
# memory-monitor.sh

MEMORY_THRESHOLD=128  # MB

echo "=== Memory Usage Monitor ==="

php artisan chronotrace:list --limit=20 | tail -n +4 | head -n -1 | while read line; do
    trace_id=$(echo $line | awk '{print $2}')
    
    # Extract memory usage (assuming it's in MB)
    memory=$(php artisan chronotrace:replay $trace_id | grep "Memory:" | awk '{print $3}' | sed 's/MB//')
    
    if [ ! -z "$memory" ] && [ $(echo "$memory > $MEMORY_THRESHOLD" | bc) -eq 1 ]; then
        echo "⚠️ High memory usage in trace $trace_id: ${memory}MB"
        echo "Analyze with: php artisan chronotrace:replay $trace_id --detailed"
    fi
done
```

## Alerting Integration

### Prometheus Metrics

**Export metrics for Prometheus:**
```bash
#!/bin/bash
# chronotrace-metrics.sh

# Create metrics file for Prometheus
METRICS_FILE="/var/lib/prometheus/node-exporter/chronotrace.prom"

# Count recent errors
ERROR_COUNT=$(php artisan chronotrace:list --limit=100 | grep -c "$(date +%Y-%m-%d)")

# Calculate average response time
AVG_RESPONSE_TIME=$(php artisan chronotrace:list --limit=10 | tail -n +4 | head -n -1 | while read line; do
    trace_id=$(echo $line | awk '{print $2}')
    php artisan chronotrace:replay $trace_id | grep "Duration:" | awk '{print $3}' | sed 's/ms//'
done | awk '{sum+=$1; count++} END {if(count>0) print sum/count; else print 0}')

# Write metrics
cat > $METRICS_FILE << EOF
# HELP chronotrace_errors_total Total number of errors captured by ChronoTrace
# TYPE chronotrace_errors_total counter
chronotrace_errors_total $ERROR_COUNT

# HELP chronotrace_avg_response_time_ms Average response time in milliseconds
# TYPE chronotrace_avg_response_time_ms gauge
chronotrace_avg_response_time_ms $AVG_RESPONSE_TIME
EOF
```

### Custom Dashboard Integration

**Export data for dashboards:**
```bash
#!/bin/bash
# dashboard-export.sh

# Export recent trace data as JSON for dashboard consumption
php artisan chronotrace:list --limit=50 --format=json > /var/www/dashboard/chronotrace-data.json

# Create summary statistics
cat > /var/www/dashboard/chronotrace-stats.json << EOF
{
  "timestamp": "$(date -Iseconds)",
  "total_traces": $(php artisan chronotrace:list --limit=1000 | grep -c "│" || echo 0),
  "errors_today": $(php artisan chronotrace:list --limit=1000 | grep -c "$(date +%Y-%m-%d)" || echo 0),
  "avg_response_time": $(php artisan chronotrace:list --limit=10 | tail -n +4 | head -n -1 | while read line; do
    trace_id=$(echo $line | awk '{print $2}')
    php artisan chronotrace:replay $trace_id | grep "Duration:" | awk '{print $3}' | sed 's/ms//'
  done | awk '{sum+=$1; count++} END {if(count>0) print sum/count; else print 0}')
}
EOF
```

## Automation with Cron

**crontab configuration:**
```bash
# Check for errors every 15 minutes
*/15 * * * * /path/to/check-errors.sh

# Daily error report at 9 AM
0 9 * * * /path/to/daily-error-report.sh | mail -s "Daily ChronoTrace Report" ops@company.com

# Performance check every hour
0 * * * * /path/to/performance-alert.sh

# Weekly cleanup
0 0 * * 0 php /path/to/artisan chronotrace:purge --days=30 --confirm
```

## Emergency Response

### Incident Response Workflow

**1. Detect Issue:**
```bash
# Quick health check
php artisan chronotrace:diagnose

# Check recent errors
php artisan chronotrace:list --limit=10
```

**2. Analyze Critical Errors:**
```bash
# Get the most recent error
TRACE_ID=$(php artisan chronotrace:list --limit=1 --full-id | grep "│" | head -1 | awk '{print $2}')

# Full analysis
php artisan chronotrace:replay $TRACE_ID --detailed --context --headers --content --bindings
```

**3. Generate Incident Report:**
```bash
# Export detailed trace for incident report
php artisan chronotrace:replay $TRACE_ID --format=json > incident-$TRACE_ID.json

# Generate human-readable report
php artisan chronotrace:replay $TRACE_ID --detailed > incident-$TRACE_ID.txt
```

## Best Practices

### 1. Minimal Performance Impact
- Use `record_on_error` mode in production
- Enable async storage with Redis queues
- Disable non-essential event capture

### 2. Storage Management
- Set appropriate retention periods
- Use S3 lifecycle policies for cost optimization
- Monitor storage usage regularly

### 3. Alert Fatigue Prevention
- Set reasonable thresholds
- Use sampling for high-traffic applications
- Focus on actionable alerts

### 4. Security Considerations
- Enable PII scrubbing
- Use secure storage (S3 with encryption)
- Restrict access to trace data

## Next Steps

- **[Configure advanced security settings](Security)**
- **[Learn about custom storage options](Custom-Storage)**
- **[Explore development workflows](Development-Workflow)**
