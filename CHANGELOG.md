# Changelog

## Unreleased

### Documentation

- README: the PAM Native row of the requirements table says 1.19.0 to < 2.0.0, the range of
  `pam-native.plugin.json`. It said 0.8.0 to < 2.0.0, so a project on an older core read that the
  plugin was compatible and Composer and `pam` refused it (push-in/pam-team#147).

## 0.4.0 - 2026-12-09

- `SignedFlagSnapshot::fromJson()` works on Android and iOS. It verified signatures with
  `sodium_crypto_sign_verify_detached()`, and the PAM mobile PHP runtime has no ext-sodium, so on a
  device every signed snapshot failed with `Error: Undefined constant "SODIUM_CRYPTO_SIGN_PUBLICKEYBYTES"`
  instead of being verified. It now verifies through `Pam\Native\Crypto::ed25519Verify()`: ext-sodium
  where it is loaded (tests, desktop, servers), the PAM Native host elsewhere, with the same decisions.
- Requires `pushinbr/pam-native` 1.19 or later (the first core with `Pam\Native\Crypto` and the host's
  `pam_native_crypto()`); the plugin manifest's minimum is 1.19.0. Apps on an older core keep 0.3.1.
- Tests: the verification through the host (`Crypto::useBackend(CryptoBackend::Native)`), and the core's
  `MobileRuntimeAudit` over `src/`, which fails on any PHP extension the device runtime lacks.

## 0.3.1 - 2026-12-08

- Installs with PAM Native 1.x: `pushinbr/pam-native` accepts `^0.8 || ^0.9 || ^0.10 || ^1.0`,
  and the plugin manifest accepts cores below 2.0.0. No code change since 0.3.0.

## 0.3.0 - 2026-08-23

- `SignedFlagSnapshot`: Ed25519-signed, expiring and revisioned flag snapshots, bounded to
  one MiB and verified against a pinned key-id allowlist before activation.

## 0.2.0 - 2026-08-23

- Supports PAM Native 0.8 on PHP 8.5.

## 0.1.1 - 2026-08-01

- Documents the production installation path.

## 0.1.0 - 2026-08-01

- Initial public release of the documented PAM Native package contract.
- Add bounded input validation, sequential integer protocol enums, automated
  package tests, and PHP 8.4/8.5 continuous integration.

