## Compatibility

stevedore aims to be a *nix command line tool, so no particular steps are made to support other platforms at this time. PRs and contributions are of course welcome.

## Toolchain Automation

stevedore uses:

- [Dependabot](https://docs.github.com/en/code-security/dependabot) for:
  - [Go dependencies](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file#package-ecosystem)
  - [GitHub Actions](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/keeping-your-actions-up-to-date-with-dependabot)
- [Renovate](https://docs.renovatebot.com/) for:
  - [pre-commit](https://pre-commit.com/)