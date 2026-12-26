# Security policy

## Reporting a vulnerability

Please don't open a public issue or discussion for a security problem.

Email **support@bententechnologies.com** with "Security" in the subject line, and include:

- what you found and where (SDK version, request type, method or endpoint)
- steps to reproduce it
- what an attacker could do with it

Never include real API keys, tokens or other people's phone numbers in a report. Use placeholders instead.

We'll confirm that we've received your report and keep you updated while we work on a fix. Please give us a chance to fix the problem before you disclose it publicly.

This address also covers problems with the hosted Benten service and the Benten App, not only this SDK.

## Supported versions

| Package | Version | Security fixes |
|---|---|---|
| Benten.SDK | 1.0.1 (latest) | Yes |
| Benten.SDK | 1.0.0 | Please upgrade to 1.0.1 (drop-in, no API changes) |

Fixes are released as a new version on [NuGet](https://www.nuget.org/packages/Benten.SDK).

## Keeping your integration safe

- Keep your API key (`bnt_sk_...`) on your server, in user secrets, environment variables or a key vault. Never put it in a mobile app, browser JavaScript or source control.
- If a key may have leaked, revoke it and create a new one. A revoked key stops working within an hour.
- Proceed only when `result.IsApproved` is true. Treat a denial, a timeout, an error or an exception as "not approved".

See the [developer guide](https://www.bententechnologies.com/dev-guide.html) for details.

The Benten team
