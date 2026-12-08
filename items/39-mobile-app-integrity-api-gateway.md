# Verifying mobile app integrity at the API layer using AWS serverless

## What it is

**Architecture pattern.** A two-layer serverless defense for REST APIs on Amazon API Gateway that verifies both *who* is calling (user auth, such as Cognito) and *what* client is calling (an unmodified official mobile app):

1. **Gateway layer (platform attestation + Lambda authorizer):** An Attestation Exchange Lambda verifies Google Play Integrity (Android) or Apple App Attest (iOS 14+) verdicts once against vendor public keys and mints a short-lived locally-signed token (5–15 minute TTL) using a rotating key in AWS Secrets Manager. An API Gateway `REQUEST` Lambda authorizer validates both the `Authorization` access token and the custom attestation header on every call with no external network round trip.
2. **Edge layer (AWS WAF Mobile SDK):** The native iOS/Android SDK solves an on-device proof-of-work challenge to obtain an `aws-waf-token` cookie (refreshed every 88–300 seconds), letting WAF block scripts and non-SDK traffic before it consumes API Gateway or Lambda invocations.

## Why it fits our stack

Applicable whenever a CDK-managed API Gateway + Lambda backend serves a mobile client and standard user authentication is not enough to block reverse-engineered or unofficial clients using valid user credentials. Both layers fit cleanly into a CDK serverless stack.

## Gotchas

- **Authorizer cache configuration:** Set `authorizerResultTtlInSeconds` well below the shortest token lifetime (or `0` to disable caching), and include both the `Authorization` header and the custom attestation header in the identity sources so stale `Allow`/`Deny` decisions are not served after token rotation or expiry.
- **AWS WAF Mobile SDK prerequisites:** Requires opening an AWS Support case for access and subscribing to a paid intelligent threat mitigation managed rule group (Bot Control Targeted, Account Takeover Prevention, or Account Creation Fraud Prevention). The managed rule group only labels requests (`awswaf:managed:token:absent` / `rejected`); you must add a custom Block rule scoped to your API paths.
- **Platform and device constraints:** Google Play Integrity requires Google Play Services and Play Protect certification (excludes AOSP, de-Googled, and rooted devices); Apple App Attest requires iOS 14+ on a physical device. Both impose rate limits, so build exponential backoff for transient attestation failures.

## Official sources

- [AWS Compute Blog: Verifying mobile app integrity at the API layer](https://aws.amazon.com/blogs/compute/verifying-mobile-app-integrity-at-the-api-layer-using-aws-serverless/)
- [Sample repository: mobile app integrity verification](https://github.com/aws-samples/sample-mobile-app-integrity-verification-serverless)
- [AWS WAF mobile application integration](https://docs.aws.amazon.com/waf/latest/developerguide/waf-mobile-sdk.html)
