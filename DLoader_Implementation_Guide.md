# DLoader Practical Implementation Guide

## Quick Reference: Implementation Examples

### 1. DLoader Configuration Template

```yaml
# dloader-config.yaml
# Complete DLoader configuration for SQL to MongoDB migration

version: "3.2.1"

# Source Database Configuration
source:
  type: "postgresql"  # or mysql, oracle, mssql
  host: "source-db.example.com"
  port: 5432
  database: "production"
  username: "${SOURCE_DB_USER}"
  password: "${SOURCE_DB_PASS}"
  
  # Connection parameters
  connection:
    pool_size: 25
    max_idle_time: 60000
    connection_timeout: 30000
    query_timeout: 300000
    
  # Authentication (SSL/TLS)
  ssl:
    enabled: true
    verify: true
    cert_path: "/etc/ssl/certs/source-db.crt"

# Target Database Configuration
target:
  type: "mongodb"
  uri: "mongodb+srv://${TARGET_USER}:${TARGET_PASS}@cluster.mongodb.net"
  database: "production"
  
  connection:
    pool_size: 50
    max_idle_time: 30000
    connection_timeout: 30000
    
  # Write parameters
  write:
    max_batch_size: 1000
    ordered: false  # Faster, but doesn't stop on first error
    max_write_error_tolerance: 10  # Skip batch if > 10 errors

# Migration Configuration
migration:
  id: "migration_001"
  description: "Production migration from PostgreSQL to MongoDB"
  start_time: "2024-03-01T02:00:00Z"
  
  # Execution parameters
  execution:
    max_threads: 8
    batch_size: 50000
    queue_size: 100000
    estimated_duration: "6 hours"
    
  # Checkpointing for failure recovery
  checkpointing:
    enabled: true
    interval: 100000  # Save checkpoint every 100K records
    storage_type: "local"  # or "remote"
    storage_path: "/var/dloader/checkpoints"
    
  # Retry configuration
  retry:
    enabled: true
    max_attempts: 3
    backoff_strategy: "exponential"
    initial_delay_ms: 100
    max_delay_ms: 30000

# Field Mapping and Transformation
mappings:
  - name: "migration_users"
    source:
      type: "postgresql"
      query: "SELECT * FROM users WHERE status != 'deleted'"
    
    target:
      collection: "users"
      mode: "insert"  # or "upsert", "replace"
    
    # Column-to-field mapping
    fields:
      - source_column: "user_id"
        target_field: "_id"
        type: "integer"
        
      - source_column: "email"
        target_field: "email"
        type: "string"
        transformations:
          - type: "lowercase"
          - type: "trim"
        validation:
          - type: "email_format"
          - type: "not_empty"
        
      - source_column: "full_name"
        target_field: "name"
        type: "string"
        
      - source_column: "created_date"
        target_field: "createdAt"
        type: "datetime"
        date_format: "YYYY-MM-DD HH:mm:ss"
        
      - source_column: "is_premium"
        target_field: "isPremium"
        type: "boolean"
        mapping:
          true: 1
          false: 0
        
      - source_column: "bio"
        target_field: "bio"
        type: "string"
        optional: true
    
    # Computed fields
    computed_fields:
      - name: "migrationTimestamp"
        value: "NOW()"
        
      - name: "migrationSource"
        value: "'postgresql'"
    
    # Data relationships (foreign keys)
    joins:
      - name: "user_addresses"
        source_table: "addresses"
        join_condition: "addresses.user_id = users.user_id"
        target_field: "addresses"
        cardinality: "one_to_many"
        
        fields:
          - source_column: "address_id"
            target_field: "addressId"
          - source_column: "street"
            target_field: "street"
          - source_column: "city"
            target_field: "city"
          - source_column: "zip"
            target_field: "zip"
          - source_column: "is_primary"
            target_field: "isPrimary"
    
    # Lookup tables for denormalization
    lookups:
      - name: "country_lookup"
        source_table: "countries"
        join_field: "country_id"
        lookup_fields:
          - source: "country_name"
            target: "countryName"
          - source: "country_code"
            target: "countryCode"
    
    # Data validation rules
    validation:
      mode: "strict"  # or "lenient"
      rules:
        - field: "email"
          check: "unique"
          action: "skip_row"  # or "fail_batch", "log_warning"
        - field: "user_id"
          check: "not_null"
          action: "fail_batch"
        - field: "isPremium"
          check: "enum(true, false)"
          action: "log_warning"
    
    # Filtering
    filters:
      - type: "column_value"
        column: "status"
        operator: "!="
        value: "'deleted'"
      - type: "date_range"
        column: "created_date"
        operator: ">="
        value: "'2024-01-01'"

# Performance Tuning
performance:
  # CPU usage
  thread_count: 8
  thread_priority: "normal"  # or "high", "low"
  
  # Memory usage
  batch_size: 50000
  max_memory_mb: 4096
  
  # Network optimization
  compression: true
  compression_level: 5  # 1-9
  enable_pipelining: true
  
  # Logging and metrics
  metrics:
    enabled: true
    interval_seconds: 60
    output: "console"  # or "file", "http"
  
  # Rate limiting (if needed)
  rate_limit:
    enabled: false
    max_records_per_second: 100000

# Monitoring and Logging
monitoring:
  log_level: "INFO"  # DEBUG, INFO, WARN, ERROR
  log_file: "/var/log/dloader.log"
  log_format: "json"  # or "text"
  
  metrics_server:
    enabled: true
    port: 8080
    path: "/metrics"
  
  slack_alerts:
    enabled: false
    webhook_url: "${SLACK_WEBHOOK}"
    events:
      - "migration_start"
      - "migration_complete"
      - "migration_failed"
      - "checkpoint_created"
  
  email_alerts:
    enabled: true
    from: "dloader@example.com"
    to: ["dba@example.com", "devops@example.com"]
    on_events:
      - "migration_failed"
      - "error_threshold_exceeded"

# Cleanup and Archival
post_migration:
  source_archive:
    enabled: true
    strategy: "backup_then_delete"  # or "archive_only"
    backup_location: "/mnt/archive/source-db"
    retention_days: 90
  
  index_rebuild:
    enabled: true
    rebuild_on_completion: true
    index_background: false  # True for minimal performance impact
  
  validation_report:
    enabled: true
    format: "html"
    output_path: "/var/reports/migration_report.html"
```

