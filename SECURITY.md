# Security policy

Thank you for helping keep Hush and its users safe.

## Supported versions

Hush is in early development. Security fixes are applied to the `main` branch of every repository. Once we publish tagged releases (`v0.x`, `v1.x`), this section will be updated with a support matrix.

## Reporting a vulnerability

**Please do NOT open a public GitHub issue** for security vulnerabilities.

Instead, use GitHub's private vulnerability reporting:

1. Go to the affected repository (e.g. <https://github.com/open-hush/hush-device>).
2. Open the **Security** tab.
3. Click **Report a vulnerability**.

If private reporting is not available for some reason, email **security@open-hush.com** with:

- A description of the issue and its impact.
- Steps to reproduce, ideally a minimal proof of concept.
- The affected repository and commit/version.
- Whether the issue is already public (and where).

## What to expect

- Acknowledgement within **3 business days**.
- An initial assessment and severity classification within **10 business days**.
- A fix or mitigation plan communicated back to you. We aim to ship fixes within **30 days** for high-severity issues; lower-severity issues may take longer depending on scope.
- Public disclosure coordinated with you. We credit reporters in the release notes unless you ask to remain anonymous.

## Scope

In scope:

- `hush-device` firmware (XIAO ESP32-S3): RCE, secret leakage, OTA tampering, BLE pairing abuses.
- `hush-backend` API and dashboard: authn/authz bypass, IDOR, RCE, SSRF, SQLi, XSS, secret leakage.
- `hush-app` mobile app: credential theft, token leakage, insecure storage, broken BLE pairing flow.
- `hush-protocol`: spec ambiguities that cause secure-by-default consumers to become insecure.

Out of scope:

- Denial-of-service attacks that require flooding (network or BLE).
- Issues that require a malicious app already installed on the user's phone with full permissions.
- Self-XSS and other issues that require an already-compromised admin account.
- Best-practice findings without a concrete exploit (e.g. "you should add header X").

## Safe harbor

If you make a good-faith effort to comply with this policy during your
security research, we will consider your research to be **authorised**,
and:

- We will not initiate or recommend any legal action against you, nor
  report you to law enforcement, for activities consistent with this
  policy.
- We consider activities conducted consistent with this policy to be
  authorised conduct under the Computer Fraud and Abuse Act (CFAA), the
  DMCA anti-circumvention provisions, and analogous laws in other
  jurisdictions.
- If a third party initiates legal action against you for activities that
  were clearly conducted in compliance with this policy, we will make our
  authorisation known.

To stay within scope of this safe harbor, please:

- Only interact with accounts, data, devices and infrastructure that
  belong to you or that you have explicit permission to test.
- Avoid privacy violations, destruction of data, and interruption or
  degradation of our services. Stop and report as soon as you have a
  proof of concept; do not pivot further.
- Give us a reasonable amount of time to investigate and mitigate before
  any public disclosure.

This safe harbor does not apply to activities outside of what is described
here, and does not override applicable law or any obligations to third
parties.
