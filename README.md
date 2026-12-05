# LoomReply Render Worker

GitHub Actions worker that renders a coded HTML/CSS/JS animation into an MP4.
Triggered by the LoomReply Laravel app via `workflow_dispatch` — the app never
executes untrusted user HTML on its own web server.

## How it works

1. LoomReply dispatches this workflow with a `job_id`, a `project_url` (the
   coded animation), duration, resolution, fps, aspect ratio, watermark flag,
   and a `webhook_url`.
2. Playwright (Chromium) loads the page and captures one screenshot per frame.
3. ffmpeg encodes the frames into `output.mp4` (with a Free-plan watermark
   when requested).
4. The MP4 is uploaded to Cloudflare R2.
5. The worker POSTs the result back to LoomReply's `/api/render-webhook`
   (`rendering` → `done` / `failed`), so the job status and download URL
   update automatically.

## Required repository secrets

Set these in **Settings → Secrets and variables → Actions** (never commit them):

| Secret | Purpose |
|---|---|
| `RENDER_WEBHOOK_SECRET` | Shared secret matching Laravel's `RENDER_WEBHOOK_SECRET`; sent as `X-Render-Secret` on every webhook call |
| `R2_ACCOUNT_ID` | Cloudflare R2 account ID |
| `R2_ACCESS_KEY_ID` | R2 S3-compatible access key ID |
| `R2_SECRET_ACCESS_KEY` | R2 S3-compatible secret access key |
| `R2_BUCKET` | R2 bucket name for render outputs |
| `R2_ENDPOINT` | `https://<R2_ACCOUNT_ID>.r2.cloudflarestorage.com` |
| `R2_PUBLIC_URL` | Public base URL for downloads (r2.dev domain or CDN) |

## Workflow inputs

`job_id`, `project_url`, `duration_seconds`, `resolution` (720p / 1080p / 4k),
`fps` (24 / 30 / 60), `aspect_ratio` (16:9 / 9:16 / 1:1 / 4:5),
`watermarked`, `webhook_url`. See `.github/workflows/render.yml`.

## Local app side

The Laravel side lives in the (private) LoomReply app:
`app/Services/RenderStudioService.php` (`dispatch()`),
`app/Http/Controllers/Api/RenderWebhookController.php`, `config/studio.php`
(`GITHUB_ACTIONS_REPO`, `GITHUB_ACTIONS_TOKEN`, `GITHUB_ACTIONS_REF`,
`RENDER_WEBHOOK_SECRET`).
