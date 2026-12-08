# Security Policy

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

To report a vulnerability in any public repository under the `greatliontech` organization, use **GitHub Private Vulnerability Reporting** on the affected repository:

1. Open the affected repository on GitHub (for example `https://github.com/greatliontech/semrel`).
2. Navigate to the **Security** tab.
3. Select **Advisories** → **Report a vulnerability**.

Include as much of the following as you can so we can reproduce and assess impact quickly:

- Affected repository, version or commit SHA, and platform (`GOOS`/`GOARCH`, editor, or runner version).
- Minimal reproduction steps, proof-of-concept input, or configuration.
- Expected vs. actual behavior and estimated security impact (for example sandbox escape, provenance bypass, credential leak, or arbitrary code execution).

## Response Expectations

- We aim to acknowledge private vulnerability reports promptly and coordinate investigation, remediation, and disclosure timing with you through the private GitHub Security Advisory thread.
- Please allow time for a fix and release before public disclosure.

## Supported Versions

Security fixes are released on the latest `0.x`/`v0.x` (and, once published, latest major) release line of each maintained repository. Legacy frozen releases and deprecated shims (such as `greatliontech/semrel`'s deprecated root composite action, frozen at `semrel` `0.7.0`) do not receive new features or security fixes; upgrade to the current supported release line (and migrate from `greatliontech/semrel`'s root action to [`greatliontech/semrel-action`](https://github.com/greatliontech/semrel-action)).

## Scope Notes

- **`pb-plugins` catalog:** The catalog build tooling and recipes in `greatliontech/pb-plugins` are maintained by Great Lion Tech. Vulnerabilities inside packaged upstream `protoc` plugins should also be reported upstream to their respective maintainers; for active (non-frozen) catalog entries on tracked release lines, `pb-plugins` publishes a new versioned OCI artifact once upstream ships a fix (previously published tags are immutable).
- **Provenance and artifact verification:** Where a release publishes SHA-256 checksums, signed Git tags, or Sigstore keyless signatures (such as `pb` release `checksums.txt.sigstore.json` `cosign` bundles, `pb-plugins` OCI manifest lists signed with `cosign`, and `pb-rules` / `buf-rules` release tags signed with `gitsign` in offline Rekor mode), verify them before use; please report any verification bypass or policy-enforcement discrepancy immediately.
