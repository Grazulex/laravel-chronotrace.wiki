# Custom Storage

Complete guide for configuring custom storage backends for Laravel ChronoTrace, including AWS S3, MinIO, and custom solutions.

## AWS S3 Storage Setup

### 1. Create and Configure S3 Bucket

**Create S3 Bucket:**
```bash
# Using AWS CLI
aws s3 mb s3://your-chronotrace-bucket --region us-east-1

# Enable versioning (optional)
aws s3api put-bucket-versioning --bucket your-chronotrace-bucket \
    --versioning-configuration Status=Enabled

# Set lifecycle policy for automatic cleanup
aws s3api put-bucket-lifecycle-configuration --bucket your-chronotrace-bucket \
    --lifecycle-configuration file://lifecycle-policy.json
```

**lifecycle-policy.json:**
```json
{
    "Rules": [
        {
            "ID": "ChronoTraceCleanup",
            "Status": "Enabled",
            "Filter": {
                "Prefix": "traces/"
            },
            "Expiration": {
                "Days": 30
            },
            "NoncurrentVersionExpiration": {
                "NoncurrentDays": 7
            }
        }
    ]
}
```

### 2. Configure IAM Permissions

**Create IAM Policy:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ChronoTraceS3Access",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::your-chronotrace-bucket",
                "arn:aws:s3:::your-chronotrace-bucket/*"
            ]
        }
    ]
}
```

**Create IAM Role (for EC2/ECS):**
```bash
# Create role
aws iam create-role --role-name ChronoTraceRole \
    --assume-role-policy-document file://trust-policy.json

# Attach policy
aws iam attach-role-policy --role-name ChronoTraceRole \
    --policy-arn arn:aws:iam::123456789012:policy/ChronoTraceS3Policy

# Create instance profile
aws iam create-instance-profile --instance-profile-name ChronoTraceProfile
aws iam add-role-to-instance-profile --instance-profile-name ChronoTraceProfile \
    --role-name ChronoTraceRole
```

### 3. Laravel Configuration

**Environment Variables:**
```env
# AWS S3 Configuration
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_DEFAULT_REGION=us-east-1

# ChronoTrace S3 Settings
CHRONOTRACE_STORAGE=s3
CHRONOTRACE_S3_BUCKET=your-chronotrace-bucket
CHRONOTRACE_S3_REGION=us-east-1
CHRONOTRACE_S3_PREFIX=traces
```

**config/chronotrace.php:**
```php
return [
    'storage' => env('CHRONOTRACE_STORAGE', 's3'),
    
    's3' => [
        'bucket' => env('CHRONOTRACE_S3_BUCKET', 'chronotrace'),
        'region' => env('CHRONOTRACE_S3_REGION', 'us-east-1'),
        'path_prefix' => env('CHRONOTRACE_S3_PREFIX', 'traces'),
    ],
    
    'compression' => [
        'enabled' => true,
        'level' => 6, // Good balance of compression and speed
    ],
    
    'async_storage' => true, // Recommended for S3
];
```

## MinIO Self-Hosted S3 Setup

### 1. MinIO Server Installation

**Docker Compose Setup:**
```yaml
version: '3.8'
services:
  minio:
    image: minio/minio:latest
    container_name: chronotrace-minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: chronotrace-admin
      MINIO_ROOT_PASSWORD: chronotrace-secret-key
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s
      retries: 3

volumes:
  minio_data:
```

**Start MinIO:**
```bash
docker-compose up -d minio
```

### 2. Configure MinIO Bucket

**Create Bucket via Web Interface:**
1. Open http://localhost:9001
2. Login with admin credentials
3. Create bucket named `chronotrace`
4. Set bucket policy to allow read/write

**Or via MinIO Client:**
```bash
# Install MinIO client
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
sudo mv mc /usr/local/bin/

# Configure MinIO client
mc alias set local http://localhost:9000 chronotrace-admin chronotrace-secret-key

# Create bucket
mc mb local/chronotrace

# Set bucket policy
mc policy set public local/chronotrace
```

### 3. Laravel MinIO Configuration

**Environment Variables:**
```env
# MinIO Configuration
AWS_ACCESS_KEY_ID=chronotrace-admin
AWS_SECRET_ACCESS_KEY=chronotrace-secret-key
AWS_DEFAULT_REGION=us-east-1