### 2. Python DLoader Client Example

```python
"""
DLoader Python Client - Migration Script
"""

import os
import logging
from datetime import datetime
from dloader import DLoaderClient, MigrationConfig, FieldMapping

# Configure logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class MigrationManager:
    def __init__(self):
        self.client = DLoaderClient()
        self.config = None
    
    def create_config(self):
        """Create migration configuration"""
        
        # Define field mappings
        user_fields = [
            FieldMapping("user_id", "_id", "integer"),
            FieldMapping("email", "email", "string"),
            FieldMapping("full_name", "name", "string"),
            FieldMapping("created_date", "createdAt", "datetime"),
            FieldMapping("is_premium", "isPremium", "boolean"),
        ]
        
        # Create migration config
        config = MigrationConfig(
            migration_id="users_migration",
            source_db={
                "type": "postgresql",
                "host": os.getenv("SOURCE_DB_HOST"),
                "port": 5432,
                "database": "production",
                "user": os.getenv("SOURCE_DB_USER"),
                "password": os.getenv("SOURCE_DB_PASS"),
            },
            target_db={
                "type": "mongodb",
                "uri": os.getenv("TARGET_MONGODB_URI"),
                "database": "production",
            },
            mappings=[
                {
                    "source_table": "users",
                    "target_collection": "users",
                    "fields": user_fields,
                    "batch_size": 50000,
                    "thread_count": 8,
                }
            ]
        )
        
        self.config = config
        return config
    
    def validate_source_data(self):
        """Validate source database"""
        logger.info("Validating source database...")
        
        validation = self.client.validate_source(self.config)
        
        logger.info(f"Total records: {validation['total_records']}")
        logger.info(f"Data quality score: {validation['quality_score']}%")
        
        if validation['issues']:
            logger.warning("Data quality issues found:")
            for issue in validation['issues']:
                logger.warning(f"  - {issue['type']}: {issue['description']}")
        
        return validation
    
    def perform_migration(self):
        """Execute the migration"""
        logger.info("Starting migration...")
        
        try:
            # Start migration
            migration_job = self.client.start_migration(self.config)
            job_id = migration_job['job_id']
            logger.info(f"Migration started with ID: {job_id}")
            
            # Monitor progress
            while True:
                status = self.client.get_migration_status(job_id)
                
                progress_pct = status['progress_percentage']
                records_migrated = status['records_migrated']
                throughput = status['throughput_records_per_second']
                
                logger.info(
                    f"Progress: {progress_pct}% | "
                    f"Records: {records_migrated} | "
                    f"Throughput: {throughput:.0f} rec/sec"
                )
                
                if status['state'] == 'completed':
                    logger.info("Migration completed successfully!")
                    return status
                elif status['state'] == 'failed':
                    logger.error("Migration failed!")
                    raise Exception("Migration failed: " + status['error'])
                
                # Check every 30 seconds
                import time
                time.sleep(30)
        
        except Exception as e:
            logger.error(f"Migration error: {str(e)}")
            raise
    
    def validate_migrated_data(self):
        """Validate migrated data"""
        logger.info("Validating migrated data...")
        
        validation = self.client.validate_migration_result()
        
        # Compare record counts
        source_count = validation['source_record_count']
        target_count = validation['target_record_count']
        
        logger.info(f"Source records: {source_count}")
        logger.info(f"Target records: {target_count}")
        
        if source_count != target_count:
            logger.error("Record count mismatch!")
            return False
        
        # Sample validation
        sample_validation = validation['sample_validation']
        logger.info(f"Sample records validated: {sample_validation['sample_size']}")
        logger.info(f"Validation success rate: {sample_validation['success_rate']}%")
        
        if sample_validation['success_rate'] < 100:
            logger.warning("Some sample records failed validation")
            for failure in sample_validation['failures']:
                logger.warning(f"  - {failure}")
        
        return True
    
    def generate_report(self):
        """Generate migration report"""
        logger.info("Generating migration report...")
        
        report = self.client.get_migration_report()
        
        print("\n" + "="*60)
        print("MIGRATION REPORT")
        print("="*60)
        print(f"Migration ID: {report['migration_id']}")
        print(f"Start Time: {report['start_time']}")
        print(f"End Time: {report['end_time']}")
        print(f"Duration: {report['duration']}")
        print(f"Status: {report['status']}")
        print(f"Records Migrated: {report['total_records']}")
        print(f"Errors: {report['error_count']}")
        print(f"Warnings: {report['warning_count']}")
        print("="*60 + "\n")
        
        # Save report to file
        with open(f"migration_report_{datetime.now().isoformat()}.html", "w") as f:
            f.write(report['html'])

def main():
    """Main migration procedure"""
    manager = MigrationManager()
    
    # Step 1: Create configuration
    logger.info("Step 1: Creating configuration...")
    manager.create_config()
    
    # Step 2: Validate source
    logger.info("Step 2: Validating source database...")
    manager.validate_source_data()
    
    # Step 3: Perform migration
    logger.info("Step 3: Performing migration...")
    manager.perform_migration()
    
    # Step 4: Validate result
    logger.info("Step 4: Validating migrated data...")
    if manager.validate_migrated_data():
        logger.info("Validation successful!")
    else:
        logger.error("Validation failed!")
        raise Exception("Migration validation failed")
    
    # Step 5: Generate report
    logger.info("Step 5: Generating report...")
    manager.generate_report()
    
    logger.info("Migration process completed successfully!")

if __name__ == "__main__":
    main()
```

