# Trail Atlas — laman statik

Panduan hiking Malaysia. Laman statik sepenuhnya; tiada pelayan, tiada pangkalan data.

## Bagaimana ia diterbitkan

`.github/workflows/deploy.yml` — setiap `push` ke `main`:
1. `unzip trail-atlas-dist.zip -d _site`
2. muat naik artifak ke GitHub Pages
3. terbit ke `https://abua40349-svg.github.io/`

Zip itulah satu-satunya sumber kandungan. Untuk mengemas kini laman, ganti
`trail-atlas-dist.zip` dan push — tiada langkah lain.

## Kandungan

- `index.html` — aplikasi peta (SPA, tile dari Esri/OSM, tiada aset tile tempatan)
- `panduan/` — panduan trail (HTML statik, satu fail satu trail) + `sitemap.xml` + `robots.txt`
- `lib/` — pustaka peta

## Sumber penjana

Penjana berada di VM (`/workspace/tools/jana_halaman_trail.py`), bukan dalam repo ini:
ia menulis HTML + sitemap + robots, kemudian zip dibina dari `dist/`.
Hos asas disimpan dalam `tools/ta_base.txt`; kandungan trail dalam
`tools/ta_trails.json`. Pautan affiliate dalam `tools/ta_aff.json`.
