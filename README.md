<img src="./assets/profile-banner.svg" alt="Tazio Petersen — backend development, cybersecurity and cloud" width="100%">

I’m a software development student at **WeThinkCode_** in Cape Town. I build backend services and security tools. Two questions behind my recent projects: how do you spot an unexpected process on Linux, and how do you check that a wallet signed the transfer its owner approved?

## Tech stack

| Area | Technologies |
| :--- | :--- |
| Languages | Python · Java · TypeScript · SQL |
| Backend & data | FastAPI · Node.js · PostgreSQL · SQLAlchemy |
| Systems & tooling | Linux · eBPF · Docker Compose · Git |
| Testing & CI | pytest · Vitest · GitHub Actions |

## Selected projects

### [Lineage](https://github.com/Tazio0/lineage)

A Linux security tool that flags unusual parent–child process relationships, such as a web server starting a shell. An eBPF probe records process launches; a Python module classifies them and can be tested without kernel access.

### [SolGuard](https://github.com/layhadarries/Dev3Proj/tree/main)

A team project for verifying SOL transfers on Solana Devnet. My part is [server-side verification](https://github.com/layhadarries/Dev3Proj/blob/main/docs/SECURITY_API.md): checking the signed transaction against the approved transfer and tracking its outcome when the network response is unclear.

### [Nulltrace](https://github.com/Tazio0/nulltrace)

A threat intelligence dashboard with a focus on South Africa. The React prototype uses demo data to show how an analyst reviews indicators on a map. The Python backend includes feed ingestors, SQLAlchemy models and pytest tests.
