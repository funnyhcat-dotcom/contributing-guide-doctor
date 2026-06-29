# Contributing

Thanks for helping improve this open-source project. Please follow the Code of Conduct and keep discussions respectful.

## Development environment / setup

- Fork the repo and create a branch from `main`.
- Use Node >=18. If you use `nvm`, run `nvm use 18`.
- Install dependencies with `npm install`.
- Copy `.env.example` to `.env` if you use Docker Compose for local services.

## Test command / checks

Run these before opening a pull request:

```bash
npm test
npm run check
npm run lint
```

## Coding standards

Use the existing style. Run Prettier/ESLint formatting where available. Keep changes small and focused.

## Issue workflow

Open an issue for bugs, feature requests, or design discussions before large changes. New contributors can start with `good first issue` or `help wanted` labels.

## Pull request workflow

- Link the issue your PR fixes.
- Include tests or explain why tests are not needed.
- Update the changelog when behavior changes.
- Use clear commits; conventional commit messages are welcome.
- Wait for review and address feedback.

## Security reporting

Please do not open public issues for vulnerabilities. Use GitHub private security advisories or email security@example.com for responsible disclosure.

## License / contribution terms

By contributing, you agree that your contribution is licensed under the project license. No CLA or DCO is required.

## Cross-platform notes

The project is tested on macOS, Linux, and Windows in CI.
