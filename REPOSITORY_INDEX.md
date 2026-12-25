# ECH-OS Public Repository Index

This repository is the public-facing index for ECH-OS project documentation and public reference repositories. It is not an operational control plane, bank, depository, clearinghouse, or payment processor.

## Public reference repositories

| Repository | Reference area |
|---|---|
| [ECHverse-](https://github.com/PremoHD/ECHverse-) | Legacy ECHverse infrastructure and deployment reference; treat as unverified until reviewed. |
| [jbits](https://github.com/PremoHD/jbits) | C++ block/hash/node prototype. |
| [jchainstack](https://github.com/PremoHD/jchainstack) | JChain setup and documentation artifacts. |
| [ellisbank-stack](https://github.com/PremoHD/ellisbank-stack) | Banking-stack and wire-network engineering reference; not proof of regulated status or live rail access. |
| [ellis-fintech-ledger](https://github.com/PremoHD/ellis-fintech-ledger) | Agent and ledger automation prototype. |
| [quantum_upgrade](https://github.com/PremoHD/quantum_upgrade) | Standalone application prototype. |
| [grant-agent](https://github.com/PremoHD/grant-agent) | Grant workflow/agent project. |
| [Codex-trends](https://github.com/PremoHD/Codex-trends) | Research and trend experiments. |
| [webcomponents](https://github.com/PremoHD/webcomponents) | Web components and Pages assets. |
| [aor-cycle-runner](https://github.com/PremoHD/aor-cycle-runner) | AOR cycle runner project. |
| [-ECH-CLEARINGHOUSE-](https://github.com/PremoHD/-ECH-CLEARINGHOUSE-) | Public project marker/reference. |
| [ECHverse metadata archive](https://github.com/PremoHD/-ECHverse---OMNIVERSE-METAVERSE-UNIVERSE--UPDATE-INTERNET-PROTOCOLS-METADATA-) | Protocol and metadata notes. |

## Architecture boundaries

- ECH-OS local services may create local audit records, validate local hash chains, and emit outbound telemetry envelopes.
- External depositories, clearinghouses, banks, card networks, payment processors, and recipient ledgers remain independently authoritative.
- A local hash-chain verification result does not prove an external institution received, accepted, held, or settled funds.
- Public repositories must not contain private keys, populated environment files, API tokens, personal financial records, or production credentials.

## Configuration compatibility

When consolidating projects, preserve existing `.gitignore` patterns, ignored-variable names, environment-variable names, and unknown configuration fields. Add aliases and deprecation notices instead of silently renaming or dropping configuration.

## Status

Repository names and links are a navigation index only. Listing a project does not mean it is deployed, maintained, compliant, licensed, or connected to an external institution.
