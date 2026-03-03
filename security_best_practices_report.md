# Security Best Practices Report

## Executive Summary
This audit focused on key management, update/install trust boundaries, and on-chain approval safety in `polymarket-cli`. The most important risks are credential exposure (private key handling) and unsigned software update trust. Both can lead to wallet compromise or arbitrary code execution if abused.

## Critical / High

### SBP-001: Private keys are exposed via CLI args and interactive input
- Impact: A local attacker or logging pipeline can recover wallet keys and steal funds.
- Evidence:
  - Global `--private-key` flag in [main.rs](/home/azureuser/PolybotV6/polymarket-cli/src/main.rs:22).
  - `wallet import <key>` positional argument in [wallet.rs](/home/azureuser/PolybotV6/polymarket-cli/src/commands/wallet.rs:31).
  - Setup prompt reads key with normal echoed input in [setup.rs](/home/azureuser/PolybotV6/polymarket-cli/src/commands/setup.rs:117).
  - README explicitly recommends the flag in [README.md](/home/azureuser/PolybotV6/polymarket-cli/README.md:60).
- Recommendation:
  - Remove/soft-deprecate `--private-key` and positional key args for production flows.
  - Add `--private-key-stdin` and hidden-input prompt mode (no terminal echo).
  - Update docs to prefer env var or keyring-backed secret retrieval.

### SBP-002: Update/install integrity check is not trust-anchored
- Impact: If release assets/checksums are both tampered, users can install malicious binaries (RCE).
- Evidence:
  - Binary and `checksums.txt` are fetched from the same release endpoint in [upgrade.rs](/home/azureuser/PolybotV6/polymarket-cli/src/commands/upgrade.rs:37), [upgrade.rs](/home/azureuser/PolybotV6/polymarket-cli/src/commands/upgrade.rs:50), and [install.sh](/home/azureuser/PolybotV6/polymarket-cli/install.sh:42), [install.sh](/home/azureuser/PolybotV6/polymarket-cli/install.sh:50).
- Recommendation:
  - Verify Sigstore/cosign or GPG-signed checksums with a pinned public identity.
  - Fail closed when signature verification is unavailable.

## Medium

### SBP-003: Wallet private key is stored unencrypted at rest
- Impact: Host compromise, backup leakage, or malware can exfiltrate funds.
- Evidence:
  - Raw private key persisted in JSON config in [config.rs](/home/azureuser/PolybotV6/polymarket-cli/src/config.rs:16), [config.rs](/home/azureuser/PolybotV6/polymarket-cli/src/config.rs:97), [config.rs](/home/azureuser/PolybotV6/polymarket-cli/src/config.rs:102).
- Recommendation:
  - Use OS keychain/secret manager by default (macOS Keychain, libsecret, Windows Credential Manager).
  - Keep file-based key storage as an explicit opt-in fallback only.

### SBP-004: Approval flow hard-codes legacy USDC contract
- Impact: Approvals/checks can target the wrong token contract, causing false readiness and operational loss/risk.
- Evidence:
  - Legacy USDC constant in [approve.rs](/home/azureuser/PolybotV6/polymarket-cli/src/commands/approve.rs:15), used in checks/approval calls at [approve.rs](/home/azureuser/PolybotV6/polymarket-cli/src/commands/approve.rs:105) and [approve.rs](/home/azureuser/PolybotV6/polymarket-cli/src/commands/approve.rs:141).
- Recommendation:
  - Source collateral token address from SDK/network config; support USDC.e vs native USDC explicitly.
  - Add runtime validation and clear warning if configured token differs from detected market collateral.