# ChronoTrace MinIO Settings
CHRONOTRACE_STORAGE=s3
CHRONOTRACE_S3_BUCKET=chronotrace
CHRONOTRACE_S3_REGION=us-east-1
CHRONOTRACE_S3_ENDPOINT=http://localhost:9000
CHRONOTRACE_S3_PREFIX=traces
```

## Multi-Environment Storage Strategy

### Development Environment

**Local Storage for Development:**
```php
// config/chronotrace.php
if (app()->environment('local')) {
    return [
        'storage' => 'local',
        'path' => storage_path('chronotrace'),
        'compression' => ['enabled' => false],
        'async_storage' => false,
    ];
}
```

### Staging with Shared MinIO

**Staging Configuration:**
```env
CHRONOTRACE_STORAGE=s3
CHRONOTRACE_S3_BUCKET=chronotrace-staging
CHRONOTRACE_S3_ENDPOINT=https://minio-staging.yourcompany.com
CHRONOTRACE_S3_PREFIX=staging/traces
```

### Production with AWS S3

**Production Configuration:**
```env
CHRONOTRACE_STORAGE=s3
CHRONOTRACE_S3_BUCKET=chronotrace-production
CHRONOTRACE_S3_REGION=us-east-1
CHRONOTRACE_S3_PREFIX=production/traces
```

## Custom Storage Driver

### Creating a Custom Storage Driver

**1. Create Custom Storage Class:**
```php
<?php

namespace App\Services\ChronoTrace;

use Grazulex\LaravelChronotrace\Storage\TraceStorageInterface;
use Grazulex\LaravelChronotrace\Models\TraceData;

class DatabaseTraceStorage implements TraceStorageInterface
{
    public function store(string $traceId, TraceData $data): bool
    {
        try {
            \DB::table('chronotrace_traces')->insert([
                'trace_id' => $traceId,
                'data' => json_encode($data),
                'created_at' => now(),
                'updated_at' => now(),
            ]);
            
            return true;
        } catch (\Exception $e) {
            \Log::error('Failed to store trace in database', [
                'trace_id' => $traceId,
                'error' => $e->getMessage()
            ]);
            
            return false;
        }
    }

    public function retrieve(string $traceId): ?TraceData
    {
        $record = \DB::table('chronotrace_traces')
            ->where('trace_id', $traceId)
            ->first();

        if (!$record) {
            return null;
        }

        $data = json_decode($record->data, true);
        return new TraceData($data);
    }

    public function list(): array
    {
        return \DB::table('chronotrace_traces')
            ->orderBy('created_at', 'desc')
            ->limit(100)
            ->get()
            ->map(function ($record) {
                return [
                    'trace_id' => $record->trace_id,
                    'created_at' => strtotime($record->created_at),
                    'size' => strlen($record->data),
                ];
            })
            ->toArray();
    }

    public function delete(string $traceId): bool
    {
        return \DB::table('chronotrace_traces')
            ->where('trace_id', $traceId)
            ->delete() > 0;
    }
}
```

**2. Create Migration:**
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up()
    {
        Schema::create('chronotrace_traces', function (Blueprint $table) {
            $table->id();
            $table->string('trace_id', 36)->unique();
            $table->longText('data');
            $table->timestamps();
            
            $table->index('created_at');
        });
    }

    public function down()
    {
        Schema::dropIfExists('chronotrace_traces');
    }
};
```

**3. Register Custom Storage:**
```php
// app/Providers/AppServiceProvider.php
use App\Services\ChronoTrace\DatabaseTraceStorage;
use Grazulex\LaravelChronotrace\Storage\TraceStorage;

public function register()
{
    if (config('chronotrace.storage') === 'database') {
        $this->app->singleton(TraceStorage::class, function ($app) {
            return new DatabaseTraceStorage();
        });
    }
}
```

## Storage Performance Optimization

### Compression Configuration

**Optimal Compression Settings:**
```php
'compression' => [
    'enabled' => true,
    'level' => 6, // Balance between compression ratio and speed
    'max_payload_size' => 1024 * 1024, // 1MB - store larger payloads separately
],
```

**Compression Level Guide:**
- **Level 1**: Fastest compression, larger files
- **Level 6**: Good balance (recommended)
- **Level 9**: Maximum compression, slower

### Async Storage Configuration

