# Choosing the Right Command

This guide helps you understand when to use each ChronoTrace command for different scenarios.

## Command Categories

ChronoTrace commands fall into two main categories:

### 🎯 Recording Commands - Capture Real Application Data
These commands work with **real HTTP requests** and **actual application workflows**.

### 🧪 Testing Commands - Validate Configuration
These commands generate **test data** to ensure ChronoTrace is **properly configured**.

---

## Recording Commands

### `chronotrace:record` - Debug Real Issues

**Purpose**: Capture real HTTP requests as they execute in your application.

**When to use**:
- 🐛 Debugging a specific bug or error
- 📊 Analyzing performance issues
- 🔍 Understanding user workflows
- 🚨 Investigating production problems
- 📈 Monitoring API behavior

**Examples**:
```bash
# Debug a failing API endpoint
php artisan chronotrace:record /api/orders/123

# Analyze slow checkout process
php artisan chronotrace:record /checkout --method=POST --data='{"cart": [...]}'

# Investigate authentication issues
php artisan chronotrace:record /api/profile --headers='{"Authorization": "Bearer token"}'
```

**What you get**:
- Real database queries from your business logic
- Actual cache operations during request processing  
- Genuine HTTP calls to external services
- True performance metrics and memory usage
- Complete request/response cycle with real data

---

## Testing Commands

### `chronotrace:test-internal` - Validate Configuration

**Purpose**: Test that ChronoTrace can properly capture internal Laravel operations.

**When to use**:
- ✅ After installing ChronoTrace
- 🔧 After changing configuration
- 🚀 In CI/CD pipelines
- 📦 When working in package development
- 🧪 To verify event listeners are working

**Examples**:
```bash
# Test all capture mechanisms
php artisan chronotrace:test-internal

# Test only database capture
php artisan chronotrace:test-internal --with-db

# Test cache and events
php artisan chronotrace:test-internal --with-cache --with-events
```

**What you get**:
- Artificial test queries to verify DB capture
- Synthetic cache operations to test cache listeners
- Mock events to validate event capture
- Configuration validation and error reporting
- Proof that ChronoTrace is working correctly

### `chronotrace:test-middleware` - Validate HTTP Capture

**Purpose**: Test that the middleware is properly installed and can capture HTTP requests.

**When to use**:
- ✅ After middleware installation
- 🔧 When middleware seems inactive
- 🚀 In automated testing
- 📊 To verify HTTP capture works

### `chronotrace:diagnose` - System Health Check

**Purpose**: Comprehensive system and configuration analysis.

**When to use**:
- 🔍 When something doesn't work as expected
- ⚙️ Before production deployment
- 🚨 When troubleshooting issues
- 📋 For system health reporting

---

## Decision Matrix

| Your Goal | Use This Command | Why |
|-----------|------------------|-----|
| **"My API endpoint is broken"** | `chronotrace:record /api/broken-endpoint` | Captures the real problem with actual data |
| **"Is ChronoTrace working?"** | `chronotrace:test-internal` | Validates configuration without needing real traffic |
| **"The checkout is slow"** | `chronotrace:record /checkout --method=POST` | Shows real performance bottlenecks |
| **"I just installed ChronoTrace"** | `chronotrace:test-internal` | Confirms everything is set up correctly |
| **"Database queries aren't showing"** | `chronotrace:test-internal --with-db` | Tests DB event capture specifically |
| **"Production is having issues"** | `chronotrace:record /problematic-url` | Captures real production behavior |
| **"CI needs to verify setup"** | `chronotrace:test-internal` | Automated validation without side effects |

## Typical Workflows

### 🚀 Initial Setup
1. Install: `chronotrace:install`
2. Validate: `chronotrace:test-internal`
3. Check health: `chronotrace:diagnose`

### 🐛 Production Debugging  
1. Identify issue endpoint
2. Record: `chronotrace:record /problematic-endpoint`
3. Analyze: `chronotrace:replay {trace-id}`
4. Generate tests: `chronotrace:replay {trace-id} --generate-test`

### 🔧 Configuration Changes
1. Make config changes
2. Validate: `chronotrace:test-internal`
3. Test middleware: `chronotrace:test-middleware`
4. Health check: `chronotrace:diagnose`

### 📦 Package Development
1. Use: `chronotrace:test-internal` (works in package context)
2. Avoid: `chronotrace:record` (needs full Laravel app)

## Key Insights

💡 **Real vs Test Data**: `record` gives you real insights into actual problems, while `test-internal` gives you confidence that the tool works.

💡 **Environment Context**: `test-internal` works everywhere (even packages), while `record` needs a complete Laravel application.

💡 **Purpose Alignment**: Use `record` for debugging and `test-internal` for validation.

💡 **Complementary Tools**: Both commands work together - validate with `test-internal`, then debug with `record`.

## Next Steps

- **[Learn all available commands](Commands)**
- **[Master basic usage](Basic-Usage)**
- **[Explore troubleshooting](Troubleshooting)**
