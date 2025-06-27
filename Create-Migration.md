# Database Migration System - Wiki Documentation

## Overview

The GaranteEasy project uses a custom database migration system built on top of SQLite with Expo. This system allows you to version control your database schema changes and apply them in a consistent, repeatable manner across different environments.

## Architecture

### Core Components

1. **Migration Base Class** (`database/migrate.ts`)
   - Abstract `Migration` class that all migrations must extend
   - `Migrate` class that orchestrates the execution of migrations
   - Event-driven system for migration lifecycle management

2. **Database Instance** (`database/db.ts`)
   - Singleton pattern for SQLite database connection
   - Manages database file lifecycle

3. **Migration Registry** (`database/index.ts`)
   - Central registry of all migrations
   - Ensures migrations are executed in the correct order

4. **CLI Generator** (`scripts/cli.mjs`)
   - Command-line interface for generating new migrations
   - Automated file creation and registration

## Migration Lifecycle

### 1. Migration Creation
```bash
# Generate a new migration
npm run cli generate-migration <migration_name>
# or
npm run cli gm <migration_name>
```

### 2. Migration Execution
Migrations are automatically executed when the app starts, following this process:

1. **Version Check**: Compare current database version with migration version
2. **Dependency Check**: Ensure all prerequisite migrations have been applied
3. **Execution**: Run the migration's `up()` method
4. **Tracking**: Record the migration in the `migrations` table
5. **Version Update**: Increment the database user_version

### 3. Migration States
- **Pending**: Migration exists but hasn't been applied
- **Applied**: Migration has been successfully executed
- **Failed**: Migration encountered an error during execution

## Creating Migrations

### Using the CLI Generator

The recommended way to create migrations is using the CLI:

```bash
npm run cli generate-migration AddUserProfileTable
```

This generates:
- A new migration file in `database/migrations/`
- Automatic timestamp for uniqueness
- Template with proper structure
- Updates the migration registry

### Manual Migration Creation

If you need to create a migration manually:

1. **Create the migration file**:
```typescript
// database/migrations/AddUserProfileTableMigration-1234567890123.ts
import * as SQLite from 'expo-sqlite';
import { Migration } from "../migrate";

export class AddUserProfileTableMigration1234567890123 extends Migration {
  private database: SQLite.SQLiteDatabase | null = null;
  currentVersion = 3; // Increment from the last migration

  protected async up(database: SQLite.SQLiteDatabase): Promise<void> {
    this.database = database;
    await this.database.execAsync(`PRAGMA foreign_keys = ON;`);
    
    // Your migration logic here
    await this.createUserProfileTable();
  }

  private async createUserProfileTable(): Promise<void> {
    if (!this.database) {
      throw new DatabaseMigrationException('Database is not available for migration.');
    }
    
    await this.database.execAsync(`
      CREATE TABLE IF NOT EXISTS user_profiles (
        id VARCHAR(125) PRIMARY KEY NOT NULL,
        user_id VARCHAR(125) NOT NULL,
        bio TEXT,
        avatar_url TEXT,
        created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
        updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (user_id) REFERENCES owners(id) ON DELETE CASCADE
      );
    `);
  }
}
```

2. **Register the migration**:
```typescript
// database/index.ts
import { AddUserProfileTableMigration1234567890123 } from './migrations/AddUserProfileTableMigration-1234567890123';
import { AddBrandColumnToItemsTableMigration1751057246774 } from './migrations/AddBrandColumnToItemsTableMigration-1751057246774';
import { InitialMigration1750507867331 } from './migrations/InitialMigration-1750507867331';

export const DATABASE_MIGRATIONS = [
    new AddUserProfileTableMigration1234567890123(),
    new AddBrandColumnToItemsTableMigration1751057246774(),
    new InitialMigration1750507867331()
];
```

## Migration Best Practices

### 1. Naming Conventions
- Use descriptive names: `AddUserProfileTable`, `AddIndexToItemsTable`
- Include the action: `Add`, `Remove`, `Modify`, `Create`, `Drop`
- Use PascalCase for class names
- Include timestamp for uniqueness

### 2. Version Management
- Always increment `currentVersion` sequentially
- Never modify existing migrations that have been applied
- Use the timestamp-based versioning system

### 3. Database Operations
- Always enable foreign keys: `PRAGMA foreign_keys = ON;`
- Use transactions for complex operations
- Handle rollback scenarios
- Include proper error handling

### 4. Schema Design
- Use `VARCHAR(125)` for IDs to maintain consistency
- Include `created_at` and `updated_at` timestamps
- Define proper foreign key relationships
- Use meaningful column names

### 5. Data Migration
- Separate schema changes from data changes
- Use conditional logic for data transformations
- Validate data integrity after migration
- Consider performance implications for large datasets

