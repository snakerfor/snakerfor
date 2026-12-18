# Mang Dang (`snakerfor`)

<p>
  <strong>English</strong> | <a href="https://github.com/snakerfor/snakerfor/blob/main/README.zh-CN.md">简体中文</a>
</p>

**Senior Backend Architect & Full-Stack Engineer** · **12+ Years Experience** · **Jinan, China**

I design and build high-reliability distributed backend systems, production AI Agent / MCP platforms, and Web3 on-chain infrastructure. My background combines 4+ years of enterprise IoT & microservice architecture at **Alfred Kärcher** with hands-on independent engineering across **Go, Java, TypeScript, and Solidity**.

---

## Core Focus

- **Distributed Backend & IoT**: Java (Spring Cloud / Gateway / Nacos) & Go (Gin / concurrency / race-tested services), high-throughput telemetry (InfluxDB, MQTT, RocketMQ), Redis caching, MySQL sharding, and resilient OTA delivery.
- **AI Engineering & Agent Infrastructure**: Private MCP Servers, Multi-LLM API Key Pool & immutable config release governance, RAG pipelines, multimodal fault-diagnosis workflows, and real-time STT voice bridges.
- **Web3 & Full-Stack Systems**: On-chain NFT order book & auction protocols (Solidity / Foundry / Hardhat / UUPS), Go blockchain event indexers & APIs, and React / Next.js / TypeScript applications.

---

## Featured Systems & Projects

| Project | Domain | Stack | Highlights |
| --- | --- | --- | --- |
| **Multi-LLM Config & API Key Pool Service** *(Private -> Preparing OSS)* | AI Infra / Go Backend | Go, MySQL, React, TypeScript, AES-256-GCM | Draft → live minimal health check → immutable snapshot release → one-click rollback; per-key allocation & faulty-key isolation across 5 LLM providers; HttpOnly + CSRF admin console & `go test -race` suite. |
| **On-Chain NFT Marketplace Full-Stack** *(Private -> Preparing OSS)* | Web3 Full-Stack | Go, Solidity, Hardhat, Next.js, MySQL, Redis | End-to-end on-chain order book with Solidity custody/settlement contracts, Go event syncer & API backend, and Next.js frontend. |
| **Enterprise IoT Cloud & AI Agent Platform** *(Alfred Kärcher)* | Enterprise Backend / AI | Java, Spring Cloud, InfluxDB, RocketMQ, Private MCP, Dify, RAG | 6 microservices & 5 mini-programs managing ~2,500 connected industrial machines (80+ telemetry points/device); private MCP Server decoupling legacy ERP/after-sales APIs from Dify Agent workflows. |
| **[NFT Marketplace Contracts](https://github.com/snakerfor/nft_markplace) & [Backend API](https://github.com/snakerfor/nft_markplace_backend)** | Web3 / Go | Solidity, Foundry, UUPS, Go, Gin, Alchemy | Upgradeable ERC-721/ERC-20 auction smart contracts with Foundry verification scripts, paired with a Gin REST backend for wallet NFT indexing and auction analytics. |
| **[OMI Real-Time STT Bridge](https://github.com/snakerfor/omi-costom-tts)** | Voice / TypeScript | Node.js, TypeScript, WebSocket, Soniox | Real-time WebSocket audio bridge connecting OMI wearables to Soniox live transcription with streaming segment parsing and audio archival. |

### Reference Architecture: Multi-LLM Config Governance & Edge AI Host

```mermaid
flowchart LR
    Admin["React Admin Console<br/>(HttpOnly + CSRF)"] --> API["Go Config & Key Pool API<br/>(AES-256-GCM Secrets)"]
    API --> Probe["Live Minimal Health Probe<br/>& Faulty-Key Isolation"]
    API --> Snapshot["Immutable Snapshot Release<br/>& One-Click Rollback"]
    Snapshot --> Edge["Edge AI Hosts & Clients<br/>(Zero-Login Instance Lifecycle)"]
    Edge --> Providers["Multi-LLM Providers<br/>(DeepSeek / GLM / Qwen / Kimi / MiniMax)"]
```

---

## Technical Stack

| Category | Technologies |
| --- | --- |
| **Backend** | Go (Gin, GORM, Concurrency, `-race`), Java (Spring Boot, Spring Cloud, Gateway, Nacos, Spring Security), Node.js, Python |
| **AI & Agent** | MCP (Model Context Protocol), Dify Workflows, RAG, Multimodal Pipelines, Real-Time STT (WebSocket / Soniox), Local Voiceprint Recognition |
| **Web3** | Solidity, Foundry, Hardhat, UUPS Upgradeable Proxies, EVM Event Indexing, Ethers / Wagmi |
| **Frontend & Mobile** | TypeScript, React, Next.js, Ant Design, WeChat Mini Programs, Android (Java) |
| **Data & Infra** | MySQL (Sharding & Tuning), Redis, InfluxDB, SQLite, RocketMQ, MQTT, Docker, Nginx, Linux |

---

## Contact

- **GitHub**: [github.com/snakerfor](https://github.com/snakerfor)
- **Email**: `dangmang2024@gmail.com`