**Queue-Based Storage:**
```php
'async_storage' => true,
'queue_connection' => 'redis', // Use Redis for better performance
'queue_name' => 'chronotrace',
'queue_fallback' => true, // Fallback to sync if queue fails
```

**Queue Worker Optimization:**
```bash
# Run dedicated queue worker for ChronoTrace
php artisan queue:work --queue=chronotrace --sleep=3 --tries=3 --max-time=3600

# Monitor queue performance
php artisan queue:monitor chronotrace --max=100
```

## Storage Monitoring and Maintenance

### S3 Cost Optimization

**S3 Lifecycle Policy:**
```json
{
    "Rules": [
        {
            "ID": "ChronoTraceLifecycle",
            "Status": "Enabled",
            "Filter": {"Prefix": "traces/"},
            "Transitions": [
                {
                    "Days": 7,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "Days": 30,
                    "StorageClass": "GLACIER"
                }
            ],
            "Expiration": {
                "Days": 90
            }
        }
    ]
}
```

### Storage Health Monitoring

**Storage Health Check Script:**
```bash
#!/bin/bash
# storage-health-check.sh

echo "🗄️ ChronoTrace Storage Health Check"
echo "==================================="

# Check configuration
echo "📊 Storage Configuration:"
php artisan config:show chronotrace.storage
php artisan config:show chronotrace.s3

# Test storage connectivity
echo ""
echo "🔗 Connectivity Test:"
php artisan chronotrace:diagnose | grep -A 10 "Storage Configuration"

# Check recent traces
echo ""
echo "📋 Recent Traces:"
TRACE_COUNT=$(php artisan chronotrace:list --limit=10 | grep -c "│")
echo "Recent traces: $TRACE_COUNT"

# For S3, check bucket size
if [ "$(php artisan config:show chronotrace.storage)" = "s3" ]; then
    BUCKET=$(php artisan config:show chronotrace.s3.bucket)
    echo ""
    echo "📦 S3 Bucket Size:"
    aws s3 ls s3://$BUCKET/traces/ --recursive --summarize | tail -2
fi

# Storage usage for local storage
if [ "$(php artisan config:show chronotrace.storage)" = "local" ]; then
    echo ""
    echo "💾 Local Storage Usage:"
    du -sh storage/chronotrace/
    echo "File count: $(find storage/chronotrace/ -type f | wc -l)"
fi
```

### Automated Cleanup

**Cleanup Script:**
```bash
#!/bin/bash
# cleanup-old-traces.sh

RETENTION_DAYS=${1:-30}

echo "🧹 Cleaning up traces older than $RETENTION_DAYS days"

# ChronoTrace built-in cleanup
php artisan chronotrace:purge --days=$RETENTION_DAYS --confirm

# For S3, clean up old uploads
if [ "$(php artisan config:show chronotrace.storage)" = "s3" ]; then
    BUCKET=$(php artisan config:show chronotrace.s3.bucket)
    aws s3api list-multipart-uploads --bucket $BUCKET --query 'Uploads[?Initiated<`2024-01-01`]'
fi
```

### Production Configuration Template

**Complete production configuration:**
```php
// config/chronotrace.php
return [
    'enabled' => env('CHRONOTRACE_ENABLED', false),
    'mode' => env('CHRONOTRACE_MODE', 'url'),
    'storage' => env('CHRONOTRACE_STORAGE', 's3'),
    
    's3' => [
        'bucket' => env('CHRONOTRACE_S3_BUCKET'),
        'region' => env('CHRONOTRACE_S3_REGION', 'us-east-1'),
        'endpoint' => env('CHRONOTRACE_S3_ENDPOINT'),
        'path_prefix' => env('CHRONOTRACE_S3_PREFIX', 'production/traces'),
    ],
    
    'compression' => [
        'enabled' => true,
        'level' => 6,
        'max_payload_size' => 1024 * 1024, // 1MB
    ],
    
    'async_storage' => true,
    'queue_connection' => 'redis',
    'queue_name' => 'chronotrace',
    
    'retention' => [
        'days' => 30,
        'auto_cleanup' => true,
    ],
    
    'security' => [
        'pii_scrubbing' => true,
        'encrypt_storage' => true,
        'access_control' => 'admin',
    ],
];
```

## Next Steps

- **[Learn about S3 and MinIO specifics](S3-MinIO-Storage)**
- **[Configure security settings](Security)**
- **[Set up production monitoring](Production-Monitoring)**
