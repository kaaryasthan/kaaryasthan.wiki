# Contributing to Kaaryasthan

This document provides all the details required for a contributor.  The [CONTRIBUTING.md](https://github.com/kaaryasthan/kaaryasthan/blob/master/CONTRIBUTING.md) has some basic information.

To set up the development environment, you can follow the instructions in the [README.md](https://github.com/kaaryasthan/kaaryasthan/blob/master/README.md).

## Environment variables

```
export KAARYASTHAN_POSTGRES_HOST=localhost
export KAARYASTHAN_POSTGRES_PORT=5432
export KAARYASTHAN_POSTGRES_USER=jack
export KAARYASTHAN_POSTGRES_DATABASE=kstn
export KAARYASTHAN_POSTGRES_PASSWORD=secret
export KAARYASTHAN_POSTGRES_SSL_MODE=disable
export KAARYASTHAN_HTTP_ADDRESS=:8081
export KAARYASTHAN_TOKEN_SECRET_KEY=secret
export KAARYASTHAN_DEVELOPER_MODE=true
export KAARYASTHAN_BLEVE_INDEX_PATH=/var/cache/kaaryasthan
export KAARYASTHAN_SENDINBLUE_KEY=secret
export KAARYASTHAN_BASE_URL=http://localhost:4200
export KAARYASTHAN_EMAIL_SENDER=noreply@example.org
export KAARYASTHAN_EMAIL_REPLY_TO=noreply@example.org
```

## Pull Requests

Please write [tests](https://saucelabs.com/blog/top-10-benefits-of-automated-testing) when you are fixing an issue or adding a new feature.  You should consider the [test driven development](https://en.wikipedia.org/wiki/Test-driven_development) to implement new features.

Please write a [good commit message](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) before sending PR. After sending the PR, you can update the commit message in the PR description. Commit messages will be squashed into a single commit before merging.
