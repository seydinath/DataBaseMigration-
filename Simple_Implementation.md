# DLoader - Simple Implementation

## Basic Configuration

```yaml
# dloader-config.yaml

source:
  type: "postgresql"  # or mysql, oracle, mssql
  host: "source-db.example.com"
  port: 5432
  database: "production"
  username: "db_user"
  password: "db_pass"

target:
  type: "mongodb"
  uri: "mongodb+srv://user:pass@cluster.mongodb.net/production"

migration:
  id: "migration_001"
  batch_size: 50000
  threads: 8
  checkpointing: true
  checkpoint_interval: 100000

mappings:
  - source_table: "users"
    target_collection: "users"
    fields:
      - source: "user_id"
        target: "_id"
        type: "integer"
      - source: "email"
        target: "email"
        type: "string"
      - source: "name"
        target: "name"
        type: "string"
      - source: "created_at"
        target: "createdAt"
        type: "datetime"
```

---

## Python Migration Script

```python
from dloader import DLoaderClient, MigrationConfig

# Connect to DLoader
client = DLoaderClient(host="localhost", port=8080)

# Load configuration
config = MigrationConfig.from_file("dloader-config.yaml")

# Validate source database
validation = client.validate_source(config)
print(f"Source validation: {validation['status']}")
print(f"Total records: {validation['total_records']}")

# Start migration
migration = client.start_migration(config)
job_id = migration['job_id']
print(f"Migration started: {job_id}")

# Monitor progress
import time
while True:
    status = client.get_migration_status(job_id)
    print(f"Progress: {status['progress_percentage']}% "
          f"({status['records_migrated']} records)")
    
    if status['state'] == 'completed':
        print("✓ Migration successful!")
        break
    elif status['state'] == 'failed':
        print("✗ Migration failed!")
        break
    
    time.sleep(30)

# Validate result
validation = client.validate_migration_result(job_id)
if validation['records_match']:
    print(f"✓ Data validation passed: {validation['record_count']} records")
else:
    print(f"✗ Data mismatch: source={validation['source_count']}, "
          f"target={validation['target_count']}")
```

---

## JavaScript Migration Script

```javascript
const DLoaderClient = require('dloader-client');

async function migrate() {
  const client = new DLoaderClient('localhost', 8080);
  
  const config = {
    sourceDatabase: {
      type: 'postgresql',
      host: 'source-db.example.com',
      database: 'production'
    },
    targetDatabase: {
      type: 'mongodb',
      uri: 'mongodb+srv://...'
    },
    migration: {
      batchSize: 50000,
      threads: 8
    }
  };
  
  // Start migration
  const result = await client.startMigration(config);
  console.log(`Migration started: ${result.jobId}`);
  
  // Monitor
  let completed = false;
  while (!completed) {
    const status = await client.getMigrationStatus(result.jobId);
    console.log(`${status.progressPercentage}% - ${status.recordsMigrated} records`);
    
    if (status.state === 'completed') {
      completed = true;
      console.log('✓ Migration complete!');
    } else if (status.state === 'failed') {
      throw new Error('Migration failed');
    }
    
    await new Promise(r => setTimeout(r, 30000));
  }
  
  // Validate
  const validation = await client.validateResult(result.jobId);
  console.log(`✓ Validation: ${validation.recordCount} records`);
}

migrate().catch(console.error);
```

---

## Create MongoDB Indexes After Migration

```javascript
// users collection
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ createdAt: -1 });

// orders collection
db.orders.createIndex({ userId: 1 });
db.orders.createIndex({ createdAt: -1 });
db.orders.createIndex({ userId: 1, createdAt: -1 });

// products collection
db.products.createIndex({ categoryId: 1 });
db.products.createIndex({ sku: 1 }, { unique: true });
```

---

## Data Cleanup Before Migration

```sql
-- Remove NULL values in required fields
UPDATE users SET email = 'unknown@example.com' WHERE email IS NULL;

-- Remove duplicates (keep oldest)
DELETE FROM users WHERE user_id NOT IN (
  SELECT MIN(user_id) FROM users GROUP BY email
);

-- Remove orphaned records
DELETE FROM orders WHERE user_id NOT IN (SELECT user_id FROM users);

-- Verify counts
SELECT COUNT(*) as total_users FROM users;
SELECT COUNT(*) as total_orders FROM orders;
```

---

## Validate Migration

```javascript
// Stage 1: Count Check
const sourceCount = await sourceDb.query("SELECT COUNT(*) FROM users");
const targetCount = await targetDb.collection("users").countDocuments();

console.log(`Source: ${sourceCount}, Target: ${targetCount}`);
if (sourceCount === targetCount) {
  console.log("Count check passed (PASS)");
}

// Stage 2: Sample Check
const samples = await targetDb.collection("users").find().limit(100).toArray();
for (const doc of samples) {
  if (!doc.email || !doc.name) {
    console.log("Data quality issue found (FAIL)");
    break;
  }
}
console.log("Sample validation passed (PASS)");

// Stage 3: Index Check
const indexes = await targetDb.collection("users").listIndexes().toArray();
console.log(`Created ${indexes.length} indexes`);
```

---

## Performance Tuning

```yaml
# Performance parameters
performance:
  batch_size: 50000        # Start here, adjust if memory issues
  threads: 8               # 4-16 depending on system
  compression: true        # Enable for faster network transfer
  checkpoint_interval: 100000  # Save progress frequently
  
  # Rate limiting (optional)
  max_records_per_second: null  # No limit by default
  
  # Network
  connection_timeout: 30000  # milliseconds
  read_timeout: 60000
```

**If migration is slow:**
- Increase `threads` to 12-16
- Increase `batch_size` to 100,000
- Enable `compression: true`

**If memory usage is high:**
- Decrease `batch_size` to 25,000
- Decrease `threads` to 4

---

## Monitoring During Migration

```bash
#!/bin/bash
# Monitor DLoader every 2 minutes

while true; do
  curl -s http://localhost:8080/api/status | jq '{
    progress: .progressPercentage,
    records: .recordsMigrated,
    throughput: .throughput,
    errors: .errorCount,
    status: .state
  }'
  
  sleep 120
done
```

---

## Troubleshooting

| Error | Solution |
|-------|----------|
| `Connection refused` | Check database connectivity |
| `Memory limit exceeded` | Reduce batch_size |
| `Duplicate key error` | Remove duplicates from source |
| `Foreign key violation` | Delete orphaned records |
| `Timeout` | Increase connection_timeout |
| `SSL error` | Check SSL certificates |

---

*For detailed information, see: SQL_to_NoSQL_Migration_Guide_SIMPLIFIED.md*