### 3. JavaScript/Node.js Example

```javascript
// dloader-migration.js
// DLoader client for Node.js

const DLoaderClient = require('dloader-client');
const fs = require('fs');
const path = require('path');

class MigrationExecutor {
  constructor() {
    this.client = new DLoaderClient({
      host: process.env.DLOADER_HOST || 'localhost',
      port: process.env.DLOADER_PORT || 8080,
      apiKey: process.env.DLOADER_API_KEY
    });
    
    this.startTime = null;
    this.endTime = null;
  }

  async createMigrationConfig() {
    /**
     * Define migration configuration
     */
    return {
      migrationId: 'nodejs_users_migration',
      sourceDatabase: {
        type: 'postgresql',
        host: process.env.SOURCE_DB_HOST,
        port: 5432,
        database: process.env.SOURCE_DB_NAME,
        credentials: {
          username: process.env.SOURCE_DB_USER,
          password: process.env.SOURCE_DB_PASS
        }
      },
      targetDatabase: {
        type: 'mongodb',
        connectionString: process.env.TARGET_MONGODB_URI
      },
      tables: [
        {
          tableName: 'users',
          collection: 'users',
          mapping: {
            user_id: { field: '_id', type: 'integer' },
            email: { field: 'email', type: 'string' },
            full_name: { field: 'name', type: 'string' },
            created_at: { field: 'createdAt', type: 'datetime' },
            is_active: { field: 'active', type: 'boolean' }
          },
          transformations: [
            {
              field: 'email',
              transform: (value) => value.toLowerCase().trim()
            },
            {
              field: 'active',
              transform: (value) => value === 1 ? true : false
            }
          ],
          validation: {
            email: { type: 'email' },
            user_id: { type: 'required' }
          }
        },
        {
          tableName: 'orders',
          collection: 'orders',
          mapping: {
            order_id: { field: '_id', type: 'integer' },
            user_id: { field: 'userId', type: 'integer' },
            order_date: { field: 'createdAt', type: 'datetime' },
            total: { field: 'total', type: 'decimal' }
          },
          // Embed order items
          joins: [
            {
              table: 'order_items',
              joinOn: 'order_id',
              embedAs: 'items',
              mapping: {
                product_id: 'productId',
                quantity: 'quantity',
                price: 'price'
              }
            }
          ]
        }
      ],
      performance: {
        batchSize: 50000,
        threadCount: 8,
        compression: true,
        checkpointInterval: 100000
      }
    };
  }

  async validateSource(config) {
    /**
     * Validate source database before migration
     */
    console.log('Validating source database...');
    
    const validation = await this.client.validateSource(config);
    
    console.log(`\nValidation Results:`);
    console.log(`Total Tables: ${validation.tableCount}`);
    console.log(`Total Records: ${validation.totalRecords.toLocaleString()}`);
    console.log(`Data Quality Score: ${validation.qualityScore}%`);
    
    if (validation.issues.length > 0) {
      console.warn('\nData Quality Issues:');
      validation.issues.forEach(issue => {
        console.warn(`  - ${issue.severity}: ${issue.description}`);
      });
    }
    
    return validation;
  }

  async startMigration(config) {
    /**
     * Start the migration process
     */
    console.log('\nStarting migration...');
    this.startTime = new Date();
    
    // Start migration
    const migration = await this.client.startMigration(config);
    const jobId = migration.jobId;
    
    console.log(`Migration Job ID: ${jobId}`);
    console.log(`Status: ${migration.status}\n`);
    
    return jobId;
  }

  async monitorProgress(jobId) {
    /**
     * Monitor migration progress in real-time
     */
    let completed = false;
    let lastUpdate = Date.now();
    
    while (!completed) {
      const status = await this.client.getMigrationStatus(jobId);
      
      // Update every 30 seconds
      if (Date.now() - lastUpdate > 30000 || status.state === 'completed' || status.state === 'failed') {
        const elapsed = Math.round((Date.now() - this.startTime) / 1000);
        
        console.log(`[${new Date().toISOString()}]`);
        console.log(`  Progress: ${status.progressPercentage}%`);
        console.log(`  Records: ${status.recordsMigrated.toLocaleString()}`);
        console.log(`  Throughput: ${(status.throughput).toFixed(0)} rec/sec`);
        console.log(`  Elapsed: ${elapsed}s`);
        console.log(`  ETA: ${status.estimatedTimeRemaining}s`);
        console.log('---');
        
        lastUpdate = Date.now();
      }
      
      if (status.state === 'completed') {
        this.endTime = new Date();
        console.log('\n✓ Migration completed successfully!');
        return status;
      } else if (status.state === 'failed') {
        console.error('\n✗ Migration failed!');
        console.error(`Error: ${status.error}`);
        throw new Error('Migration failed');
      }
      
      // Wait before next check
      await this.sleep(5000);
    }
  }

  async validateMigratedData(jobId) {
    /**
     * Validate the migrated data
     */
    console.log('\nValidating migrated data...');
    
    const validation = await this.client.validateMigrationResult(jobId);
    
    // Check record counts
    const sourceCount = validation.sourceRecordCount;
    const targetCount = validation.targetRecordCount;
    const difference = Math.abs(sourceCount - targetCount);
    
    console.log(`Source Records: ${sourceCount.toLocaleString()}`);
    console.log(`Target Records: ${targetCount.toLocaleString()}`);
    
    if (difference > 0) {
      console.error(`Mismatch: ${difference} records`);
      return false;
    }
    
    // Sample validation
    const sampleSize = validation.sampleValidation.sampleSize;
    const successRate = validation.sampleValidation.successRate;
    
    console.log(`\nSample Validation:`);
    console.log(`  Sample Size: ${sampleSize}`);
    console.log(`  Success Rate: ${successRate}%`);
    
    if (successRate < 100) {
      console.warn('  Some records failed validation');
      validation.sampleValidation.failures.forEach(failure => {
        console.warn(`    - ${failure.recordId}: ${failure.reason}`);
      });
    }
    
    return successRate === 100;
  }

  async generateReport(jobId) {
    /**
     * Generate and save migration report
     */
    console.log('\nGenerating report...');
    
    const report = await this.client.getMigrationReport(jobId);
    
    const duration = (this.endTime - this.startTime) / 1000;
    const recordsPerSecond = (report.totalRecords / duration).toFixed(0);
    
    const reportContent = `
