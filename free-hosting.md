# Free Hosting for OpenClaw & Bots

## FPS.MS

**Free Tier Limits:**
- Discord bot hosting: Free forever
- Telegram bot hosting: Free forever
- 25% CPU, 128MB RAM, 250MB storage
- No credit card required

**How to Set Up:**
1. Go to [fps.ms](https://fps.ms)
2. Connect GitHub or upload code
3. Select language (Python, Node.js, etc.)
4. Deploy instantly

**Alternatives:** Wispbyte, DiscordBotHost

---

## Wispbyte

**Free Tier Limits:**
- Free Discord bot hosting forever
- No renewals needed
- 24/7 uptime

**How to Set Up:**
1. Sign up at [wispbyte.com](https://wispbyte.com)
2. Connect GitHub repo
3. Deploy your bot

**Alternatives:** FPS.MS, Discordia

---

## Render (Web Services)

**Free Tier Limits:**
- 750 hours/month for web services
- Sleeps after 15 min inactivity
- Limited to 1 service on free tier

**How to Set Up:**
1. Sign up at [render.com](https://render.com)
2. Connect GitHub repository
3. Create web service (select free tier)
4. Deploy

**Alternatives:** Fly.io, Railway

---

## Fly.io

**Free Tier Limits:**
- 3 shared VMs, 160GB bandwidth
- 1GB persistent volume
- Good for small bots

**How to Set Up:**
1. Install flyctl: `brew install flyctl`
2. `fly auth login`
3. `fly launch` in project dir
4. `fly deploy`

**Alternatives:** Render, Railway

---

## Railway

**Free Tier Limits:**
- $5 credit/month on free plan
- 500 hours execution time
- Sleeps after inactivity

**How to Set Up:**
1. Sign up at [railway.app](https://railway.app)
2. Connect GitHub
3. Deploy from repo

**Alternatives:** Render, Fly.io

---

## Glitch

**Free Tier Limits:**
- 1000 hours/month
- Sleeps after 5 min inactivity
- Good for prototypes

**How to Set Up:**
1. Go to [glitch.com](https://glitch.com)
2. Create new project
3. Paste code
4. Auto-deploys on edit

**Alternatives:** Replit, CodeSandbox

---

## Replit (Free for Personal)

**Free Tier Limits:**
- 500MB storage
- Community templates available
- Good for quick bots

**How to Set Up:**
1. Go to [replit.com](https://replit.com)
2. Create new repl
3. Deploy as web service

**Alternatives:** Glitch, CodeSandbox

---

## Oracle Cloud (Always Free)

**Free Tier Limits:**
- 2 VMs with 1GB RAM each
- Unlimited usage (for life)
- Requires credit card (free tier)

**How to Set Up:**
1. Sign up at [oracle.com/cloud/free](https://www.oracle.com/cloud/free/)
2. Create Always Free compute instance
3. Set up SSH and deploy

**Alternatives:** AWS EC2 (free tier), Google Cloud (free tier)

---

## Raspberry Pi / Home Server (Self-Hosted)

**Free Tier Limits:**
- Unlimited (your hardware)
- 24/7 running

**How to Set Up:**
1. Install Raspberry Pi OS or Ubuntu
2. Set up Docker: `curl -sSL get.docker.com | sh`
3. Deploy with docker-compose

**Alternatives:** Synology NAS, old laptop

---

## Recommendations by Use Case

| Use Case | Recommended |
|----------|-------------|
| Discord Bot | FPS.MS, Wispbyte |
| Telegram Bot | FPS.MS, Railway |
| Web App | Render, Fly.io |
| Prototype | Glitch, Replit |
| Production | Railway (paid), Fly.io |
