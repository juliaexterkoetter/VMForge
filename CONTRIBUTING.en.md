# How to contribute to VMForge Community

🌐 [Português](CONTRIBUTING.md) · **English** · [Español](CONTRIBUTING.es.md)

Contributions of code, tests, documentation, security fixes and accessibility improvements are welcome.

Before working on a large change, open an issue to discuss the proposal. For a small fix, you can open a Pull Request directly.

## Environment and tests

Use Python 3.12 or 3.14. Run, from the project root:

```bash
python -B -m unittest discover -s tests -q
```

Keep compatibility with Windows and Ubuntu where applicable. Include tests for new behavior and fixes. Do not run tests on virtual machines or systems without authorization.

## Security and privacy

Never include credentials, tokens, personal data, real lab UUIDs, VDI images or private configuration files. Review the diff before submitting.

Changes that affect file validation, VBoxManage execution or VM protection must keep the safe behavior and add appropriate tests.

## Accessibility

Prioritize interfaces that work from the keyboard, clear text for screen readers and messages that do not rely on color alone.

## Contribution license

The project uses the Apache License, Version 2.0. Contributions intentionally submitted for inclusion in the project are offered under the terms of section 5 of that license, unless explicitly stated otherwise and accepted by the maintainer.

Only contribute material you have the right to make available. Copyright of contributions is not automatically transferred to the maintainer. Submitting a PR does not, by itself, authorize relicensing contributions under different terms.

## Conduct

Be respectful and keep technical discussions constructive. Harassment, discrimination and exposure of private data are not accepted.