# Migration Report

**Migration ID:** ${report.migrationId}
**Status:** ${report.status}
**Start Time:** ${report.startTime}
**End Time:** ${report.endTime}
**Duration:** ${duration}s

## Statistics
- Total Records: ${report.totalRecords.toLocaleString()}
- Successfully Migrated: ${report.successfulRecords.toLocaleString()}
- Failed Records: ${report.failedRecords}
- Warnings: ${report.warnings}
- Throughput: ${recordsPerSecond} records/sec

## Errors
${report.errors.map(e => `- ${e}`).join('\n')}

## Source Database
- Host: ${report.sourceDatabase.host}
- Database: ${report.sourceDatabase.database}
- Tables: ${report.sourceDatabase.tableCount}

## Target Database
- Type: MongoDB
- Database: ${report.targetDatabase.database}
- Collections: ${report.targetDatabase.collectionCount}

---
Generated: ${new Date().toISOString()}
    `;
    
    const reportPath = path.join(__dirname, 'migration_report.md');
    fs.writeFileSync(reportPath, reportContent);
    
    console.log(`\nReport saved to: ${reportPath}`);
    console.log('\n' + '='.repeat(60));
    console.log(`MIGRATION SUMMARY`);
    console.log('='.repeat(60));
    console.log(`Total Records: ${report.totalRecords.toLocaleString()}`);
    console.log(`Duration: ${duration}s`);
    console.log(`Throughput: ${recordsPerSecond} rec/sec`);
    console.log(`Success Rate: ${((report.successfulRecords / report.totalRecords) * 100).toFixed(2)}%`);
    console.log('='.repeat(60));
  }

  sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }

  async run() {
    /**
     * Execute the complete migration process
     */
    try {
      // Step 1: Create configuration
      console.log('Step 1: Creating migration configuration...');
      const config = await this.createMigrationConfig();
      
      // Step 2: Validate source
      console.log('\nStep 2: Validating source database...');
      const validation = await this.validateSource(config);
      
      if (validation.qualityScore < 90) {
        throw new Error('Source data quality too low');
      }
      
      // Step 3: Start migration
      console.log('\nStep 3: Starting migration...');
      const jobId = await this.startMigration(config);
      
      // Step 4: Monitor progress
      console.log('\nStep 4: Monitoring migration progress...');
      await this.monitorProgress(jobId);
      
      // Step 5: Validate result
      console.log('\nStep 5: Validating migrated data...');
      const isValid = await this.validateMigratedData(jobId);
      
      if (!isValid) {
        throw new Error('Data validation failed');
      }
      
      // Step 6: Generate report
      console.log('\nStep 6: Generating migration report...');
      await this.generateReport(jobId);
      
      console.log('\n✓ Migration process completed successfully!\n');
      
    } catch (error) {
      console.error('\n✗ Migration failed:', error.message);
      process.exit(1);
    }
  }
}

// Run migration
const executor = new MigrationExecutor();
executor.run();
```

