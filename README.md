# Wisrovi Rodriguez — Official Portal & Python Tech Suite

## 🎯 Welcome to the Wisrovi Ecosystem

I am **William Steve Rodriguez Villamizar (Wisrovi)**, Principal Software Engineer, AI Solutions Architect, and Ph.D. Candidate. This repository hosts the official portal **[wisrovi.dev](https://wisrovi.dev)**, showcasing the **Wisrovi Suite** (34 tools & PyPI packages, 10 FastMCP AI servers), **5 VS Code extensions**, and **3 flagship platforms**: **WPipe Studio**, **NeuralForge AI (`wyoloservice`)**, and **wOS** (*Binary Universe Operating System*).

### 🔗 [Visit wisrovi.dev](https://wisrovi.dev) — Official Portal

---

## 📊 Flagship Platforms & Public Libraries

| Project / Library | Purpose | PyPI | Web |
| :--- | :--- | :---: | :--- |
| **wOS** | 100% FROM-scratch Linux OS in Rust & Python 3.15.3 (3 editions, 8 Rust crates, 10 REA apps, 15 video demos) | - | [wos.wisrovi.dev](https://wos.wisrovi.dev/) |
| **WPipe Studio** | Visual No-Code pipeline builder (Blockly/Scratch) & Python compiler | - | [wisrovi.dev/#studio](https://wisrovi.dev/#studio) |
| **NeuralForge AI (`wyoloservice`)** | Distributed Computer Vision MLOps & Forensic XAI platform | - | [neuralforge.wisrovi.dev](https://neuralforge.wisrovi.dev/) |
| **WPipe** | High-performance reactive Python pipeline orchestrator (Sync/Async) | [📦](https://pypi.org/project/wpipe/) | [wpipe.wisrovi.dev](https://wpipe.wisrovi.dev/) |
| **WSQLite** | Enterprise SQLite ORM & WAL persistence | [📦](https://pypi.org/project/wsqlite/) | [wsqlite.wisrovi.dev](https://wsqlite.wisrovi.dev/) |
| **WFabricSecurity** | Zero-Trust distributed security fabric | [📦](https://pypi.org/project/wfabricsecurity/) | [wfabricsecurity.wisrovi.dev](https://wfabricsecurity.wisrovi.dev/) |
| **WKafka** | High-throughput declarative Apache Kafka wrapper | [📦](https://pypi.org/project/wkafka/) | - |
| **WPostgreSQL** | Robust PostgreSQL client & migration toolkit | [📦](https://pypi.org/project/wpostgresql/) | [wpostgresql.wisrovi.dev](https://wpostgresql.wisrovi.dev/) |
| **WAuth** | Modern authentication & cryptographic toolkit | [📦](https://pypi.org/project/wauth/) | [wauth.wisrovi.dev](https://wauth.wisrovi.dev/) |
| **WRedis** | Ultra-fast Redis client & queue abstraction | [📦](https://pypi.org/project/wredis/) | - |
| **WMongo** | Production MongoDB client & mapper | [📦](https://pypi.org/project/wmongo/) | - |
| **WClickHouse** | Optimized ClickHouse analytical driver | [📦](https://pypi.org/project/wclickhouse/) | [wclickhouse.wisrovi.dev](https://wclickhouse.wisrovi.dev/) |
| **WMilvus** | Vector database & semantic search client | [📦](https://pypi.org/project/wmilvus/) | - |
| **WTinyDB** | Lightweight document store & Pydantic mapper | [📦](https://pypi.org/project/wtinydb/) | - |
| **WMySQL / WMariaDB / WSnowflake** | Enterprise SQL & Cloud Data Warehouse connectors | [📦](https://pypi.org/user/wisrovi/) | - |
| **ProcessAudio / AudioAugmentation** | Professional audio processing & augmentation | [📦](https://pypi.org/project/ProcessAudio/) | - |
| **WDecorators / WContainer / WIliUtils** | Decorators, dependency injection & core utilities | [📦](https://pypi.org/project/wdecorators/) | - |
| **WTicket / WMessenger (`wconnect`)** | Helpdesk management & async WebSocket messaging | [📦](https://pypi.org/project/wticket/) | [wticket.wisrovi.dev](https://wticket.wisrovi.dev/) |

---

## 🛠️ Key Technologies and Libraries

The **[wisrovi.dev](https://wisrovi.dev)** portal and the underlying ecosystem rely on the following core technologies and libraries:

- **wOS (Rust & Python 3.15.3)**: 100% FROM-scratch Linux OS featuring 8 core Rust crates (`wos-init`, `wos-hw`, `wos-cli`, `wos-tui`, `wos-pkg`, `wos-browser`, `wos-desktop`, `wos-sys` via PyO3/maturin), static `musl` Lite edition, and a Web Desktop (`:8899`) with 10 REA apps.
- **WPipe & WPipe Studio**: Reactive Python pipeline execution engine and its visual Blockly/Scratch No-Code IDE compiling to production Python and FastAPI microservices.
- **FastMCP Constellation**: Official Model Context Protocol servers (`wpipe-mcp`, `wkafka-mcp`, `wredis-mcp`, `wpostgresql-mcp`, `wsqlite-mcp`, `wmilvus-mcp`, `wclickhouse-mcp`, `wmariadb-mcp`, `wtinydb-mcp`, `wyoloservice-mcp`) enabling autonomous LLM agent workflows.
- **Persistence & Streaming Connectors**: Corporate `w*` suite (`wsqlite`, `wpostgresql`, `wmilvus`, `wredis`, `wkafka`, `wmongo`, `wclickhouse`, `wmariadb`, `wmysql`, `wsnowflake`, `wtinydb`).
- **Interactive Frontend**: Semantic HTML5, Vanilla ES6+ JavaScript, bilingual `i18nData` (`EN`/`ES`) runtime switching, FontAwesome 6, CSS Solar Orbits, and responsive Bento Grid layouts.
- **CI/CD & Hosting**: GitHub Actions (`.github/workflows/deploy.yml` with `actions/deploy-pages@v4`) deploying to GitHub Pages with custom domain `CNAME` (`wisrovi.dev`) and `.nojekyll`.

---

## 🚀 Quickstart

Install any library from the suite independently via PyPI:

```bash
pip install wpipe wsqlite wkafka wpostgresql wauth
```

Or boot **wOS** directly via Docker Compose:

```bash
git clone https://github.com/wisrovi/wOS.git && cd wOS && docker compose up -d
```

---

## 🧪 Running Tests & Validation

This repository primarily hosts the static portal (`index.html`). To validate inline JavaScript syntax and HTML structure locally inside Docker or Python/Node:

```bash
docker run --rm -v "$(pwd):/workspace" -w /workspace node:20-alpine \
  node -e "const fs=require('fs'),h=fs.readFileSync('index.html','utf8');[...h.matchAll(/<script>([\s\S]*?)<\/script>/g)].forEach((m,i)=>new Function(m[1]));console.log('JS syntax OK');"
```

## 📌 Maintenance Rule: Real & Synchronized Counts

All numeric counters displayed across `index.html` (Hero metrics, Academic Research stats, `prep_filter_all`, `preprints_toggle_btn`, Footer, and both `i18nData.en` / `i18nData.es`) **must always be updated and match the exact real count** of registered items (`preprintsList.length` and `<tr class="preprint-row">` rows, currently `53`). Never leave stale hardcoded numbers when adding or removing papers or tools. See [`AGENTS.md`](AGENTS.md).

---

## 📚 Resources

- **Official Portal**: [https://wisrovi.dev](https://wisrovi.dev)
- **wOS Portal & 15 Video Demos**: [https://wos.wisrovi.dev/#videos](https://wos.wisrovi.dev/#videos)
- **GitHub**: [https://github.com/wisrovi](https://github.com/wisrovi)
- **PyPI Profile**: [https://pypi.org/user/wisrovi/](https://pypi.org/user/wisrovi/)

---

## 📝 License

All projects and libraries in this ecosystem are released under the **MIT License** (see `LICENSE`).

**© 2024–2026 William Steve Rodriguez Villamizar (Wisrovi)**
