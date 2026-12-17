# syntax=docker/dockerfile:1
# Template image produksi (contoh: aplikasi Node.js HTTP).
# Aturan: 08_PRODUCTION_OPERATIONS.md bagian 4.2.
# Simpan file ini dengan line ending LF. CRLF membuat perintah RUN gagal di container Linux.
#
# Wajib disesuaikan sebelum dipakai:
#   - base image dan versinya (pin, jangan "latest")
#   - perintah build dan start
#   - port dan path health check
#   - aset statis atau file non-kode yang perlu ikut ke stage runtime

# Pin ke versi yang benar-benar dipakai project. Nilai ini hanya contoh.
ARG NODE_VERSION=22

# ---------- dependency produksi ----------
FROM node:${NODE_VERSION}-bookworm-slim AS prod-deps
WORKDIR /app
COPY package.json package-lock.json ./
# npm ci menolak lockfile yang tidak konsisten, dan itu memang yang diinginkan.
RUN npm ci --omit=dev

# ---------- build ----------
FROM node:${NODE_VERSION}-bookworm-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# ---------- runtime ----------
FROM node:${NODE_VERSION}-bookworm-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app

# Hanya artefak yang dibutuhkan saat runtime.
# Tidak ada compiler, devDependency, test, .git, atau .env di stage ini.
COPY --from=prod-deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY --chown=node:node package.json ./

# Jangan jalankan sebagai root.
USER node

EXPOSE 3000

# Liveness, bukan readiness: cepat dan tanpa dependency eksternal.
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/health/live').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

# Exec form agar SIGTERM sampai ke proses dan graceful shutdown bekerja.
ENTRYPOINT ["node", "dist/server.js"]
