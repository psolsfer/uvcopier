# Automated pre-commit hook updates

The repository includes a GitHub Actions workflow that periodically updates pre-commit hook versions and opens a pull request when updates are available.

To enable this functionality:

1. Go to **Settings → Actions → General → Workflow permissions**.
2. Enable **Allow GitHub Actions to create and approve pull requests**.
3. Save the changes.

The workflow runs automatically on the first day of each month. It can also be triggered manually from **Actions → Update pre-commit hooks → Run workflow**.

If you prefer to manage hook versions manually, you can disable or remove `.github/workflows/pre-commit-autoupdate.yml`.
