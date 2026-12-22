---
layout: post
title: JFrog auth setup
date: 2026-12-22 18:45:38
excerpt: How to set up auth token for JFrog Artifactory.
categories: jfrog auth npm token
---

This post goes over how to set up auth token for [JFrog](https://jfrog.com/) Artifactory.

## Problem

If you try to install a package from JFrog Artifactory without credentials:

```sh
npm install
```

You'll get the error:

```
npm error code E401
npm error Incorrect or missing password.
npm error If you were trying to login, change your password, create an authentication token or enable two-factor authentication then that means you likely typed your password in incorrectly.
npm error Please try again, or recover your password at:
npm error   https://www.npmjs.com/forgot
npm error
npm error If you were doing some other operation then your saved credentials are probably out of date.
npm error To correct this please try logging in again with:
npm error   npm login
```

## Solution

First, install [JFrog CLI](https://jfrog.com/getcli/):

```sh
brew install jfrog-cli
```

Create a reference token by logging into **JFrog Platform** > **Edit Profile** > **Generate an Identity Token**.

Save a JFrog server connection so commands can connect and authenticate to it:

```sh
jf config add <my-server-id> --url="https://<my-org>.jfrog.io" --access-token="<my-access-token>"
```

> Replace `<my-access-token>` with your Identity Token.

Then check whether the configured Artifactory server is reachable and responding:

```sh
jf rt ping --server-id <my-server-id>
```

If it works, you'll get `OK`; otherwise, you'll see:

```json
{
  "errors": [
    {
      "status": 401,
      "message": "Props Authentication Token not found"
    }
  ]
}
```

If it's set up correctly, you can install:

```sh
jf npm install
```
