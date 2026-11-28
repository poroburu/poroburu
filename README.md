# Poroburu

Software Engineering student at York University (B.Eng., expected Spring 2027), Toronto. I build backend and systems software in C#/.NET, Java, Rust, C++ and F# on Linux, backed by production operations and five semesters teaching technical labs.

Open to full-time software engineering roles after graduation — backend first, systems and infrastructure second — in Toronto/GTA or remote from Ontario.

## Now

**[porotoss](https://github.com/PoroBotHQ)** (PoroBotHQ) — a real-time StarCraft II AI bot on the [AI Arena](https://aiarena.net/) ladder. A thin C# client feeds each frame to typed F# policies, profiled against the ladder's 40 ms per-frame limit. Every test match runs headless as a Kubernetes (K3s) job on a multi-node Proxmox cluster I built, and Argo Workflows grades each pull request against the deployed bot. Built with AI coding agents under explicit review and merge rules. Source is private (walkthrough on request); public code is below.

## Public projects

**[kparser2](https://github.com/poroburu/kparser2)** — MMO analytics application: C++ packet capture streamed over ZeroMQ to F# decoders and a .NET 8 CLI and WPF client, with replayable session fixtures for regression checks without a running game client.

**[ic-cosmos](https://github.com/poroburu/ic-cosmos)** — Selected for a DFINITY developer grant, 2025. Rust port of the ic-solana RPC canister (Internet Computer) to Cosmos SDK / Tendermint; threshold ECDSA to sign and send Cosmos Hub transactions. Beta.

**[openKMS](https://github.com/openKMSio/openkms)** — YubiHSM2-backed transaction signer for on-chain agents (Cosmos, Solana) with a deny-by-default policy engine, built at the Colosseum Solana hackathon. Prototype.

## Operations and teaching

**Validator operator, 2022–2025 (Poroburu / Neta DAO).** Production Cosmos validators: Akash, Jackal, Juno, AtomOne; Passage and Nomic directly. Signing keys kept off-host with TMKMS + YubiHSM2; multi-ISP WAN and UPS; on-call with validator communities and core teams.

**Teaching assistant, York University, 2017–2019.** Five semesters of MATLAB and Java labs.