### 4. SQL Transformation Examples

```sql
-- Pre-migration data cleanup queries

-- 1. Find and fix null emails
SELECT user_id, email FROM users WHERE email IS NULL;

UPDATE users 
SET email = CONCAT('user_', user_id, '@placeholder.com')
WHERE email IS NULL;

-- 2. Remove orphaned records
SELECT COUNT(*) FROM orders WHERE user_id NOT IN (SELECT user_id FROM users);

DELETE FROM orders 
WHERE user_id NOT IN (SELECT user_id FROM users);

-- 3. Handle duplicate emails
SELECT email, COUNT(*) as count FROM users 
GROUP BY email HAVING COUNT(*) > 1;

-- Keep only the oldest record, delete duplicates
DELETE FROM users 
WHERE user_id NOT IN (
  SELECT MIN(user_id) 
  FROM users 
  GROUP BY email
);

-- 4. Normalize dates
SELECT * FROM orders WHERE order_date > NOW();

UPDATE orders 
SET order_date = NOW() 
WHERE order_date > NOW();

-- 5. Data consistency checks
SELECT * FROM order_items 
WHERE order_id NOT IN (SELECT order_id FROM orders);

-- 6. Aggregate data for verification
SELECT 
  COUNT(*) as total_records,
  COUNT(DISTINCT user_id) as unique_users,
  MIN(created_at) as earliest_record,
  MAX(created_at) as latest_record,
  SUM(total_amount) as total_value
FROM orders;
```

