# Mang Dang (`snakerfor`)

<p>
  <a href="https://github.com/snakerfor/snakerfor/blob/main/README.md">English</a> | <strong>简体中文</strong>
</p>

**资深后端架构师 / 全栈工程师** · **12年+ 研发与架构经验** · **中国 · 济南**

专注高可靠分布式后端架构、企业级与个人 AI Agent / MCP 工程化落地，以及 Web3 链上基础设施研发。具备 4 年+ 德国外企（**德国卡赫 Alfred Kärcher**）工业物联网云平台与微服务架构实战经验，同时拥有 **Go、Java、TypeScript、Solidity** 独立端到端交付与线上运维能力。

---

## 核心技术方向

- **分布式后端与物联网（IoT）**：Java（Spring Cloud / Gateway / Nacos）与 Go（Gin / 高并发 / `-race` 竞态检测）双栈后端；高频传感器时序采集（InfluxDB、MQTT、RocketMQ）、Redis 实时状态缓存、MySQL 大表分表与大规模固件 OTA 分批断点续传。
- **AI 工程化与 Agent 基础设施**：私有 MCP Server 解耦遗留业务系统、多厂商大模型配置与 API Key 池不可变快照治理、企业级 RAG 知识库、多模态故障诊断降级链路、本地化声纹识别与实时语音转写（STT）服务。
- **Web3 与全栈研发**：链上 NFT 订单簿与拍卖协议（Solidity / Foundry / Hardhat / UUPS 可升级代理）、Go 链上事件同步器与后端 API，以及 React / Next.js / TypeScript 全栈应用。

---

## 代表系统与项目

| 项目 | 领域 | 技术栈 | 核心亮点 |
| --- | --- | --- | --- |
| **多模型配置与 API Key 池治理服务** *(私有仓 · 脱敏开源准备中)* | AI 基础设施 / Go 后端 | Go, MySQL, React, TypeScript, AES-256-GCM | 草稿 → 真实最小调用真测 → 不可变快照发布 → 一键回滚状态机；支持 5 家大模型按 Key 独占分配与失效自动隔离；全链路 AES-256-GCM 加密、HttpOnly + CSRF 管理后台与 `go test -race` 集成测试。 |
| **链上 NFT 交易市场全栈** *(私有仓 · 整理开源准备中)* | Web3 全栈 | Go, Solidity, Hardhat, Next.js, MySQL, Redis | 基于链上订单簿的完整交易市场，包含 Solidity 资产托管/结算合约、Go 链上事件同步与查询后端及 Next.js 前端。 |
| **企业级 IoT 云平台与 AI Agent 升级** *(德国卡赫)* | 企业后端 / AI 落地 | Java, Spring Cloud, InfluxDB, RocketMQ, 私有 MCP, Dify, RAG | 6 个核心微服务 + 5 个小程序，稳定接入约 2,500 台工业设备（单设备 80+ 传感器点位）；以私有 MCP Server 封装遗留售后/ERP 接口接入 Dify Agent 工作流，并落地本地声纹识别会议纪要闭环。 |
| **[NFT 拍卖合约](https://github.com/snakerfor/nft_markplace) & [后端 API](https://github.com/snakerfor/nft_markplace_backend)** | Web3 / Go | Solidity, Foundry, UUPS, Go, Gin, Alchemy | 基于 Foundry 与 UUPS 可升级代理的 ERC-721/ERC-20 拍卖合约，配套 Gin REST 后端实现钱包 NFT 检索与拍卖统计。 |
| **[OMI 实时语音转写桥接服务](https://github.com/snakerfor/omi-costom-tts)** | 语音 / TypeScript | Node.js, TypeScript, WebSocket, Soniox | 连接 OMI 穿戴设备与 Soniox 的实时 WebSocket 语音转写服务，支持流式分段解析与音频归档。 |

### 参考架构：多模型配置治理与端云 AI 主机

```mermaid
flowchart LR
    Admin["React 管理后台<br/>(HttpOnly + CSRF)"] --> API["Go 配置与 Key 池服务<br/>(AES-256-GCM 加密)"]
    API --> Probe["真实最小调用检测<br/>与失效 Key 自动隔离"]
    API --> Snapshot["不可变快照发布<br/>与一键回滚"]
    Snapshot --> Edge["端侧 AI 主机与客户端<br/>(无登录实例生命周期)"]
    Edge --> Providers["多厂商大模型接入<br/>(DeepSeek / GLM / Qwen / Kimi / MiniMax)"]
```

---

## 技术栈

| 分类 | 技术与工具 |
| --- | --- |
| **后端开发** | Go (Gin, GORM, 并发编程, `-race`), Java (Spring Boot, Spring Cloud, Gateway, Nacos, Spring Security), Node.js, Python |
| **AI 与 Agent** | MCP (Model Context Protocol), Dify 工作流, RAG, 多模态链路, 实时语音转写 (WebSocket / Soniox), 本地声纹识别 |
| **Web3** | Solidity, Foundry, Hardhat, UUPS 可升级代理, EVM 事件索引, Ethers / Wagmi |
| **前端与客户端** | TypeScript, React, Next.js, Ant Design, 微信小程序, Android (Java) |
| **数据与基础设施** | MySQL (分表与调优), Redis, InfluxDB, SQLite, RocketMQ, MQTT, Docker, Nginx, Linux |

---

## 联系方式

- **GitHub**: [github.com/snakerfor](https://github.com/snakerfor)
- **Email**: `dangmang2024@gmail.com`
