# AI Agent Instructions for Root Funeral

## Required Context

Before making any changes to this product module, you MUST read and understand the following documentation:

1. **[Product Module Code Guide](./docs/product-module-code.md)** - Essential guide for writing product module code, event hooks, and lifecycle functions
2. **[Quote Schema Guide](./docs/root-schema-form-quote.md)** - How to build quote schemas using Root Schema Form
3. **[Application Schema Guide](./docs/root-schema-form-application.md)** - How to build application schemas
4. **[Claim Blocks Guide](./docs/claim-blocks.md)** - How to configure claim blocks
5. **[Configuration Guide](./docs/configuration-guide.md)** - How to update .root-config.json (CRITICAL for alteration hooks, scheduled functions, and fulfillment types)

## Project Structure

- `code/` - Product module JavaScript code files
- `code/unit-tests/` - Unit tests for the product module
- `workflows/` - JSON schemas for quote, application, alteration hooks, and claims
- `documents/` - HTML templates for policy documents
- `docs/` - Documentation and context files
- `.root-config.json` - Product module configuration

## Key Rules

1. **No import/export statements** - All functions are available globally
2. **Follow existing patterns** - Check the documentation for correct function signatures
3. **Validate all inputs** - Use Joi validation schemas
4. **Test thoroughly** - Run unit tests before committing

## Available Global Functions

See `code/types/` for TypeScript definitions of all available SDK functions and types.
