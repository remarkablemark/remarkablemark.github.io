---
layout: post
title: Keycloak key troubleshooting
date: 2026-12-23 11:22:33
excerpt: Keycloak signing key missing from the certs endpoint until a token is issued.
categories: keycloak key certs
---

This post documents a behavior observed in a particular [Keycloak](https://www.keycloak.org/) setup where a configured signing key was missing from the realm's certs endpoint until the realm issued a token.

## Problem

I encountered a situation where my key was not showing up in the certs endpoint:

```sh
curl -s "http://localhost:8180/realms/<your-realm>/protocol/openid-connect/certs" | jq
```

I checked the key provider's status and configuration under **Realm settings** → **Keys**. In my setup, the key still wasn't present in the JWKS, but after requesting a token, it appeared.

## Solution

I made a token request to the Keycloak `/token` endpoint:

```bash
curl -X POST "http://localhost:8180/realms/<your-realm>/protocol/openid-connect/token" \
  -d "client_id=<your-client-id>" \
  -d "client_secret=<your-client-secret>" \
  -d "grant_type=client_credentials"
```

This requires a confidential client configured for client credentials (service accounts). Replace the placeholders (e.g., `<your-...>`) with your realm name, client ID, and client secret. The secret is in the client's **Credentials** tab.

In my setup, the key appeared in the JWKS after this request. This was an observed workaround and it may not apply to every Keycloak configuration.
