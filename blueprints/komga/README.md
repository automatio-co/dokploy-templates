# Komga

Runs [Komga](https://komga.org) — a media server for comics and mangas. It
indexes your CBZ, CBR, EPUB and PDF files and serves them through a fast web
reader, OPDS feeds for reader apps, and smart collections. The template
deploys the official `gotson/komga` image and exposes the web UI on your
Dokploy domain (the app listens on port 25600 internally).

## First run

1. The first start makes the owner's account before the site is reachable.
   Sign in with `KOMGA_ADMIN_EMAIL` and the generated `KOMGA_ADMIN_PASSWORD`
   from the environment settings, and change the password in your account.
   Nobody else can create an account; the owner adds users.
2. Put your comics and books in the `komga-books` volume, which Komga sees as
   `/data`. Komga has no upload page.
3. Create a library pointing at `/data` (or a folder in it), and Komga scans
   and indexes your books.

Komga's own database and thumbnails live in the `komga-config` volume
(`/config`), so both survive redeploys.
