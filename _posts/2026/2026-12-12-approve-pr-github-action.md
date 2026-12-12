---
layout: post
title: Approve Pull Requests in GitHub Actions
date: 2026-12-12 18:13:04
excerpt: Approve a pull request with the approve-pr GitHub Action.
categories: github actions pr approve ci
---

This post goes over how to approve a pull request with [`remarkablemark/approve-pr`](https://github.com/remarkablemark/approve-pr).

## Usage

Use the action in your workflow:

```yml
# .github/workflows/approve-pr.yml
on: pull_request
jobs:
  approve-pr:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - name: Approve PR
        uses: remarkablemark/approve-pr@v1
```

You can even approve a PR in another repository:

{% raw %}

```yml
- uses: remarkablemark/approve-pr@v1
  with:
    token: ${{ secrets.PAT }}
    repository: owner/repo
    pull-request: 42
```

## Inputs

| Input | Description |
| -------------- | -------------------------------------------------------- |
| `pull-request` | The pull request number (defaults to `${{ github.event.pull_request.number }}`). |
| `token` | GitHub token used to authenticate (defaults to `${{ github.token }}`). |
| `repository` | The repository containing the pull request (defaults to `${{ github.repository }}`). |

{% endraw %}

## Permissions

The workflow needs the permissions:

```yml
permissions:
  pull-requests: write
```

Enable **Settings** → **Actions** → **General** → **Workflow permissions** → **Allow GitHub Actions to create and approve pull requests**.

See the [README](https://github.com/remarkablemark/approve-pr#readme) for more details.
