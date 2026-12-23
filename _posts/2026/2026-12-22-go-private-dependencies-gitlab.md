---
layout: post
title: Install private Go dependencies on GitLab
date: 2026-12-22 19:00:39
excerpt: How to install private Go dependencies on GitLab.
categories: go gitlab dependencies token
---

This post goes over how to install private [Go](https://go.dev/) dependencies on [GitLab](https://gitlab.com/).

## Problem

When installing a private Go dependency on GitLab:

```sh
go mod tidy
```

You might see this error:

```
fatal: could not read Username for 'https://gitlab.com': terminal prompts disabled
Confirm the import path was entered correctly.
If this is a private repository, see https://go.dev/doc/faq#git_https for additional information.
```

Or this one:

```
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

## Solution

Configure Go to bypass the public module services:

```sh
go env -w 'GOPRIVATE=gitlab.com/<my-org>/*'
```

> Replace `<my-org>` with the organization you have access to.

Generate a [personal access token](https://gitlab.com/-/user_settings/personal_access_tokens/legacy/new) scoped to:

- read_api
- read_repository

Then update `~/.netrc` with your username and PAT:

```
machine gitlab.com
login <my-gitlab-username>
password <my-gitlab-pat>
```

Optionally on macOS/Linux, restrict access to that file:

```sh
chmod 600 ~/.netrc
```

Now download your modules:

```sh
go mod tidy
```
