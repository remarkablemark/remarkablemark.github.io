---
layout: post
title: Go "export data version is greater than maximum supported version"
date: 2026-12-23 11:58:00
excerpt: How I troubleshooted Go's "export data version is greater than maximum supported version" error.
categories: go error version
---

## Problem

I recently saw an error while type-checking a Go project:

```
could not import encoding/base64 (/opt/homebrew/Cellar/go/1.27.5/libexec/src/encoding/base64/base64.go:9:2: could not import internal/byteorder (-: could not load export data: internal error in importing "internal/byteorder" (cannot decode "internal/byteorder", export data version 5 is greater than maximum supported version 2); please report an issue)) (typecheck)
```

This error indicated a version mismatch between the Go toolchain and the tool doing the type-checking in my setup.

## Solution

So what I did is set the `GOTOOLCHAIN` environment variable in my shell configuration.

In my setup, selecting Go `1.26.2` resolved the error so I added this to my `.zshrc`:

```bash
export GOTOOLCHAIN=go1.26.2+auto
```

> This selects Go `1.26.2` as the starting toolchain and allows automatic upgrades if the project requires a newer one.

Then I reloaded my shell before running my Go command again:

```sh
source ~/.zshrc
```
