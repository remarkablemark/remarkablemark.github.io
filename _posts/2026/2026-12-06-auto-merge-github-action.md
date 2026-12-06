---
layout: post
title: Auto-merge Pull Requests in GitHub Actions
date: 2026-12-06 18:04:03
excerpt: Enable GitHub auto-merge for a pull request with the auto-merge GitHub Action.
categories: github actions pr auto-merge ci
---

This post goes over how to enable GitHub auto-merge for a pull request with [`remarkablemark/auto-merge`](https://github.com/remarkablemark/auto-merge).

## Motivation

I wanted to create a GitHub Action that enables auto-merge for a pull request once all merge requirements are met.

## Usage

Add the action to a workflow that runs on pull requests:

```yml
# .github/workflows/auto-merge.yml
on: pull_request
jobs:
  auto-merge:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - name: Auto-merge PR
        uses: remarkablemark/auto-merge@v1
```

The action enables auto-merge for the pull request that triggered the workflow. The PR will merge automatically once all required checks pass.

## Inputs

Configure the action by passing inputs:

{% raw %}

```yml
- uses: remarkablemark/auto-merge@v1
  with:
    token: ${{ secrets.PAT }}
    repository: owner/repo
    merge-method: squash
    pull-request: 42
    approve: true
```

| Input | Description |
| -------------- | -------------------------------------------------------- |
| `merge-method` | The merge method: `merge` (default), `squash`, or `rebase`. |
| `pull-request` | The pull request number (defaults to `${{ github.event.pull_request.number }}`). |
| `token` | GitHub token used to authenticate (defaults to `${{ github.token }}`). |
| `repository` | The repository containing the pull request (defaults to `${{ github.repository }}`). |
| `approve` | Approve the PR (defaults to `false`). |

{% endraw %}

## Permissions

The workflow needs the permissions:

```yml
permissions:
  contents: write
  pull-requests: write
```

Enable the **Settings**:

1. **General** → **Allow auto-merge**
2. **Actions** → **General** → **Workflow permissions** → **Read and write permissions** and **Allow GitHub Actions to create and approve pull requests**

See the [README](https://github.com/remarkablemark/auto-merge#readme) for more details.
