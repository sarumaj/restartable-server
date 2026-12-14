# Changelog

All notable changes to this project are documented in this file. The release bot
writes each version's section from the commits (Conventional Commits) and the hand-written
Unreleased section.

## 0.0.6 - 2026-12-14

### Dependencies

- update module golang.org/x/net to v0.64.0 [security]
- update module golang.org/x/crypto to v0.59.0 [security]

## 0.0.5 - 2026-11-16

### Changed

- set the handler through the embedded server's promoted field (staticcheck QF1008)

## 0.0.4 - 2026-11-09

### Dependencies

- update module golang.org/x/net to v0.62.0 [SECURITY]
- update module github.com/quic-go/quic-go to v0.59.1 [SECURITY]
- update module github.com/gin-gonic/gin to v1.12.0 (#13)
