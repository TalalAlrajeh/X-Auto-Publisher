# Contributing / المساهمة

Contributions are welcome, especially improvements to reliability, localization, duplicate prevention and source validation.

1. Open an issue describing the problem or proposed change.
2. Fork the repository and create a focused branch.
3. Use Node.js 22. Run `node --check src/publisher.mjs`, `node --check src/stock-analysis.mjs` and `node --test tests/*.test.mjs`.
4. Use mocked responses for tests; never use live publishing credentials or enable publishing during development.
5. Open a pull request with a description, test results and any limitations.

Do not commit credentials, channel identifiers tied to private accounts, personal data, or unverified financial claims. Keep changes small and preserve source attribution. Avoid automated bulk publishing or platform-policy violations.

## بالعربية
نرحب بالمساهمات في الاختبارات والتوثيق وتحسين موثوقية المصادر ومنع التكرار. افتح Issue ثم أرسل Pull Request مع نتائج الاختبارات. لا تستخدم مفاتيح حقيقية أو تنشر محتوى أثناء الاختبار.
