# S3 & MinIO Storage

Complete guide for configuring ChronoTrace with S3-compatible storage backends.

## Current Implementation

✅ **ChronoTrace fully supports S3 and MinIO** with the following implementation:

### Automatic Configuration
- ✅ Automatic mapping `'storage' => 's3'` to Laravel disk
- ✅ Dynamic S3/MinIO disk configuration  
- ✅ Custom endpoint support (MinIO)
- ✅ Path prefix support
- ✅ Compatible with S3 API and alternatives

## Configuration

### 1. AWS S3 Setup

**config/chronotrace.php:**
```php
'storage' => 's3',
's3' => [
    'bucket' => 'my-chronotrace-bucket',
    'region' => 'us-east-1',
    'path_prefix' => 'traces',
],
```

**Environment variables:**
```env
CHRONOTRACE_STORAGE=s3
CHRONOTRACE_S3_BUCKET=my-chronotrace-bucket
CHRONOTRACE_S3_REGION=us-east-1
CHRONOTRACE_S3_PREFIX=traces

# AWS Credentials
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
```

### 2. MinIO Setup

**config/chronotrace.php:**
```php
'storage' => 's3',
's3' => [
    'bucket' => 'chronotrace',
    'region' => 'us-east-1',
    'endpoint' => 'https://minio.example.com',
    'path_prefix' => 'traces',
],
```

**Environment variables:**
```env
CHRONOTRACE_STORAGE=s3
CHRONOTRACE_S3_BUCKET=chronotrace
CHRONOTRACE_S3_REGION=us-east-1
CHRONOTRACE_S3_ENDPOINT=https://minio.example.com
CHRONOTRACE_S3_PREFIX=traces

# MinIO Credentials
AWS_ACCESS_KEY_ID=minio_access_key
AWS_SECRET_ACCESS_KEY=minio_secret_key
```

## Supported Features

### ✅ Implemented Features
- [x] ZIP trace storage
- [x] Date-based trace listing
- [x] Automatic purging
- [x] Compression
- [x] Asynchronous storage
- [x] Custom endpoint support (MinIO)
- [x] Automatic Laravel disk configuration
- [x] Private visibility by default

### 🔄 Automatic Configuration
The ServiceProvider automatically configures:
```php
// S3 disk created dynamically: 'chronotrace_s3'
'filesystems.disks.chronotrace_s3' => [
    'driver' => 's3',
    'bucket' => config('chronotrace.s3.bucket'),
    'region' => config('chronotrace.s3.region'),
    'endpoint' => config('chronotrace.s3.endpoint'), // For MinIO
    'use_path_style_endpoint' => true, // If custom endpoint
    'root' => config('chronotrace.s3.path_prefix'),
    'visibility' => 'private',
]
```

## Testing Configuration

```bash
# Test with AWS S3
aws s3 ls s3://my-chronotrace-bucket/

# Test with MinIO
mc ls minio/chronotrace/

# Test ChronoTrace
php artisan chronotrace:list
```

## Required S3 Permissions

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::my-chronotrace-bucket",
                "arn:aws:s3:::my-chronotrace-bucket/*"
            ]
        }
    ]
}
```

## MinIO Installation (Docker)

```bash
# Simple MinIO setup
docker run -d \
  --name minio \
  -p 9000:9000 \
  -p 9001:9001 \
  -e MINIO_ROOT_USER=admin \
  -e MINIO_ROOT_PASSWORD=password123 \
  minio/minio server /data --console-address ":9001"

# Create bucket
mc alias set local http://localhost:9000 admin password123
mc mb local/chronotrace
```

## Docker Compose Example

```yaml
version: '3.8'
services:
  minio:
    image: minio/minio:latest
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: admin
      MINIO_ROOT_PASSWORD: password123
    volumes:
      - minio_data:/data
    command: server /data --console-address ":9001"
    
  app:
    image: your-laravel-app
    environment:
      CHRONOTRACE_STORAGE: s3
      CHRONOTRACE_S3_BUCKET: chronotrace
      CHRONOTRACE_S3_ENDPOINT: http://minio:9000
      AWS_ACCESS_KEY_ID: admin
      AWS_SECRET_ACCESS_KEY: password123
    depends_on:
      - minio

