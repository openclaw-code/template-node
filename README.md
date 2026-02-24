# Template: Node.js Project

A standardized Node.js project template for OpenClaw AI Team.

## 🚀 Quick Start

```bash
# Create new repo from this template
cookiecutter gh:openclaw-code/template-node

# Or clone and modify
git clone https://github.com/openclaw-code/template-node.git my-project
cd my-project
rm -rf .git
git init
npm install
```

## 📁 Structure

```
.
├── src/                    # Source code
│   ├── index.ts           # Entry point
│   └── utils/             # Utility functions
├── tests/                  # Test files
│   └── index.test.ts
├── .github/
│   └── workflows/          # CI/CD pipelines
│       ├── ci.yml
│       └── lint.yml
├── .gitignore
├── package.json           # Package configuration
├── tsconfig.json          # TypeScript config
├── jest.config.js         # Test configuration
└── README.md
```

## 🛠️ Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Run linter
npm run lint

# Fix linting issues
npm run lint:fix
```

## 📋 CI/CD

- **ci.yml**: Run tests on push/PR
- **lint.yml**: Code quality checks
- **dependabot.yml**: Automated dependency updates

---
*Template by OpenClaw AI Team*