### 5. MongoDB Post-Migration Optimization

```javascript
// MongoDB post-migration setup

// 1. Create recommended indexes
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ createdAt: -1 });
db.users.createIndex({ status: 1 });

db.orders.createIndex({ userId: 1 });
db.orders.createIndex({ createdAt: -1 });
db.orders.createIndex({ status: 1 });
db.orders.createIndex({ userId: 1, createdAt: -1 });

db.products.createIndex({ categoryId: 1 });
db.products.createIndex({ sku: 1 }, { unique: true });
db.products.createIndex({ "attributes.size": 1, "attributes.color": 1 });

// 2. Create full-text search index
db.products.createIndex({ 
  name: "text", 
  description: "text",
  "attributes.tags": "text"
});

// 3. Create geospatial index
db.users.createIndex({ "address.coordinates": "2dsphere" });

// 4. Analyze index usage
db.users.aggregate([
  { $indexStats: {} }
]);

// 5. Rebuild indexes if needed
db.users.reIndex();

// 6. Collection statistics
db.users.stats();
db.orders.stats();

// 7. Verify data consistency
db.orders.find({
  userId: { $nin: db.users.find({}, { _id: 1 }).map(u => u._id) }
}).count();

// 8. Create text search index for full-text search
db.users.createIndex({ name: "text", email: "text" });

// 9. Enable compression for storage (WiredTiger)
// Note: This is done at engine level, not collection level
```