volumes:
  minio_data:
```

## Troubleshooting

### Error: "Bucket not found"
```bash
# Check configuration
php artisan config:show chronotrace.s3

# Create bucket
aws s3 mb s3://my-chronotrace-bucket
```

### Error: "Access Denied"
```bash
# Verify credentials
aws s3 ls s3://my-chronotrace-bucket/

# Test MinIO connectivity
curl -I https://minio.example.com
```

### Error: "Invalid endpoint"
```bash
# For MinIO, verify endpoint
ping minio.example.com

# Test with curl
curl -I https://minio.example.com/health/live
```

### Connection Issues

**Check network connectivity:**
```bash
# Test DNS resolution
nslookup minio.example.com

# Test port connectivity
telnet minio.example.com 9000
```

**Debug SSL issues:**
```bash
# Check SSL certificate
openssl s_client -connect minio.example.com:443 -servername minio.example.com
```

## Performance Optimization

### Recommended Settings

**Compression:**
```php
'compression' => [
    'enabled' => true,
    'level' => 9, // Maximum for S3
],
```

**Asynchronous storage:**
```php
'async_storage' => true,
'queue_connection' => 'redis',
```

**Multipart upload:**
- Automatically enabled for files > 5MB
- Improves reliability and performance

### Monitoring

**AWS CloudWatch metrics:**
- Monitor bucket operations
- Track storage usage
- Set up alerts for errors

**MinIO metrics:**
```bash
# Enable MinIO metrics
mc admin info minio/
```

## Security

### Recommendations
1. **Encryption at rest:** Enable in S3/MinIO
2. **HTTPS:** Always use HTTPS endpoints
3. **IAM Roles:** Prefer over access keys in production
4. **VPC Endpoints:** For AWS S3 in production
5. **Monitoring:** Enable access logs

### Secure Configuration
```php
's3' => [
    'bucket' => 'chronotrace-encrypted',
    'region' => 'us-east-1',
    'endpoint' => 'https://s3.amazonaws.com', // HTTPS required
    'server_side_encryption' => 'AES256',
],
```

### IAM Role Configuration (Production)

**For EC2 instances:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::my-chronotrace-bucket/*"
        },
        {
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::my-chronotrace-bucket"
        }
    ]
}
```

## Advanced Configuration

### Cross-Region Replication

**For AWS S3:**
```json
{
    "Role": "arn:aws:iam::account:role/replication-role",
    "Rules": [
        {
            "Status": "Enabled",
            "Priority": 1,
            "Filter": {"Prefix": "traces/"},
            "Destination": {
                "Bucket": "arn:aws:s3:::backup-bucket",
                "StorageClass": "STANDARD_IA"
            }
        }
    ]
}
```

### Lifecycle Policies

**Automatic cleanup:**
```json
{
    "Rules": [
        {
            "Status": "Enabled",
            "Filter": {"Prefix": "traces/"},
            "Transitions": [
                {
                    "Days": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "Days": 90,
                    "StorageClass": "GLACIER"
                }
            ],
            "Expiration": {
                "Days": 365
            }
        }
    ]
}
```

## Cost Optimization

### Storage Classes
- **Standard:** For active traces (0-30 days)
- **Standard-IA:** For older traces (30-90 days)
- **Glacier:** For archival (90+ days)

### MinIO Erasure Coding
```bash
# Configure erasure coding for data protection
minio server /data{1...8}
```

## Next Steps

- **[Configure basic storage options](Storage)**
- **[Learn about security features](Security)**
- **[Explore troubleshooting guides](Troubleshooting)**
