# Automated security checks

🌐 [Português](DEVSECOPS.md) · **English** · [Español](DEVSECOPS.es.md)

VMForge uses the existing automated tests in GitHub Actions and adds two complementary layers:

- Dependabot: checks weekly for updates to the Python ecosystem and to GitHub Actions. New versions may open Pull Requests, which must be reviewed before merging.
- CodeQL: analyzes Python code on Pull Requests, pushes to main, weekly runs and manual triggers. Findings may appear under Security > Code scanning on GitHub.

CodeQL and Dependabot do not replace integration tests with a real VirtualBox, human review, or validation of the repository's permissions and settings.

The CodeQL workflow needs permission to write security events. If the repository has CodeQL Default Setup enabled, check the configuration to avoid duplicate analyses before adding this advanced workflow.

Dependabot version updates are configured in `.github/dependabot.yml`. Dependabot security alerts and updates also depend on the repository settings.

The results and any failures of the new jobs must be reviewed in the Pull Request before merging. No automatic merge is enabled by this script.
