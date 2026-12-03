---
name: oauth-oidc
description: "Design and troubleshoot OAuth 2.0 and OpenID Connect integrations."
---

# Oauth Oidc

## Workflow

1. Identify client type, issuer and resource server.
2. Choose appropriate flows such as authorization code with PKCE or client credentials.
3. Validate issuer, audience, signature, expiry and relevant state or nonce.
4. Define scopes, token storage, rotation and logout behavior.

## Output

Authentication flow and configuration guidance.

## Constraints

Do not use ID tokens as API access tokens or disable token validation.
