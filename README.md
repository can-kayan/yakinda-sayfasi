# eloran.app · Yakında sayfası

Çerezsiz, tek dosyalık statik sayfa (harici istek yok: font, analitik, CDN kullanılmaz). TR/EN/AR, açık/koyu tema sistem ayarından.

## GitHub Pages'e yayınlama
1. GitHub'da yeni bir repo aç (ör. `eloran-site`), bu klasördeki tüm dosyaları köke yükle (`.nojekyll` ve `CNAME` dahil).
2. Repo → Settings → Pages → Source: "Deploy from a branch", Branch: `main` / `(root)`.
3. Custom domain alanında `eloran.app` görünmeli (CNAME dosyasından gelir).
4. Alan adı DNS paneline şu kayıtları ekle:
   - `A` @ → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `AAAA` @ → 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
   - `CNAME` www → `<github-kullanıcı-adın>.github.io`
5. DNS oturunca Settings → Pages → "Enforce HTTPS" işaretle (.app alan adları HTTPS zorunlu).

`mini.eloran.app` ayrı bir site; o adresin DNS kaydı kendi barındırmasına göre eklenir.
