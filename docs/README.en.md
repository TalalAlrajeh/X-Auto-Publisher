# X Auto Publisher

An Arabic-first, Node.js automation project for scheduling educational financial content on X through Buffer and GitHub Actions. It does not require an OpenAI API key. It includes duplicate-prevention logic, conditional financial analysis and source freshness checks.

## Getting started safely

Use Node.js 22, clone the repository and run:

```sh
node --check src/publisher.mjs
node --check src/stock-analysis.mjs
node --test tests/*.test.mjs
```

Read the [Arabic README](../README.md) for the full configuration and scheduling behavior. Publishing requires a compatible Buffer account and API access. Configure BUFFER_API_KEY as a GitHub secret, BUFFER_CHANNEL_ID and BUFFER_ORGANIZATION_ID as variables. Set PUBLISH_ENABLED=false while testing. Never use another person's account without authorization.

## Limitations

The existing schedule and some content are specific to Saudi Arabia and DueNox. General-purpose configuration is a potential future improvement, not an implemented feature. External data and Buffer availability are not guaranteed. Financial content is educational and not investment advice. Follow the policies of X, Buffer and data providers.

See [contributing](../CONTRIBUTING.md) and [security](../SECURITY.md).
