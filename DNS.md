# ciftci365.com DNS ayarları (GitHub Pages)

Bu adımları alan adını aldığın firmanın (kayıt şirketi) DNS panelinde sen
yaparsın. Aşağıda `KULLANICI_ADIN` gördüğün yere kendi GitHub kullanıcı adını
yaz (örnek: `ornekkullanici.github.io`).

Sıra önemli: önce GitHub'da Pages'i aç ve özel alan adını gir (README,
"Yayınlama" adım 1–3), sonra DNS kayıtlarını ekle. Böylece başkasının alan
adını senin adına bağlaması mümkün olmaz.

## 0. (Önerilir) Alan adını GitHub hesabında doğrula

Bu adım, repo silinse bile alan adının başka bir GitHub hesabına
bağlanamamasını sağlar.

1. GitHub → sağ üstte profil → **Settings → Pages** (hesap ayarları, repo
   değil) → **Add a domain** → `ciftci365.com`.
2. GitHub sana bir **TXT** kaydı gösterir. Örnek biçim:

   | Tür | Ad (Host) | Değer |
   |---|---|---|
   | TXT | `_github-pages-challenge-KULLANICI_ADIN` | GitHub'ın gösterdiği kod |

3. Kaydı ekle, birkaç dakika sonra GitHub'da **Verify**'a bas.

## 1. Eski kayıtları temizle

`ciftci365.com` (panelde çoğu zaman `@` diye görünür) ve `www` için varsa
şunları sil: firmanın "park sayfası" A kayıtları, "URL yönlendirme /
forwarding" ayarları, başka bir yere giden CNAME. Aynı ad için çakışan kayıt
kalırsa sertifika alınamaz.

E-posta için MX ya da TXT (SPF, DKIM) kayıtların varsa **silme**; onlar
siteyle çakışmaz.

## 2. Kök alan adı: `ciftci365.com`

Dört **A** kaydı (IPv4) ekle:

| Tür | Ad (Host) | Değer | TTL |
|---|---|---|---|
| A | `@` | `185.199.108.153` | 3600 (ya da varsayılan) |
| A | `@` | `185.199.109.153` | 3600 |
| A | `@` | `185.199.110.153` | 3600 |
| A | `@` | `185.199.111.153` | 3600 |

Panel IPv6 destekliyorsa dört **AAAA** kaydı da ekle:

| Tür | Ad (Host) | Değer |
|---|---|---|
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

Bazı panellerde `@` yerine ad kutusu boş bırakılır ya da `ciftci365.com`
yazılır.

## 3. `www.ciftci365.com`

| Tür | Ad (Host) | Değer |
|---|---|---|
| CNAME | `www` | `KULLANICI_ADIN.github.io` |

Değere repo adı eklenmez (`…github.io/ciftci365-site` değil). Panel sonda
nokta isterse `KULLANICI_ADIN.github.io.` yaz.

GitHub, `www` ile gelenleri kendiliğinden `https://ciftci365.com`'a
yönlendirir (repodaki `CNAME` dosyasında `ciftci365.com` yazdığı için).

## 4. CAA kaydı varsa

Panelde **CAA** kaydı yoksa bir şey yapma. Varsa Let's Encrypt'e izin ver:

| Tür | Ad | Değer |
|---|---|---|
| CAA | `@` | `0 issue "letsencrypt.org"` |

## 5. HTTPS'i zorunlu yap

1. Repo → **Settings → Pages**. "Custom domain" altında yeşil "DNS check
   successful" görünene kadar bekle.
2. Sertifika hazırlanınca (çoğu zaman 15 dakika–1 saat; en çok 24 saat)
   **Enforce HTTPS** kutusu açılır: işaretle.
3. Kutu gri kalıyorsa: Custom domain kutusunu boşaltıp Save, sonra yeniden
   `ciftci365.com` yazıp Save. Bu sertifika isteğini yeniler.

## 6. Doğrulama (Mac'te Terminal)

```sh
dig ciftci365.com A +short
# beklenen: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153

dig ciftci365.com AAAA +short
# beklenen: 2606:50c0:8000::153 … 8003::153 (eklediysen)

dig www.ciftci365.com CNAME +short
# beklenen: KULLANICI_ADIN.github.io.

# Belirli bir genel DNS sunucusuna sormak için (önbellekten bağımsız):
dig @1.1.1.1 ciftci365.com A +short
dig @8.8.8.8 www.ciftci365.com CNAME +short

# Site ve yönlendirmeler:
curl -sI http://ciftci365.com | head -n 5        # 301 → https://ciftci365.com/
curl -sI https://www.ciftci365.com | head -n 5   # 301 → https://ciftci365.com/
curl -sI https://ciftci365.com/hesap-silme.html | head -n 1   # HTTP/2 200
```

## 7. Ne kadar sürer?

- Yeni kayıtlar genellikle **birkaç dakika–birkaç saat** içinde görünür.
  Eski kayıtların TTL'i uzunsa (ör. 86400 = 1 gün) değişiklik o süre kadar
  gecikebilir; nadiren **48 saate** kadar.
- Sertifika DNS doğrulandıktan sonra hazırlanır (bkz. adım 5).
- Kendi bilgisayarında eski sonucu görüyorsan önbelleği temizle:
  `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`

## Ek: Cloudflare Pages'i seçersen

1. Alan adının ad sunucularını (nameserver) kayıt şirketinde Cloudflare'in
   verdiği iki adla değiştir (Cloudflare → Add a site → ücretsiz plan).
   Kök alan adını Cloudflare Pages'e bağlamak için bu gerekir.
2. Cloudflare → Workers & Pages → Create → Pages → bu repoyu bağla (derleme
   komutu boş, çıktı klasörü `/`).
3. Proje → **Custom domains** → `ciftci365.com` ve `www.ciftci365.com` ekle;
   Cloudflare DNS kayıtlarını kendisi oluşturur ve HTTPS'i kendisi açar.
4. SSL/TLS → **Always Use HTTPS** açık. **Web Analytics kapalı kalmalı**
   (site izleme yapmıyor diyor).
5. Repodaki `CNAME` dosyası Cloudflare'de gereksizdir; gizlilik
   politikasında "GitHub Pages" yerine "Cloudflare Pages" yaz.
