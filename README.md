# GTTD Rank Check Node

Service for POI rank checks through BrowserOS and a country-selectable local relay. It runs on a Windows desktop or VPS.

## Local / Direct Clone

```powershell
npm install
Copy-Item .\config.example.json .\config.json
# Skip the next line if .env already exists.
Copy-Item .\.env.example .\.env
notepad .\config.json
notepad .\.env
npm run dev
```

Set a unique `apiToken` of at least 32 bytes in `config.json`. For a direct clone, you can also set `logging.directory` to `logs`. The local `config.json` and `.env` files are ignored by Git.

For a production-style start that compiles first:

```powershell
npm run prod
```

## Production VPS Install

Open PowerShell as Administrator, then run:

```powershell
.\scripts\install.ps1
notepad C:\ProgramData\Findrhost\RankCheckNode\config.json
notepad C:\ProgramData\Findrhost\RankCheckNode\.env
.\scripts\register-startup.ps1 -BrowserUser "<restricted-browser-user>"
```

Configuration lookup order is `RANK_NODE_CONFIG`, `C:\ProgramData\Findrhost\RankCheckNode\config.json`, then the project-local `config.json`. ProgramData remains preferred when both production and local files exist.

See [docs/RUNBOOK.md](docs/RUNBOOK.md) for the Windows VPS setup, BrowserOS account, tunnel configuration, diagnostics, and acceptance evidence checklist.

## API

- `GET /health`
- `GET /ready`
- `GET /countries`
- `GET /proxy?country=US`
- `GET|POST /browser`

All endpoints except `/health` require `Authorization: Bearer <apiToken>`.

`/countries` includes valid allocated Webshare countries and the verified direct egress country. Calling `/proxy?country=XX` first tries an exact Webshare allocation and verifies both Node and BrowserOS egress. If Webshare activation is unavailable, the relay switches to a direct connection and verifies the public IP and country independently through Node and BrowserOS. A direct result is accepted only when both observed countries match `XX`; otherwise the check fails before browser ranking work starts. BrowserOS still connects through the localhost relay. The response reports `connectionMode` and, for direct fallback, `fallbackReason`. Webshare rotation tries up to three verified records. The numeric `sessionId` is a local activation identifier; it is not appended to the Webshare username.

For a local desktop check, start BrowserOS MCP and the rank node, then configure the local backend with the node's `http://127.0.0.1:8787` gateway and API token. Choose a Based country for the POI rows and a Target country shown by `/countries`. A direct fallback can only run for the desktop's verified public country. If `ipapi.co` rate limits or challenges the egress query, the node uses `ipinfo.io` as a secondary country/IP source. Keep local tokens and Webshare credentials outside Git.
