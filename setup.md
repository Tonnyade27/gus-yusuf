# Panduan Setup Project (Belum Ada Docker)

Panduan ini untuk project yang **sudah ada di Gitea** tapi belum punya Docker. Setelah ikuti panduan ini, setiap `git push` dari WSL akan otomatis build & deploy di Pi.

**Domain homelab:** `dev-yusufchuldori.my.id`  
**Gitea:** `https://git.dev-yusufchuldori.my.id`  
**Woodpecker:** `https://ci.dev-yusufchuldori.my.id`

---

## Ringkasan alur

```
1. Tambah Dockerfile + docker-compose.yml + .woodpecker.yml di project WSL
2. git push → Gitea
3. Woodpecker build & deploy container di Pi
4. Setup Proxy Host di NPM (sekali per app)
5. Akses https://nama-app.dev-yusufchuldori.my.id
```

---

## Langkah 0 — Tentukan nama & port

Sebelum coding Docker, tentukan:

| Item | Contoh | Aturan |
|------|--------|--------|
| **Nama app** | `profile` | huruf kecil, tanpa spasi |
| **Nama container** | `profile` | sama dengan nama app, unik di Pi |
| **Port internal** | `3010` | mulai dari 3010, naik per app |
| **domain** | `dev-yusufchuldori.my.id` | bebas, catat di PORT_REGISTRY |

Cek port yang sudah dipakai di Pi: `~/homelab/apps/PORT_REGISTRY.md`

---

## Langkah 1 — File wajib di root project

Struktur project setelah setup:

```
gus-yusuf/                    ← root repo (di WSL)
├── src/                   ← source code Anda (sudah ada)
├── package.json           ← atau requirements.txt, dll
├── Dockerfile             ← BARU
├── docker-compose.yml     ← BARU
├── .woodpecker.yml        ← BARU
├── .dockerignore          ← BARU (disarankan)
└── .gitignore
```

---

## Langkah 2 — Pilih template sesuai stack

### Opsi A: Node.js / Express / Nest / Next (standalone)

#### `Dockerfile`

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
# Kalau tidak ada folder dist, ganti: COPY . .
EXPOSE 3010
ENV PORT=3010
CMD ["node", "dist/main.js"]
```

> **Sesuaikan** `CMD` dan path build (`dist/main.js`, `server.js`, dll) dengan project Anda.

#### `docker-compose.yml`

Ganti `my-api` dan `3010` sesuai Langkah 0.

```yaml
services:
  profile:
    build: .
    container_name: profile
    restart: unless-stopped
    networks:
      - homelab_net
    environment:
      NODE_ENV: production
      PORT: 3010
    expose:
      - "3010"

networks:
  homelab_net:
    external: true
    name: homelab_homelab_net
```

---

### Opsi B: Node.js sederhana (tanpa build step)

#### `Dockerfile`

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 3010
ENV PORT=3010
CMD ["node", "index.js"]
```

`docker-compose.yml` — sama seperti Opsi A.

---

### Opsi C: Python (FastAPI / Flask)

#### `Dockerfile`

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 3010
ENV PORT=3010
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "3010"]
```

> Flask: `CMD ["gunicorn", "-b", "0.0.0.0:3010", "app:app"]`

#### `requirements.txt` (contoh FastAPI)

```
fastapi
uvicorn[standard]
```

`docker-compose.yml` — sama struktur, ganti port & container name.

---

### Opsi D: Static site (HTML / React build / Vite build)

Build di Dockerfile, serve pakai nginx.

#### `Dockerfile`

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

#### `nginx.conf`

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

#### `docker-compose.yml`

```yaml
services:
  my-frontend:
    build: .
    container_name: my-frontend
    restart: unless-stopped
    networks:
      - homelab_net
    expose:
      - "80"

networks:
  homelab_net:
    external: true
    name: homelab_homelab_net
```

> NPM Forward Port = **80** (bukan 3010) untuk static nginx.

---

## Langkah 3 — `.woodpecker.yml` (CI/CD)

Letakkan di **root repo**. Ganti tidak perlu jika `docker-compose.yml` ada di root.

```yaml
when:
  event: [push, manual]
  branch: [main]

steps:
  build:
    image: docker:24-cli
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    commands:
      - docker compose build

  deploy:
    image: docker:24-cli
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    commands:
      - docker compose up -d --remove-orphans
    when:
      branch: main
      event: push
```

---

## Langkah 4 — `.dockerignore`

Agar build cepat & image kecil:

```dockerignore
node_modules
npm-debug.log
.git
.env
.env.*
dist
__pycache__
*.pyc
.venv
README.md
.vscode
.idea
```

---

## Langkah 5 — Environment variables & secret

**Jangan commit** file `.env` ke git.

### Di `docker-compose.yml` tambahkan:

```yaml
    env_file:
      - .env
```

### Di Woodpecker (untuk secret production):

1. Buka `https://ci.dev-yusufchuldori.my.id`
2. Pilih repository → **Settings → Secrets**
3. Tambah secret (mis. `DATABASE_URL`, `API_KEY`)

### Pakai secret di pipeline:

