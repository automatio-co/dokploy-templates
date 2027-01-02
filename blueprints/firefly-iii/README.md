# Firefly III

Firefly III is a self-hosted personal finance manager for budgets, accounts, transactions, categories, and reports.

This Dokploy template includes:

- Firefly III core web application
- MariaDB database with generated credentials
- Persistent upload and database volumes
- Daily cron runner using Firefly III's static cron token
- Dokploy domain routing on the application service

The first start makes the owner's account before the site is reachable. Sign in with `FIREFLY_ADMIN_EMAIL` and the generated `FIREFLY_ADMIN_PASSWORD` from the environment settings, then put your own address and password in Profile. Nobody else can register unless you turn registration on in the administration.
