
<div align="center">

# iSaver Dashboard

### DeFi / GameFi Protocol Interface

A Web3 frontend for interacting with a custom decentralized protocol and its smart contracts.

[![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)](https://soliditylang.org/)
[![Web3](https://img.shields.io/badge/Web3-Decentralized_Finance-6366F1?style=flat-square)](https://ethereum.org/)

[![GitHub](https://img.shields.io/badge/Source_Code-GitHub-181717?style=flat-square&logo=github)](https://github.com/iSaver-io/isaver-dashboard)
[![Contracts](https://img.shields.io/badge/Smart_Contracts-On--chain-2563EB?style=flat-square&logo=ethereum)](https://github.com/orgs/iSaver-io/repositories)

</div>

---

## Overview

**iSaver Dashboard** is a frontend application developed as part of an independently built DeFi/GameFi protocol.

The project explores the integration of decentralized financial logic with a user-facing web application, connecting traditional frontend development with on-chain smart contracts.

It was developed as an end-to-end Web3 engineering project, covering both the frontend application and the underlying Solidity contract development.

### Engineering scope

- **Web3 application development** — connecting a browser-based application to blockchain functionality.
- **Smart contract integration** — building interfaces for interacting with deployed Solidity contracts.
- **Frontend architecture** — implementing the application using React and TypeScript.
- **Protocol development** — designing and implementing the underlying DeFi/GameFi smart contract logic.
- **End-to-end ownership** — working across protocol design, contracts, application development, and integration.

## Architecture

The following diagram illustrates the main architectural layers of the application.

```mermaid
flowchart TB
    U["User"]
    UI["React / TypeScript Dashboard"]
    W["Web3 Wallet / Provider"]
    RPC["Blockchain RPC"]
    SC["DeFi / GameFi Smart Contracts"]
    BC[("Blockchain State")]

    U --> UI
    UI --> W
    W --> RPC
    RPC --> SC
    SC <--> BC
    RPC --> UI
```

The dashboard acts as the user-facing application layer, while protocol functionality is implemented through smart contracts deployed on-chain.

## Technology

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript |
| Smart contracts | Solidity |
| Application type | Web3, DeFi / GameFi |
| Blockchain integration | Smart contract interaction |

## Smart contracts

The dashboard is part of a broader protocol that includes Solidity smart contracts.

The deployed contract addresses and network-specific configuration are maintained in the project's source code.

**Contract references:**

[Explore contract references in the dashboard repository](https://github.com/search?q=repo%3AiSaver-io%2Fisaver-dashboard+0x&type=code)

[Browse iSaver organization repositories](https://github.com/orgs/iSaver-io/repositories)

> Historical project. Contract availability and network support should be verified before interacting with deployed addresses. This repository is not an indication that the protocol is currently maintained or audited.

## Source code

The dashboard implementation is available in this repository:

**[iSaver Dashboard — GitHub](https://github.com/iSaver-io/isaver-dashboard)**

This repository focuses on the frontend application. The project also involved independent development of the underlying Solidity contracts.

## Development background

This project represents hands-on experience with the complete Web3 application development lifecycle:

1. Designing protocol-level functionality.
2. Developing Solidity smart contracts.
3. Building a React/TypeScript frontend.
4. Integrating blockchain interactions into the application.
5. Working with the application as an end-to-end system.

The project is presented as a historical engineering work rather than an actively maintained financial product.

---

