# Multi-Platform Short-Video Auto-Upload Pipeline (n8n + Caddy + Docker)

Automated, self-hosted distribution pipeline for bilingual vertical short-form videos (`9:16`, `EN` / `ID`) publishing to **YouTube Shorts**, **Instagram Reels**, and **TikTok** from a single **Google Drive + Google Sheets** queue.

![n8n Master Workflow Overview](docs/01-workflow-published.png)

## Architecture

```mermaid
flowchart LR
    GDrive[("Google Drive\n(Videos & Thumbnails)")] --> n8n["n8n (Docker)"]
    GSheets[("Google Sheets\nqueue + tokens")] <--> n8n
    Cron["Host Cron\n(>2h *.mp4 / *.jpg cleanup)"] -.-> MediaVol["/opt/n8n/videos"]
    n8n -->|"Temp write /files/*"| MediaVol
    MediaVol -.->|":ro bind mount"| Caddy["Caddy 2\nAuto-HTTPS (Let's Encrypt)"]
    n8n -->|"Binary upload\nOAuth2"| YT["YouTube Shorts\nData API v3"]
    Caddy -->|"HTTPS /media/*.mp4 + cover_url"| IG["Instagram Reels\nMeta Graph API v21.0"]
    Caddy -->|"PULL_FROM_URL\n(Verified prefix)"| TT["TikTok API v2\nInbox / Draft"]
```

## Key Engineering Highlights
- **Automated TLS & Reverse Proxy:** Caddy 2 terminates Let's Encrypt HTTPS automatically, handles WebSocket upgrades for the n8n editor, and exposes a read-only `/media/*` static route (without directory listing) so Meta & TikTok can fetch `.mp4` / `.jpg` assets directly without HTML redirect issues.
- **Per-Platform Idempotent Queue:** Google Sheets `queue` tab tracks `YT_Status`, `IG_Status`, and `TT_Status` independently (`PENDING` → `UPLOADED` / `DONE`). If one platform fails or is retried, already-published platforms are never duplicated.
- **Zero Hardcoded Secrets & OAuth2 Token Rotation:** API tokens live in a restricted Google Sheet `tokens` tab (never inside the public `/media/` folder). The TikTok branch automatically refreshes the 24-hour `access_token` from the 1-year `refresh_token` and persists rotated tokens back to the sheet.
- **Instagram Custom Cover Support:** The workflow JSON (`30` nodes) conditionally downloads and serves `Thumb_ID` as `cover_url` for Instagram Reels.
- **Defense-in-Depth Disk Hygiene:** Scoped n8n file access (`N8N_RESTRICT_FILE_ACCESS_TO=/files`) combined with a host-side cron job that safely prunes temporary media older than 2 hours while preserving domain verification `.txt` files—without enabling container shell execution.

## Verified Proof Gallery
| Live Execution (Idempotent Skip + Multi-Platform) | TikTok Domain Verification |
| :---: | :---: |
| ![Execution Green](docs/02-workflow-execution-green.png) | ![TikTok Verified](docs/03-tiktok-domain-verified.jpg) |

| TikTok API v2 Response (`code: ok`) | Instagram Reel Published Live |
| :---: | :---: |
| ![TikTok API OK](docs/04-tiktok-api-ok.jpg) | ![IG Reel Live](docs/05-instagram-reel-live.jpg) |

| YouTube Studio Automated Upload |
| :---: |
| ![YouTube Studio Proof](docs/06-youtube-studio-proof.jpg) |

## Repository Structure
- `tabootoon_master_workflow.json` — Exported 30-node n8n workflow (credentials & domain sanitized; ready to import).
- `docker-compose.example.yml` — Docker Compose template for Caddy 2 + n8n.
- `Caddyfile.example` — Minimal Caddy reverse-proxy + read-only `/media/*` config.
- `docs/` — Clean, secret-free screenshots of the published workflow and live platform runs.

## Quick Setup
1. Copy `docker-compose.example.yml` → `docker-compose.yml` and `Caddyfile.example` → `Caddyfile`, then replace `<your-domain>` with your HTTPS domain.
2. Start the stack:
   ```bash
   docker compose up -d
   ```
3. Add a host-side cleanup cron (`crontab -e`):
   ```cron
   0 * * * * find /opt/n8n/videos -maxdepth 1 \( -name '*.mp4' -o -name '*.jpg' \) -mmin +120 -delete
   ```
4. Import `tabootoon_master_workflow.json` in n8n (**⋯ → Import from File**), replace `<your-domain>` in the `IG Create Container` and `TikTok Inbox Upload` nodes, and bind your Google Sheets (`queue` & `tokens`), Google Drive folder, and YouTube OAuth2 credentials.
5. Test once with **Manual Trigger**, then activate the daily Schedule Trigger and click **Publish**.

## Platform Notes
- **YouTube Shorts:** Binary upload via n8n's YouTube node (`#Shorts` + `9:16`). Unverified Google Cloud API projects may lock uploads to `private` until verified.
- **Instagram Reels:** Uses `graph.facebook.com/v21.0/{ig_account_id}/media` (`EAA...` System User token, never expires) with optional `cover_url` and a 50s processing wait before `media_publish`.
- **TikTok:** Uses Content Posting API **Inbox/Draft** (`PULL_FROM_URL` via verified `/media/` URL prefix) so unaudited apps can push drafts directly to a public creator account without forcing the account private.
