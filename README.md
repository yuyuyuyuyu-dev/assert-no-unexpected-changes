# assert-no-unexpected-changes

[![CI](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/actions/workflows/ci.yml?query=branch%3Amain)
[![Release](https://img.shields.io/github/v/release/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/releases/latest)
[![Release date](https://img.shields.io/github/release-date/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/releases/latest)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-2088FF?logo=githubactions&logoColor=white)](https://github.com/marketplace/actions/assert-no-unexpected-changes)
[![License](https://img.shields.io/github/license/yuyuyuyuyu-dev/assert-no-unexpected-changes)](LICENSE)

[![Stars](https://img.shields.io/github/stars/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes)
[![Forks](https://img.shields.io/github/forks/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/forks)
[![Watchers](https://img.shields.io/github/watchers/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes)
[![Contributors](https://img.shields.io/github/contributors/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/graphs/contributors)

[![Open issues](https://img.shields.io/github/issues/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/issues)
[![Closed issues](https://img.shields.io/github/issues-closed/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/issues?q=is%3Aissue+is%3Aclosed)
[![Open pull requests](https://img.shields.io/github/issues-pr/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/pulls)
[![Closed pull requests](https://img.shields.io/github/issues-pr-closed/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/pulls?q=is%3Apr+is%3Aclosed)

[![Last commit](https://img.shields.io/github/last-commit/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/commits/main)
[![Commit activity](https://img.shields.io/github/commit-activity/m/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/graphs/commit-activity)
[![Total commits](https://img.shields.io/github/commit-activity/t/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/commits/main)
[![Commits since the latest release](https://img.shields.io/github/commits-since/yuyuyuyuyu-dev/assert-no-unexpected-changes/latest)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes/commits/main)
[![Created at](https://img.shields.io/github/created-at/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes)

[![Top language](https://img.shields.io/github/languages/top/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes)
[![Language count](https://img.shields.io/github/languages/count/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes)
[![Code size](https://img.shields.io/github/languages/code-size/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes)
[![Repository size](https://img.shields.io/github/repo-size/yuyuyuyuyu-dev/assert-no-unexpected-changes)](https://github.com/yuyuyuyuyu-dev/assert-no-unexpected-changes)

[![Biome](https://img.shields.io/badge/Biome-60A5FA?logo=biome&logoColor=white)](https://biomejs.dev)
[![ShellCheck](https://img.shields.io/badge/ShellCheck-4EAA25?logo=gnubash&logoColor=white)](https://www.shellcheck.net)
[![shfmt](https://img.shields.io/badge/shfmt-4EAA25?logo=gnubash&logoColor=white)](https://github.com/mvdan/sh)
[![actionlint](https://img.shields.io/badge/actionlint-2088FF?logo=githubactions&logoColor=white)](https://github.com/rhysd/actionlint)
[![Renovate](https://img.shields.io/badge/Renovate-1A1F6C?logo=renovate&logoColor=white)](https://docs.renovatebot.com)
[![Conventional Commits](https://img.shields.io/badge/Conventional_Commits-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)

[![GitHub Sponsors](https://img.shields.io/github/sponsors/yuyuyuyuyu-dev?logo=githubsponsors)](https://github.com/sponsors/yuyuyuyuyu-dev)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF6433?logo=kofi&logoColor=white)](https://ko-fi.com/yuyuyuyuyu_dev)

This action asserts that your desktop app, CLI tool or anything else makes no unexpected changes.

**Table of Contents**

- [Why it was built](#why-it-was-built)
- [What it does](#what-it-does)
- [How to use](#how-to-use)
- [License](#license)

## Why it was built

This GitHub Action was built to verify that code an AI wrote does nothing "strange", treating the code as a black box.

I was about to post on social media that I had built a desktop app when a thought stopped me: if I say an AI built it, some people are going to worry that it will do something strange to their machine.
So I asked myself what "something strange" would actually be, and the first answer that came to mind was files deleted or rewritten behind their back.
Nothing seemed to exist that would catch it, and if a thing does not exist, you may as well make it, so I wrote this action.

## What it does

This action prepares two Docker containers: one runs only the `arrange` phase, and the other runs both the `arrange` and `act` phases.
More precisely, it writes a Dockerfile that starts from `image`, copies the workspace (`GITHUB_WORKSPACE`) into `workdir` with `COPY` and runs the `arrange` phase, and builds an image from it.
From that image it starts two containers, runs the `act` phase in only one of them, and runs `docker diff` on both.
Then it checks the difference between the two containers against `allowlist` to detect violations.
If there are any, the step fails with an error like this:

```text
Error: 2 change(s) outside the allowlist
A /unexpected
D /expected
```

`A` means created, `C` means changed and `D` means deleted.

## How to use

```yaml
# Please replace ${checkout-latest-version} and ${this-action-latest-version} with the latest version numbers, such as `v1`.
runs-on: ubuntu-latest # Must be a Linux runner.
steps:
  - uses: actions/checkout@${checkout-latest-version}
  - uses: yuyuyuyuyu-dev/assert-no-unexpected-changes@${this-action-latest-version}
    with:
      arrange: | # Optional. Run in `sh`. Its changes are not checked.
        some-setup-commands
        for-example-install-the-dependencies
        build-the-thing
        or-anything-else
      act: | # Run in `sh`. Its changes are checked.
        some-commands-to-verify
        for-example-run-tests
        ./the-built-executable
        or-anything-else
      allowlist: | # Optional. Absolute paths that may change, one per line. `*` also matches `/`.
        /this/path/alone
        /everything/below/this/*
      workdir: /path/to/workdir # Optional. Defaults to `/workdir`. Changes under it are not checked.
      image: some-image:a-tag # Optional. Defaults to Ubuntu. Must run as root to change the copied workspace.
```

## License

[MIT](LICENSE)