```yaml
steps:
  deploy:
    image: docker:24-cli
    environment:
      DATABASE_URL:
        from_secret: DATABASE_URL
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    commands:
      - docker compose up -d --remove-orphans
```

Atau buat file `.env` manual di Pi (kurang ideal untuk CI).

---

## Langkah 6 — Push dari WSL

```bash
cd ~/gus-yusuf

# Pastikan remote sudah ke Gitea
git remote -v
# origin  ssh://git@git.dev-yusufchuldori.my.id:2222/team-gusyusuf/gusyusuf-profile.git

git add Dockerfile docker-compose.yml .woodpecker.yml .dockerignore
git commit -m "add docker and ci/cd pipeline"
git push origin main
```

---

## Langkah 7 — Aktifkan repo di Woodpecker

Hanya perlu **sekali** per repository:

1. Buka `https://ci.dev-yusufchuldori.my.id`
2. **Repositories** → cari `team-gusyusuf/gusyusuf-profile`
3. Klik **Activate** (atau toggle enable)
4. Pipeline otomatis jalan setelah push

Cek log — status hijau = container sudah running di Pi.

Verifikasi di Pi:

```bash
ssh pi
docker ps | grep profile
docker logs profile
```

---

## Langkah 8 — Publish ke internet (NPM)

Sekali per app. Buka `http://10.19.53.24:81` → **Hosts → Proxy Hosts → Add**:

| Field | Isi |
|-------|-----|
| Domain Names | `dev-yusufchuldori.my.id` |
| Scheme | `http` |
| Forward Hostname | `profile` ← **nama container** |
| Forward Port | `3010` ← port di `expose` |
| Websockets Support | ON (kalau pakai WebSocket/Socket.io) |
| Block Common Exploits | ON |

Tab **SSL** → biarkan **HTTP Only** (Cloudflare handle HTTPS).

Test: **https://dev-yusufchuldori.my.id**

> Wildcard tunnel `*.dev-yusufchuldori.my.id` sudah ada — tidak perlu tambah route Cloudflare per subdomain.

---

## Langkah 9 — Catat di PORT_REGISTRY

Di Pi, edit `~/homelab/apps/PORT_REGISTRY.md`:

```markdown
| profile | dev-yusufchuldori.my.id | profile | 3010 | 2026-06-19 |
```

---

## Checklist lengkap

```
Persiapan
  [ ] Nama app, container, port, subdomain sudah ditentukan
  [ ] Port belum bentrok dengan app lain

File di project (WSL)
  [ ] Dockerfile
  [ ] docker-compose.yml (network: homelab_homelab_net)
  [ ] .woodpecker.yml
  [ ] .dockerignore
  [ ] .env ada di .gitignore

Gitea & Woodpecker
  [ ] git push origin main berhasil
  [ ] Repo diaktifkan di Woodpecker
  [ ] Pipeline status success (hijau)
  [ ] docker ps menampilkan container app

Publish
  [ ] Proxy Host ditambah di NPM
  [ ] https://subdomain.dev-yusufchuldori.my.id bisa diakses
  [ ] PORT_REGISTRY.md diupdate
```

---

## Troubleshooting

| Gejala | Penyebab | Solusi |
|--------|----------|--------|
| Pipeline tidak jalan | Repo belum di-activate | Woodpecker → Activate repo |
| `network homelab_net not found` | Network salah nama | Pakai `homelab_homelab_net` di compose |
| Build gagal `npm ci` | package-lock tidak ada | Jalankan `npm install` di WSL, commit lock file |
| 502 di browser | Container mati / NPM salah | `docker ps`, cek forward hostname & port di NPM |
| 502 setelah deploy | Container name beda dengan NPM | Samakan nama container & NPM forward hostname |
| Port already in use | Port bentrok | Ganti port di compose + NPM |
| Push ditolak SSH | Key belum di Gitea | Tambah `~/.ssh/id_ed25519.pub` di Gitea settings |

### Debug di Pi

```bash
docker ps -a
docker logs profile --tail 50
docker compose logs -f    # dari folder jika clone manual
```

---

## Contoh: project minimal Node.js dari nol

Kalau mau test cepat sebelum project asli:

**`index.js`**

```javascript
const http = require('http');
const port = process.env.PORT || 3010;
http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ ok: true, app: 'profile' }));
}).listen(port, () => console.log(`listening on ${port}`));
```

**`package.json`**

```json
{
  "name": "profile",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": { "start": "node index.js" }
}
```

Lalu tambah Dockerfile (Opsi B), docker-compose.yml, .woodpecker.yml → push.

---

## Workflow harian setelah setup

```bash
# Di WSL
cd ~/gus-yusuf
# ... edit code ...
git add .
git commit -m "fix: perbaiki endpoint login"
git push origin main
# Woodpecker otomatis rebuild & redeploy
```

Tidak perlu SSH ke Pi manual kecuali debugging.

---

## Referensi

| Dokumen | Isi |
|---------|-----|
| `homelab/docs/PUSH-DARI-WSL.md` | Setup Gitea, SSH, Woodpecker dari awal |
| `homelab/apps/_template/` | Template docker-compose & woodpecker |
| `homelab/apps/PORT_REGISTRY.md` | Daftar port & subdomain |
