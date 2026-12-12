# BTC Migration Kit

Open-source tooling, in Rust, that tells a Bitcoin holder, a wallet or a custodian which of their outputs already have a
public key on the chain, following [BIP 362](https://github.com/bitcoin/bips/pull/2294), and prepares the unsigned
transactions that move them, to be signed on the hardware signer they already use. It holds no keys and signs nothing.

- [btc-migration-kit](https://github.com/btcmigrationkit/btc-migration-kit): the scanner, the migration (plan, PSBTs,
  finalization, the check after), a custodian mode with signed policies and an audit log, a local API and a desktop
  window.
- [btcmigrationkit.com](https://btcmigrationkit.com): check your addresses in your browser, in 16 languages.

Licensed MIT or Apache-2.0. Security reports: through GitHub's private vulnerability reporting on the repository.
