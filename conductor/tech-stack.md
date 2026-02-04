# Technology Stack: Creative Intelligence Suite (CIS)

## Core Runtime & Language
- **Node.js (>=22.0.0):** The primary execution environment.
- **JavaScript (ESM):** Modern JavaScript modules are used throughout the project.

## Frameworks & Architecture
- **BMad Method Module:** Follows the standard structure for BMad Method extensions.
- **YAML-Based Definitions:** Agents and workflows are defined in YAML for portability and ease of configuration.

## Development & Quality Tools
- **ESLint (v9.33.0+):** For static analysis and code quality enforcement.
- **Prettier:** For consistent code formatting across JS, JSON, and YAML files.
- **Markdownlint-cli2:** To ensure documentation and prompt consistency.
- **Husky & Lint-staged:** For pre-commit validation of changes.

## Testing & Validation
- **Jest:** The primary testing framework for unit and integration tests.
- **c8:** Used for measuring code coverage.
- **Custom Schema Validation:** Built-in scripts (`test-agent-schema.js`, `validate-agent-schema.js`) to ensure YAML definitions adhere to the agent specification.

## Documentation & Frontend
- **Astro & Starlight:** Used for generating the documentation site and developer guides.

## Key Libraries
- **js-yaml / yaml:** For robust YAML parsing and serialization.
- **chalk / figlet / ora:** To provide a rich, interactive CLI experience.
- **fs-extra:** For simplified file system operations.
- **csv-parse:** To handle structured data in workflows (e.g., methods, frameworks).