## Common Migration Patterns

### 1. Creating Tables
```typescript
private async createTableName(): Promise<void> {
  await this.database.execAsync(`
    CREATE TABLE IF NOT EXISTS table_name (
      id VARCHAR(125) PRIMARY KEY NOT NULL,
      name TEXT NOT NULL,
      owner_id VARCHAR(125) NOT NULL,
      created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
      updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
      FOREIGN KEY (owner_id) REFERENCES owners(id) ON DELETE CASCADE
    );
  `);
}
```

### 2. Adding Columns
```typescript
private async addColumnToTable(): Promise<void> {
  await this.database.execAsync(`
    ALTER TABLE items 
    ADD COLUMN brand TEXT;
  `);
}
```

### 3. Creating Indexes
```typescript
private async createIndexes(): Promise<void> {
  await this.database.execAsync(`
    CREATE INDEX IF NOT EXISTS idx_items_category_id 
    ON items(category_id);
  `);
}
```

### 4. Creating Triggers
```typescript
private async createTriggers(): Promise<void> {
  await this.database.execAsync(`
    CREATE TRIGGER IF NOT EXISTS update_timestamp
    AFTER UPDATE ON items
    BEGIN
      UPDATE items 
      SET updated_at = CURRENT_TIMESTAMP 
      WHERE id = NEW.id;
    END;
  `);
}
```

## Error Handling

### Custom Exceptions
```typescript
import DatabaseMigrationException from '../../exceptions/DatabaseMigrationException';

// Throw custom exceptions for migration-specific errors
if (!this.database) {
  throw new DatabaseMigrationException('Database is not available for migration.');
}
```

### Rollback Strategy
- Migrations are applied in transactions
- Failed migrations prevent subsequent migrations from running
- Database version remains unchanged on failure
- Manual intervention required for failed migrations

## Testing Migrations

### 1. Development Testing
- Test migrations on a clean database
- Verify schema changes are applied correctly
- Test data integrity after migration
- Validate foreign key constraints

### 2. Migration Validation
```typescript
// Add validation methods to your migrations
private async validateMigration(): Promise<void> {
  const tableExists = await this.database.getFirstAsync(
    `SELECT name FROM sqlite_master WHERE type='table' AND name='user_profiles'`
  );
  
  if (!tableExists) {
    throw new DatabaseMigrationException('User profiles table was not created');
  }
}
```

## CLI Commands Reference

### Generate Migration
```bash
# Full command
npm run cli generate-migration <migration_name>

# Alias
npm run cli gm <migration_name>

# Examples
npm run cli gm AddUserProfileTable
npm run cli gm ModifyItemsTableAddBrand
npm run cli gm CreateIndexOnItemsCategory
```

### Other CLI Commands
```bash
# Generate component
npm run cli generate-component <component_name>
npm run cli gc <component_name>

# Generate hook
npm run cli generate-hook <hook_name>
npm run cli gh <hook_name>

# Generate icon
npm run cli generate-icon <icon_name>
npm run cli gic <icon_name>
```

## Troubleshooting

### Common Issues

1. **Migration Already Applied**
   - Check `migrations` table for existing records
   - Verify migration version numbers
   - Ensure proper naming conventions

2. **Foreign Key Constraints**
   - Enable foreign keys at the beginning of migration
   - Verify referenced tables exist
   - Check cascade options

3. **Database Lock Issues**
   - Ensure no other connections are active
   - Use WAL mode for better concurrency
   - Implement proper connection management

4. **Version Conflicts**
   - Verify migration order in registry
   - Check for duplicate version numbers
   - Ensure sequential versioning

### Debug Information
```typescript
// Add logging to your migrations
console.log(`Starting migration: ${this.constructor.name}`);
console.log(`Target version: ${this.currentVersion}`);
console.log(`Current database version: ${(await this.getCurrentDatabaseVersion()).user_version}`);
```

## Migration Registry Management

The migration registry (`database/index.ts`) automatically maintains the order of migrations. When you add a new migration:

1. Import the migration class
2. Add it to the `DATABASE_MIGRATIONS` array
3. The system will sort by `currentVersion` automatically

```typescript
export const DATABASE_MIGRATIONS = [
    new YourNewMigration1234567890123(),
    new AddBrandColumnToItemsTableMigration1751057246774(),
    new InitialMigration1750507867331()
];
```

## Performance Considerations

- Use indexes for frequently queried columns
- Consider batch operations for large data sets
- Monitor migration execution time
- Use EXPLAIN QUERY PLAN for optimization
- Implement pagination for large data migrations

## Security Considerations

- Validate input data during migrations
- Use parameterized queries where applicable
- Avoid exposing sensitive data in logs
- Implement proper access controls
- Backup database before major migrations
