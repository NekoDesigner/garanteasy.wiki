# Garanteasy CLI Documentation

## Overview

The Garanteasy CLI is a powerful command-line tool designed to streamline development workflows by automating the generation of components, hooks, icons, and database migrations. Built with Node.js and Commander.js, it provides a consistent and efficient way to scaffold new elements in your Garanteasy project.

## Version

Current version: **0.8.0**

## Installation & Setup

Manual installation :

```shell
cd scripts/cli
chmod +x cli.mjs
npm link
```

With NPM :

```shell
npm run install:cli
```

The CLI is already configured in your project and can be accessed through `garanteasy` command:

```bash
garanteasy <command>
```

## Available Commands

### 1. General Generate Command

Generate various types of elements using a unified command structure.

```bash
garanteasy generate-<type> <name>
garanteasy g<type> <name>  # Short alias
```

**Supported Types:**
- `component` - Generate a new UI component (alias `c`)
- `hook` - Generate a new React hook (alias `h`)
- `icon` - Generate a new icon component (alias `ic`)
- `migration` - Generate a new database migration (alias `m`)

**Examples:**
```bash
garanteasy generate-component UserProfile
garanteasy gh useUserData
garanteasy generate-icon Search
garanteasy gm AddUserTable
```

### 2. Component Generation

Generate a complete React Native component with all necessary files.

```bash
garanteasy generate-component <name>
garanteasy gc <name>  # Short alias
```

**What it creates:**
- `components/ui/<ComponentName>/index.tsx` - Main component file
- `components/ui/<ComponentName>/@types.ts` - TypeScript type definitions
- `components/ui/<ComponentName>/styles.ts` - Component styles
- `components/ui/<ComponentName>/<ComponentName>.stories.tsx` - Storybook stories
- `components/ui/<ComponentName>/__tests__/<ComponentName>.spec.tsx` - Unit tests

**Example:**
```bash
garanteasy generate-component UserProfile
```

This creates:
```
components/ui/UserProfile/
├── index.tsx
├── @types.ts
├── styles.ts
├── UserProfile.stories.tsx
└── __tests__/
    └── UserProfile.spec.tsx
```

### 3. Hook Generation

Generate a custom React hook with testing setup.

```bash
garanteasy generate-hook <name>
garanteasy gh <name>  # Short alias
```

**What it creates:**
- `hooks/use<HookName>/use<HookName>.ts` - Main hook file
- `hooks/use<HookName>/__tests__/use<HookName>.spec.ts` - Test file placeholder

**Example:**
```bash
garanteasy generate-hook UserData
```

This creates:
```
hooks/useUserData/
├── useUserData.ts
└── __tests__/
    └── useUserData.spec.ts
```

### 4. Icon Component Generation

Generate a new icon component for your UI library.

```bash
garanteasy generate-icon <name>
garanteasy gic <name>  # Short alias
```

**What it creates:**
- `components/ui/Icons/<IconName>Icon.tsx` - Icon component file

**Example:**
```bash
garanteasy generate-icon Search
```

This creates: `components/ui/Icons/SearchIcon.tsx`

### 5. Database Migration Generation

Generate a new database migration file with timestamp.

```bash
garanteasy generate-migration <name>
garanteasy gm <name>  # Short alias
```

**What it creates:**
- `database/migrations/<MigrationName>Migration-<timestamp>.ts` - Migration file
- Updates `database/index.ts` with the new migration import and export

**Example:**
```bash
garanteasy generate-migration AddUserTable
```

This creates: `database/migrations/AddUserTableMigration-1751057246774.ts`

## CLI Features

### 🎨 Visual Feedback
- **Spinner animations** during generation process
- **Color-coded output** (green for success, red for errors)
- **Progress indicators** with emojis (✅ for success, ❌ for errors)

### 🔧 Smart Naming
- **Automatic capitalization** for component and class names
- **Consistent naming conventions** across all generated files
- **Timestamp-based naming** for migrations to prevent conflicts

### 📁 Organized Structure
- **Automatic directory creation** - no need to create folders manually
- **Consistent file organization** following project conventions
- **Template-based generation** ensuring code consistency

### 🔄 Auto-updating
- **Migration index updates** - automatically updates database migration exports
- **File counting** for proper migration numbering
- **Template replacement** with dynamic values

## File Templates

The CLI uses stub templates located in `scripts/stubs/` to generate consistent code:

### Component Templates
- `element.component.stub` - Main component structure
- `types.component.stub` - TypeScript interfaces
- `styles.component.stub` - StyleSheet definitions
- `storybook.component.stub` - Storybook configuration
- `tests.component.stub` - Jest test setup
- `icon.component.stub` - Icon component structure

### Hook Templates
- `element.hook.stub` - Custom hook structure

### Migration Templates
- `migration.template.stub` - Database migration class structure

## Usage Examples

### Creating a Complete Feature

```bash
# Generate a component for user profiles
garanteasy gc UserProfile

# Generate a hook for managing user data
garanteasy gh UserProfile

# Generate icons for the user interface
garanteasy gic User
garanteasy gic Edit
garanteasy gic Delete

# Generate a migration for user-related database changes
garanteasy gm AddUserProfileTable
```

### Quick Development Workflow

```bash
# Start with a component
garanteasy generate-component ProductCard

# Add supporting hook
garanteasy generate-hook ProductData

# Add any needed icons
garanteasy gic Product
garanteasy gic Cart

# Add database migration if needed
garanteasy gm AddProductsTable
```

## Error Handling

The CLI includes comprehensive error handling:

- **File creation errors** are caught and displayed with clear messages
- **Invalid command types** show helpful suggestions
- **Missing directories** are created automatically
- **Spinner feedback** shows when operations fail

## Best Practices

### Naming Conventions
- Use **PascalCase** for component names: `UserProfile`, `ProductCard`
- Use **camelCase** for hook names: `userData`, `productInfo`
- Use **descriptive names** for migrations: `AddUserTable`, `UpdateProductSchema`

### Organization
- **Group related components** in the same feature area
- **Create hooks** that match your component needs
- **Use meaningful migration names** that describe the database changes

### Development Workflow
1. Generate components first
2. Add supporting hooks
3. Create necessary icons
4. Add database migrations last

## Troubleshooting

### Common Issues

**Permission Errors:**
```bash
# Make sure the CLI script is executable
chmod +x scripts/cli/cli.mjs
```

**Path Issues:**
- Always run commands from the project root directory
- Use the npm script installer: `npm run install:cli`
- Use the CLI name `garanteasy`

**Template Errors:**
- Ensure all stub files exist in `scripts/cli/stubs/`
- Check that template placeholders match the CLI expectations

### Getting Help

```bash
garanteasy --help
garanteasy <command> --help
```

## Contributing

When modifying the CLI:

1. **Update version** in the CLI script when adding features
2. **Add new templates** in the appropriate `scripts/cli/stubs/` directory
3. **Test thoroughly** with different naming conventions
4. **Update this documentation** when adding new commands

## Integration with Project

The CLI integrates seamlessly with your Garanteasy project:

- **Follows project structure** defined in your workspace
- **Uses project dependencies** like TypeScript and Jest
- **Maintains code style** consistency through templates
- **Supports Storybook** integration out of the box
- **Works with testing framework** (Jest) setup

---

*For more information about the project structure and development guidelines, see the other documentation files in the `docs/` directory.*
