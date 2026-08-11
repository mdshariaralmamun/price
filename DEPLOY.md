# Deploying PriceShariar to a Contabo VPS

Target: `https://price.shariar.dev` served by Docker Compose (Next.js + Elasticsearch + Caddy with automatic HTTPS).

---

## 1. DNS

In your DNS provider (wherever `shariar.dev` is managed):

| Type | Name  | Value        | TTL  |
| ---- | ----- | ------------ | ---- |
| A    | price | `<VPS IPv4>` | 300  |

Wait until it resolves from your machine:

```bash
nslookup price.shariar.dev
```

Caddy can only issue the TLS certificate **after** DNS points at the VPS.

## 2. Install Docker on the VPS (Ubuntu)

SSH in as root (or a sudo user), then:

```bash
apt update && apt upgrade -y
apt install -y ca-certificates curl git

# Official Docker repo + engine + compose plugin
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  > /etc/apt/sources.list.d/docker.list
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

docker run hello-world   # sanity check
```

Open the firewall (if you use ufw):

```bash
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
```

> Elasticsearch is bound to `127.0.0.1:9200` only and the app talks to it over
> the internal compose network — nothing else needs opening.

## 3. Get the code onto the VPS

Either git:

```bash
git clone <your-repo-url> /opt/priceshariar
cd /opt/priceshariar
```

or scp from your machine:

```bash
scp -r ./price-shariar root@<VPS-IP>:/opt/priceshariar
```

## 4. Configure environment (optional)

```bash
cp .env.example .env
# defaults are already correct for production — edit only if rebranding
```

## 5. Build & start

```bash
docker compose up -d --build
docker compose ps        # wait until elasticsearch shows (healthy)
```

First build takes a few minutes. Caddy will fetch the Let's Encrypt
certificate for `price.shariar.dev` automatically once DNS resolves —
watch it happen with `docker compose logs -f caddy`.

## 6. Seed Elasticsearch

The seed script and sample data are copied into the production image, so the
simplest path is running it inside the `web` container:

```bash
docker compose exec web node scripts/seed-elasticsearch.mjs --recreate
```

Expected output: `✔ Indexed 24 products into "products" — search is live.`

<details>
<summary>Alternative: run it from the VPS host (needs Node on the host)</summary>

ES is also published to the host's loopback interface, so this works too:

```bash
node scripts/seed-elasticsearch.mjs --recreate   # uses ELASTICSEARCH_URL=http://localhost:9200
```

</details>

Re-run the same command whenever you change `data/products.json`.

> **Note:** the site works even before seeding — search silently falls back to
> the bundled data and shows an “offline mode” badge. Seeding just turns on
> the real Elasticsearch index.

## 7. Verify

```bash
curl -I https://price.shariar.dev            # 200 + security headers from Caddy
curl -s https://price.shariar.dev/robots.txt
curl -s https://price.shariar.dev/sitemap.xml | head
curl -s http://127.0.0.1:9200/products/_count   # {"count":24,...}
```

Then browse the site and try a search — the badge on `/search` should read
“Live Elasticsearch index”.

## 8. Plug in real affiliate IDs (when you get network access)

1. Edit `config/affiliates.ts` — replace every `YOUR-…-ID` placeholder and
   adjust `param` / `subIdParam` to the network's parameter names.
2. If a network gives you a redirect template instead of plain query params,
   adapt `buildOfferUrl()` in `lib/affiliate.ts` (single function, used by
   every “Visit Store” button).
3. Redeploy:

   ```bash
   docker compose up -d --build web
   ```

## 9. Automatic deployments (CI/CD)

`.github/workflows/deploy.yml` redeploys the site on every push to `main`:
GitHub SSHs into the VPS, runs `git pull`, rebuilds, re-seeds Elasticsearch
and prunes old images. One-time setup:

1. Push this project to a GitHub repo (`main` branch).
2. On the VPS, make sure `git pull` works non-interactively — for a private
   repo, create a deploy key and clone via SSH:

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/deploy-key -N ""
   cat ~/.ssh/deploy-key.pub   # GitHub repo → Settings → Deploy keys → Add
   echo -e "Host github.com\n  IdentityFile ~/.ssh/deploy-key" >> ~/.ssh/config
   ```

3. On your local machine, create the key the Action will use to reach the VPS:

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/gh-actions-deploy -N ""
   ssh-copy-id -i ~/.ssh/gh-actions-deploy root@<VPS-IP>
   ```

4. GitHub repo → Settings → Secrets and variables → Actions, add:
   - `VPS_HOST` — the VPS IP address
   - `VPS_USER` — `root` (or your sudo user)
   - `VPS_SSH_KEY` — contents of `~/.ssh/gh-actions-deploy` (the private key)

From then on: `git push` to `main` = live site updated in ~2–3 minutes.
Watch runs under the repo's **Actions** tab.

## Day-to-day operations

```bash
docker compose logs -f web          # app logs
docker compose logs -f caddy        # TLS / proxy logs
docker compose restart web          # restart just the app
git pull && docker compose up -d --build   # deploy an update manually (pushes to main do this automatically)
```

- ES data persists in the `esdata` volume; Caddy certs in `caddy_data` —
  both survive `down` / `up` cycles.
- Elasticsearch is capped at 512 MB heap (`ES_JAVA_OPTS`), comfortable on a
  2 GB VPS.
