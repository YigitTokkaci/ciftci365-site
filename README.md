# Çiftçi365 web sitesi

`ciftci365.com` için statik site: düz HTML, tek CSS dosyası, JavaScript yok.
Çerez, analiz, dış yazı tipi ya da dış istek yok (her sayfada
`Content-Security-Policy` yalnız kendi dosyalarına izin verir).

## Sayfalar

| Dosya | Sayfa |
|---|---|
| `index.html` | Ana sayfa (yayına kadar sade): logo, başlık, tek cümle, alt bilgide dört bağlantı. Uygulama yayına girene kadar tanıtım, ekran görüntüsü ve mağaza rozeti yok (kullanıcı kararı, 19 Aralık 2026) |
| `gizlilik.html` | Gizlilik Politikası (KVKK aydınlatma metni) |
| `kullanim-kosullari.html` | Kullanım Koşulları |
| `hesap-silme.html` | Hesap ve veri silme (Google Play'in istediği herkese açık adres) |
| `destek.html` | Destek ve iletişim, sık sorulan sorular |
| `404.html` | Bulunamayan sayfa (kökten yollarla; her adreste sunulur) |

Diğerleri: `assets/site.css`, `assets/img/` (simge, yazılı logo, paylaşım
görseli `og.jpg`; eski ekran görüntüleri 19 Aralık 2026'da silindi),
`favicon.ico`,
`favicon-32.png`, `apple-touch-icon.png`, `robots.txt`, `sitemap.xml`,
`CNAME` (GitHub Pages özel alan adı), `.nojekyll` (GitHub Pages dosyaları
olduğu gibi sunsun).

Üst menü ve alt bilgi her sayfada tekrar eder (sade ana sayfada üst menü
yok, yalnız alt bilgi); bir bağlantı değişirse altı dosyada da değiştir.

## Yerelde önizleme

```sh
cd ~/ciftci365-site
python3 -m http.server 8000
```

Tarayıcıda `http://localhost:8000` aç. (`404.html` kökten yollar kullandığı
için `file://` ile değil sunucuyla doğru görünür.) Bitince Ctrl+C.

`_onizleme/` klasöründeki ekran görüntüleri yalnız denetim için; git'e
girmez.

## Barındırma önerisi: GitHub Pages

İkisi de ücretsiz; **GitHub Pages** öneriyorum:

- **Alan adı sağlayıcın değişmez.** Yalnızca birkaç DNS kaydı eklenir
  (`DNS.md`). Cloudflare Pages'te kök alan adını (`ciftci365.com`, `www`'suz)
  bağlamak için alan adının ad sunucularını Cloudflare'e taşımak gerekir.
- **Derleme adımı yok.** Repo olduğu gibi yayınlanır; `CNAME` dosyası hazır.
- **HTTPS kendiliğinden** (Let's Encrypt sertifikası, "Enforce HTTPS" kutusu).
- Zaten GitHub ve `gh` kullanıyorsun; ayrı hesap gerekmez.

Dikkat edilecekler:

- Ücretsiz planda Pages için repo **herkese açık** olmalı. Bu repoda gizli
  bilgi yok (yalnız sitenin kendisi); yine de push'tan önce `git status` ile
  bak. `README.md` ve `DNS.md` de sitede düz metin olarak görünür; içlerinde
  gizli bir şey yok.
- GitHub, ziyaretçilerin IP adresini kendi teknik kayıtlarında tutabilir;
  gizlilik politikasının "Bu web sitesi" bölümü bunu söylüyor. Başka bir
  barındırmaya geçersen o cümleyi güncelle.
- Aylık 100 GB trafik ve 1 GB site sınırı var; bu site ~0,6 MB.

Cloudflare Pages'i seçersen: `CNAME` dosyası gereksizdir (silinebilir),
alan adı Cloudflare panelinde "Custom domains" ile bağlanır; ayrıntı
`DNS.md` sonunda. Gizlilik politikasındaki "GitHub Pages" adını
"Cloudflare Pages" yap.

## Yayınlama (komutları sen çalıştırırsın)

1. GitHub'da boş, **herkese açık** bir repo aç (örnek ad `ciftci365-site`;
   README ekleme). Ya da:
   ```sh
   cd ~/ciftci365-site
   gh repo create ciftci365-site --public --source=. --remote=origin
   ```
2. Gönder:
   ```sh
   git push -u origin main
   ```
3. GitHub'da repo → **Settings → Pages**:
   - **Source:** "Deploy from a branch"; **Branch:** `main`, klasör `/ (root)` → Save.
   - **Custom domain:** `ciftci365.com` (CNAME dosyası sayesinde kendiliğinden
     dolabilir) → Save.
4. DNS kayıtlarını `DNS.md`'deki gibi gir.
5. DNS doğrulanınca aynı sayfada **Enforce HTTPS** kutusunu işaretle.
6. Dene: `https://ciftci365.com`, `https://www.ciftci365.com`,
   `https://ciftci365.com/hesap-silme.html`.

Sonraki güncellemeler: dosyayı değiştir, `git commit`, `git push`; GitHub
bir iki dakikada yayınlar.

## Mağaza formlarına girilecek adresler

- Gizlilik politikası: `https://ciftci365.com/gizlilik.html`
- Hesap silme (Google Play "Delete account URL"): `https://ciftci365.com/hesap-silme.html`
- Destek / pazarlama adresi: `https://ciftci365.com/destek.html` ve `https://ciftci365.com/`

## Açık işler

- **Destek e-posta adresi:** `destek.html`'de "Destek e-posta adresi yakında
  burada" yazıyor (`kullanim-kosullari.html` bölüm 9 Build 26'dan beri
  uygulamadaki "Soru ve öneri gönder" yolunu anlatıyor; `destek-eposta` dalı
  o bölümle çakışır, alınırken uygulama metniyle birlikte yeniden yazılmalı). Hazır
  değişiklik `destek-eposta` dalında (`info@ciftci365.com`, `mailto:`
  bağlantısı); e-posta hizmeti (Zoho Mail ya da Google Workspace, karar sonra) kurulup adres çalışınca o dal `main`'e alınır.
  Veri sorumlusu iletişimi (`gizlilik.html` bölüm 1 ve 10, `hesap-silme.html`
  bölüm 7) şimdiden `info@ciftci365.com`.
