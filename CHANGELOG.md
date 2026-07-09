# Changelog

## [2.0.2] - 2026-07-09
- Managing client auth batter way
- Improved types network readable
- Deprecated access_key from server auth.

## [2.0.1] - 2026-05-27
- TLS Encryption: Implemented native TLS support for secure database socket communication.
- HMAC Authentication: Added HMAC-SHA-256 signature verification to the client handshake process.
- Configuration Engine: Enhanced configuration parsing with multi-tier environmental fallbacks.
- 4-Byte Frame Headers: Upgraded the network protocol frame header from 2 bytes to 4 bytes to support larger payloads. This breaks compatibility with legacy nodes.

## [1.0.0] - 2025-07-10
- Initial release.
