# Kawan Mengaji — Landing page

Landing page statis untuk [kawanmengaji.com](https://kawanmengaji.com). Aplikasinya sendiri ada di [app.kawanmengaji.com](https://app.kawanmengaji.com).

> Kode Web App (React) lama dipindah ke branch `web-app`.

## Struktur

- `site/` — semua file yang disajikan (`index.html`, `404.html`, `og.png`, `logo.png`, `favicon.svg`, `robots.txt`, `sitemap.xml`, `llms.txt`)
- `nginx.conf` — 404 asli untuk alamat yang tidak ada, `/web` dialihkan ke app
- `Dockerfile` — image nginx berisi folder `site/`
- `.github/workflows/docker-publish.yml` — build & push image ke GHCR setiap push ke `main`

## Lihat secara lokal

```
docker build -t kawan-mengaji-landing .
docker run --rm -p 8080:80 kawan-mengaji-landing
```

Lalu buka http://localhost:8080. Atau buka `site/index.html` langsung di browser.

## Deploy

Push ke `main` → GitHub Actions membangun `ghcr.io/agusabdulrahman/kawan-mengaji:latest`. Di server:

```
docker compose pull && docker compose up -d
```

## Saat mengubah konten

Perbarui `<lastmod>` di `site/sitemap.xml`, dan `site/llms.txt` bila fitur berubah.