- **Mağaza bağlantıları ve tanıtım:** yayına kadar ana sayfa sade; yayında
  tanıtım bölümleri ve mağaza bağlantıları yeniden yazılır (eski hali
  git geçmişinde, `0d3c409` commit'inde). Apple ve Google'ın resmî
  rozetlerini kullanacaksan kendi sitelerindeki kurallara göre indirip
  `assets/img/` altına koy (dışarıdan yükleme yok).
- **Uygulamayla birebir (Build 26'dan beri):** `gizlilik.html` ve
  `kullanim-kosullari.html`'nin metni uygulamadaki `YasalMetinler.kvkkMetni`
  ve `kosullarMetni` ile paragraf paragraf aynı; üstteki "Yürürlük tarihi" ve
  "Metin sürümü … · Son güncelleme: …" satırları uygulamadaki sabitlerle
  aynı. Bu iki sayfada metin değişirse uygulama metni de aynı committe
  değişir (ya da tersi); denetim uygulama deposunda:
  `python3 tool/yasal_metin_denetle.py ~/ciftci365-site` (fark 0 olmalı).
  Metin sürümü, tarih ve `sitemap.xml` lastmod da güncellenir.
  `destek-eposta` dalı `kullanim-kosullari.html` bölüm 9'u değiştirdiği için
  main'e alınırken uygulama metni de güncellenmeli.
- **Hukuk incelemesi:** metinler avukat incelemesinden sonra yukarıdaki
  yolla (uygulama ve site birlikte) güncellenecek.
- **Veri sorumlusu:** `gizlilik.html` bölüm 1: Yiğit Tokkacı,
  info@ciftci365.com. Açık adresin yazılması gerekip gerekmediği hukukçuya
  sorulacak.
- **Hesapla giriş / bulut yedek / anketler yayına girerse** gizlilik ve hesap
  silme sayfaları güncellenmeli (sunucudaki hesabın silinmesi, Supabase,
  e-postalar).
