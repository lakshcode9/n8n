# n8n on Render, with a custom image

A Dockerfile and Render blueprint for running self-hosted [n8n](https://n8n.io) with the system tools its stock image leaves out. Workflows are stored in Supabase Postgres, so they survive redeploys.

I built it for media automation workflows that need `ffmpeg`, Python and `yt-dlp` on the same box as n8n.

## What's in the image

```dockerfile
FROM node:20-bookworm-slim
RUN apt-get install -y ffmpeg python3 python3-pip ca-certificates curl
RUN pip3 install yt-dlp
RUN npm install -g n8n
USER n8n            # runs unprivileged
CMD ["n8n", "start"]
```

Adding another tool is one more `RUN` line. For example, `pip3 install` some Python packages, or `apt-get install chromium` for a headless browser.

## Architecture

```
Render web service (Docker) ──── Supabase Postgres (session pooler)
   n8n + ffmpeg + python + yt-dlp        workflows, credentials, executions
        ▲
   UptimeRobot ping every 5 min (stops the free tier from idling)
```

- **Supabase instead of the container's disk.** Render containers lose local files on every deploy, so n8n's SQLite store would be wiped. External Postgres fixes that. Use the **session pooler** host to stay within Supabase's connection limits.
- **Execution pruning** is on (`EXECUTIONS_DATA_MAX_AGE=168`, one week), so the free 500 MB database doesn't fill up with run history.

## Deploy

1. **Database.** Create a Supabase project and copy the session pooler connection details from *Project Settings → Database*.
2. **Service.** Fork this repo and create a Render Blueprint from it. `render.yaml` sets up the Docker service.
   - The blueprint uses the `starter` plan. Switch it to `free` if you accept cold starts.
3. **Environment.** Set these in the Render dashboard:

   ```bash
   # Database
   DB_TYPE=postgresdb
   DB_POSTGRESDB_HOST=<region>.pooler.supabase.com
   DB_POSTGRESDB_PORT=5432
   DB_POSTGRESDB_DATABASE=postgres
   DB_POSTGRESDB_USER=postgres.<project-id>
   DB_POSTGRESDB_PASSWORD=<password>
   DB_POSTGRESDB_SSL=true

   # Public URL
   N8N_HOST=<app>.onrender.com
   N8N_EDITOR_BASE_URL=https://<app>.onrender.com
   WEBHOOK_URL=https://<app>.onrender.com/

   # Generate once with `openssl rand -base64 32`. Never change it:
   # stored credentials become unreadable.
   N8N_ENCRYPTION_KEY=<random>
   ```

4. **Keep-alive (free plan only).** Add an UptimeRobot HTTP monitor on the app URL at a 5-minute interval.

## Things to know

- **Cold starts.** On the free plan, the first request after idling takes 30–60 s.
- **Security trade-offs in `render.yaml`.**
  - `N8N_TRUSTED_PROXIES=0.0.0.0/0` trusts any proxy header. That's fine behind Render's proxy, but don't copy it to a bare server.
  - `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` lets workflow code read environment variables. Turn it on if other people build workflows on your instance.
- **SSL.** If Supabase's certificate chain fails validation, `DB_POSTGRESDB_SSL_REJECT_UNAUTHORIZED=false` works around it, at the cost of not verifying the server.

## Licence

The Dockerfile and blueprint in this repo: © 2026 Laksh Pujary, all rights reserved. Published for portfolio review.
n8n itself is under the [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md).