### 6. Monitoring and Health Checks

```bash
#!/bin/bash
# dloader-healthcheck.sh
# Monitor migration health and generate alerts

DLOADER_HOST="localhost"
DLOADER_PORT="8080"
LOG_FILE="/var/log/dloader-healthcheck.log"

# Function to check migration status
check_migration_status() {
  RESPONSE=$(curl -s http://${DLOADER_HOST}:${DLOADER_PORT}/api/status)
  
  STATUS=$(echo $RESPONSE | jq -r '.status')
  PROGRESS=$(echo $RESPONSE | jq -r '.progressPercentage')
  RECORDS=$(echo $RESPONSE | jq -r '.recordsMigrated')
  ERRORS=$(echo $RESPONSE | jq -r '.errorCount')
  
  echo "[$(date)] Status: $STATUS, Progress: $PROGRESS%, Records: $RECORDS, Errors: $ERRORS" >> $LOG_FILE
  
  # Alert if errors exceed threshold
  if [ $ERRORS -gt 1000 ]; then
    echo "WARNING: Error count exceeded 1000 (Current: $ERRORS)" >> $LOG_FILE
    send_alert "High error count: $ERRORS"
  fi
  
  # Alert if progress stalled
  if [ $PROGRESS -eq $LAST_PROGRESS ]; then
    echo "WARNING: Progress stalled at $PROGRESS%" >> $LOG_FILE
    send_alert "Migration progress stalled"
  fi
  
  LAST_PROGRESS=$PROGRESS
}

# Function to send alerts
send_alert() {
  MESSAGE=$1
  
  # Send to Slack
  curl -X POST -H 'Content-type: application/json' \
    --data "{\"text\":\"Alert: $MESSAGE\"}" \
    $SLACK_WEBHOOK_URL
  
  # Send email
  echo "Alert: $MESSAGE" | mail -s "DLoader Alert" dba@example.com
}

# Function to check database connectivity
check_database_connectivity() {
  # Check source database
  RESULT=$(curl -s http://${DLOADER_HOST}:${DLOADER_PORT}/api/source-status)
  SOURCE_OK=$(echo $RESULT | jq -r '.connected')
  
  if [ "$SOURCE_OK" != "true" ]; then
    echo "ERROR: Source database connection failed" >> $LOG_FILE
    send_alert "Source database connection failed"
  fi
  
  # Check target database
  RESULT=$(curl -s http://${DLOADER_HOST}:${DLOADER_PORT}/api/target-status)
  TARGET_OK=$(echo $RESULT | jq -r '.connected')
  
  if [ "$TARGET_OK" != "true" ]; then
    echo "ERROR: Target database connection failed" >> $LOG_FILE
    send_alert "Target database connection failed"
  fi
}

# Run continuous monitoring
while true; do
  check_migration_status
  check_database_connectivity
  sleep 60
done
```

---

## Quick Troubleshooting Guide

### Common Issues and Solutions

| Problem | Cause | Solution |
|---------|-------|----------|
| High memory usage | Batch size too large | Reduce `batch_size` in config |
| Migration too slow | Insufficient threads | Increase `thread_count` or `batch_size` |
| Connection timeouts | Network issues | Increase `connection_timeout` |
| Data type mismatches | Type conversion errors | Review transformation rules |
| Duplicate key errors | Non-unique IDs in source | Add uniqueness validation |
| Referential integrity issues | Orphaned foreign keys | Run cleanup queries first |
| Index creation slow | Too many indexes | Create indexes post-migration |

### Performance Tuning Checklist

- [ ] Disable non-critical indexes on target before loading
- [ ] Use compression to reduce network bandwidth
- [ ] Increase batch size (with monitoring for memory)
- [ ] Use parallel threads (8-16 recommended)
- [ ] Enable checkpointing for recovery
- [ ] Run during off-peak hours
- [ ] Monitor resource utilization
- [ ] Drop unnecessary indexes from source database

---

*For more information, see the main SQL_to_NoSQL_Migration_Guide.md*
