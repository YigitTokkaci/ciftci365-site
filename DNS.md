# ciftci365.com DNS ayarları (GitHub Pages; e-posta için yer)

Bu belge yalnız `ciftci365.com` (kök alan adı, "apex") ve
`www.ciftci365.com` içindir. Kayıtları alan adını aldığın firmanın (kayıt
şirketi) DNS panelinde sen girersin; bu repodan hiçbir şey otomatik değişmez.

**Yer tutucular:**

- `KULLANICI_ADI`: GitHub kullanıcı adın (siteyi yayınlayan hesap). Örnek:
  kullanıcı adın `ornekkullanici` ise `KULLANICI_ADI.github.io` →
  `ornekkullanici.github.io`. Repo adı (`ciftci365-site`) hiçbir DNS kaydına
  yazılmaz.
- `<…>` ile gösterilen değerler (doğrulama kodları, DKIM anahtarı) GitHub'ın
  ya da e-posta hizmetinin panelinin sana gösterdiği değerlerdir; birebir
  kopyala.

**Sıra önemli:** önce GitHub'da alan adını doğrula ve Pages'te özel alan
adını gir (adım 1–2), sonra site kayıtlarını ekle (adım 3–4). Böylece başka
biri senin alan adını kendi GitHub sayfasına bağlayamaz.

Paneller arasında yazım farkı: kök alan adı çoğu panelde `@` diye yazılır;
bazılarında ad kutusu boş bırakılır ya da `ciftci365.com` yazılır. Alt
alan adlarında yalnız sol parça yazılır (`www`, `zmail._domainkey`); panel
sonuna alan adını kendisi ekler. Panel kendisi eklemiyorsa ve tam ad
istiyorsa `www.ciftci365.com` gibi yaz.

---

## 1. GitHub'da alan adını doğrula (önerilir)

Doğrulama, repo silinse ya da Pages kapansa bile `ciftci365.com`'un başka
bir GitHub hesabına bağlanamamasını sağlar ("alan adı ele geçirme" önlemi).

1. GitHub → sağ üstte profil resmi → **Settings** (hesap ayarları, repo
   ayarları değil) → sol menüde **Pages** → **Add a domain** →
   `ciftci365.com` → **Add domain**.
2. GitHub bir TXT kaydı gösterir:

   | Tür | Ad (Host) | Değer |
   |---|---|---|
   | TXT | `_github-pages-challenge-KULLANICI_ADI` | `<GitHub'ın gösterdiği kod>` |

   Ad, kök alan adının altında bir alt addır
   (`_github-pages-challenge-KULLANICI_ADI.ciftci365.com`); kök alan
   adındaki SPF kaydıyla karışmaz.
3. Kaydı ekle; birkaç dakika sonra GitHub'da **Verify**'a bas. Doğrulandıktan
   sonra bu TXT kaydını **silme** (GitHub ara ara yeniden bakar).

## 2. Repo ayarları (Pages)

Repo → **Settings → Pages**:

1. **Build and deployment → Source:** "Deploy from a branch".
   **Branch:** `main`, klasör `/ (root)` → **Save**.
2. **Custom domain:** `ciftci365.com` yaz → **Save**. (Repodaki `CNAME`
   dosyasında zaten `ciftci365.com` yazıyor; kutu kendiliğinden dolabilir.)
   `www.ciftci365.com` yazma: kök alan adı yazılınca GitHub `www`'yu
   kendisi köke yönlendirir.
3. DNS kayıtları (adım 3–4) yayılınca aynı sayfada "DNS check successful"
   görünür. Sertifika hazırlanınca **Enforce HTTPS** kutusu açılır:
   işaretle (adım 6).

## 3. Kök alan adı `ciftci365.com`: A ve AAAA

Dört **A** kaydı (IPv4), hepsi aynı ada:

| Tür | Ad (Host) | Değer | TTL |
|---|---|---|---|
| A | `@` | `185.199.108.153` | 3600 (ya da varsayılan) |
| A | `@` | `185.199.109.153` | 3600 |
| A | `@` | `185.199.110.153` | 3600 |
| A | `@` | `185.199.111.153` | 3600 |

Panel IPv6 destekliyorsa dört **AAAA** kaydı da ekle (önerilir):

| Tür | Ad (Host) | Değer | TTL |
|---|---|---|---|
| AAAA | `@` | `2606:50c0:8000::153` | 3600 |
| AAAA | `@` | `2606:50c0:8001::153` | 3600 |
| AAAA | `@` | `2606:50c0:8002::153` | 3600 |
| AAAA | `@` | `2606:50c0:8003::153` | 3600 |

**Kök alan adına CNAME, ALIAS ya da "URL yönlendirme / forwarding"
ekleme.** Kök alan adındaki bir CNAME, aynı addaki bütün öteki kayıtları
(MX, TXT) geçersiz kılar ve e-postayı bozar. Kayıt şirketinin "park sayfası"
A kayıtları ya da yönlendirme ayarı varsa kaldır; yalnız yukarıdaki dört A
(ve dört AAAA) kalsın.

## 4. `www.ciftci365.com`: CNAME

| Tür | Ad (Host) | Değer | TTL |
|---|---|---|---|
| CNAME | `www` | `KULLANICI_ADI.github.io` | 3600 |

- Değere repo adı eklenmez (`KULLANICI_ADI.github.io/ciftci365-site`
  değil).
- Panel sonda nokta isterse `KULLANICI_ADI.github.io.` yaz.
- `www` adında başka kayıt (A, TXT, eski CNAME) kalmasın: CNAME olan bir
  adda başka kayıt bulunamaz.
- GitHub, `www` ile gelenleri `https://ciftci365.com`'a yönlendirir.

## 5. E-posta için yer bırak (hizmet sonra seçilecek)

`info@ciftci365.com` açılacak; hangi hizmetle (Zoho Mail ya da Google
Workspace) karar sonra. **Şimdi e-posta kaydı girme.** Site için adım 3–4
yeterli; e-posta kayıtları hizmet seçilince eklenir ve site kayıtlarıyla
**çakışmaz**:

- Kök alan adında **A/AAAA (site)** ile **MX ve TXT (e-posta)** aynı anda
  bulunabilir; DNS bunu destekler. Tarayıcı A/AAAA'ya, posta sunucuları
  MX'e bakar.
- DKIM ve doğrulama kayıtlarının çoğu **alt adlarda** durur
  (`zmail._domainkey`, `google._domainkey`, `zb…`); site kayıtlarına
  dokunmaz.
- Tek çakışma kök alan adına CNAME, ALIAS ya da URL yönlendirmesi eklemek
  olurdu (adım 3: ekleme). Bunu yapmadığın sürece e-posta sonradan
  sorunsuz eklenir.
- Kök alan adında **yalnız bir SPF kaydı** (`v=spf1` ile başlayan TXT)
  olabilir. İkinci bir `v=spf1` kaydı eklenirse ikisi de geçersiz sayılır.
  Seçtiğin hizmetin `include:`'u tek kayda yazılır. SPF olmayan öteki TXT
  kayıtları (doğrulamalar) kök alan adında yan yana durabilir.
- O güne kadar `info@ciftci365.com`'a gelen e-posta geri döner. Sitede ve
  uygulamada destek e-postası "yakında" yazıyor; gizlilik politikasındaki
  veri sorumlusu adresi de bu adres, mağazada herkese açık yayından önce
  e-posta açılmış olmalı.
- Kayıt şirketinin kendi e-posta yönlendirmesine ait eski MX kayıtları
  varsa hizmeti kurarken sil; MX olarak yalnız seçtiğin hizmetinkiler
  kalsın.

### 5A. Zoho Mail seçersen

#### Zoho bölgen hangisi? (.eu mu .com mu)

Kayıt değerleri Zoho hesabının veri merkezine göre değişir:

- Zoho'ya girdiğin adres `mail.zoho.eu` / `mailadmin.zoho.eu` ise **AB
  (.eu)**; `mail.zoho.com` ise **ABD (.com)**. (Türkiye'den açılan hesaplar
  çoğu zaman `.eu` olur, ama adres çubuğuna bak.)
- Kesin değerler: **Zoho Mail Admin Console → Domains → ciftci365.com →
  Email Configuration** (MX, SPF, DKIM sekmeleri). Aşağıdaki tablo `.eu`
  içindir; panelde farklı bir değer görürsen paneldekini kullan.

#### Zoho kayıtları (AB bölgesi örneği)

| Tür | Ad (Host) | Değer | Öncelik | Not |
|---|---|---|---|---|
| TXT | `@` | `zoho-verification=zb<sayı>.zmverify.zoho.eu` | – | Alan adı doğrulaması, yol 1 |
| CNAME | `zb<sayı>` | `zmverify.zoho.eu` | – | Alan adı doğrulaması, yol 2 (TXT yerine) |
| MX | `@` | `mx.zoho.eu` | 10 | |
| MX | `@` | `mx2.zoho.eu` | 20 | |
| MX | `@` | `mx3.zoho.eu` | 50 | |
| TXT | `@` | `v=spf1 include:zoho.eu ~all` | – | Tek SPF kaydı |
| TXT | `zmail._domainkey` | `v=DKIM1; k=rsa; p=<Zoho'nun verdiği anahtar>` | – | Seçici adı Zoho'da sen seçersin |

- **Doğrulama:** Zoho iki yoldan birini ister: kök alan adına TXT ya da
  `zb<sayı>` alt adına CNAME. Birini seç; `<sayı>` Zoho'nun gösterdiğidir.
  Doğrulandıktan sonra kayıt kalabilir, zararı yok.
- **ABD (.com) bölgesinde** MX değerleri `mx.zoho.com`, `mx2.zoho.com`,
  `mx3.zoho.com`; SPF `include:zoho.com` (ya da panelin gösterdiği değer);
  doğrulama `zmverify.zoho.com` olur.
- **DKIM:** Zoho Admin → Email Configuration → DKIM → **Add** → seçici adı
  (örnek `zmail`) → Zoho uzun bir `p=` anahtarı üretir. Kaydı ekle, Zoho'da
  **Verify** ve ardından DKIM'i etkinleştir. Bazı paneller 255 karakterden
  uzun TXT değerini parçalara böler; bu normaldir.
- Kayıt şirketinin kendi e-posta yönlendirmesine ait eski MX kayıtları
  varsa sil; MX olarak yalnız Zoho'nunkiler kalsın.

### 5B. Google Workspace seçersen

Kesin değerler: **Google Admin konsolu → Hesap → Alanlar → Alanları
yönet** ve kurulum sihirbazı. Bugünkü değerler:

| Tür | Ad (Host) | Değer | Öncelik | Not |
|---|---|---|---|---|
| TXT | `@` | `google-site-verification=<Google'ın verdiği kod>` | – | Alan adı doğrulaması |
| MX | `@` | `smtp.google.com` | 1 | Tek MX yeterli (yeni hesaplar) |
| TXT | `@` | `v=spf1 include:_spf.google.com ~all` | – | Tek SPF kaydı |
| TXT | `google._domainkey` | `v=DKIM1; k=rsa; p=<Admin konsolunun ürettiği anahtar>` | – | Admin → Uygulamalar → Gmail → E-postanın kimliğini doğrula |

- Eski kurulum belgeleri beş MX (`aspmx.l.google.com` …) gösterir; ikisi
  de çalışır, panel ne diyorsa onu kullan.
- DKIM anahtarı Admin konsolunda **Yeni kayıt oluştur** ile üretilir; DNS'e
  girdikten sonra konsolda **Kimlik doğrulamayı başlat**.

### Her iki hizmette

- (İsteğe bağlı, sonra) DMARC: `TXT _dmarc "v=DMARC1; p=none; rua=mailto:info@ciftci365.com"`.
  Alt adda durur, siteyle ilgisi yoktur.
- Uygulamanın doğrulama e-postalarını gönderen Resend (`noreply@ciftci365.com`)
de DNS kaydı ister; Resend'in kayıtları da alt adlardadır (Resend
panelinde gösterilen `resend._domainkey` ve `send` adları). Kök alan
adındaki tek SPF kaydına dokunmaz. Değerleri Resend panelinden al.

### 5C. Seçilen: ImprovMX yönlendirmesi (yayına kadar, 18 Aralık 2026)

`info@ciftci365.com` → Gmail'e yönlendirme. Zoho ya da Google Workspace
yayından sonra; o gün 5C'nin MX ve SPF'i onlarınkiyle değiştirilir.

Önce ImprovMX'te hesap aç, alan adı olarak `ciftci365.com` ekle,
`info` → Gmail adresin takma adını yaz (adres DNS'e girmez). Sonra kayıt
şirketinde (İsimtescil):

| Tür | Ad (Host) | Değer | Öncelik | Not |
|---|---|---|---|---|
| MX | `@` | `mx1.improvmx.com` | 10 | |
| MX | `@` | `mx2.improvmx.com` | 20 | |
| TXT | `@` | `v=spf1 include:spf.improvmx.com ~all` | | kök alandaki TEK SPF |
| TXT | `_dmarc` | `v=DMARC1; p=none` | | TEK DMARC; sonra sıkılaştırılır |

- **Kök alanda başka MX olmasın.** Bugün kök alanda MX yok (18 Aralık
  kontrolü). İsimtescil'in kendi posta yönlendirmesi açıksa kapat.
- **Tek SPF:** kök alanda bugün hiç TXT/SPF yok. Panelde otomatik bir
  `v=spf1` satırı görürsen yenisini ekleme, onu yukarıdaki değerle
  DEĞİŞTİR. İki `v=spf1` satırı ikisini de geçersiz kılar.
- **Resend ile çakışma yok:** Resend'in MX'i ve SPF'i kök alanda değil,
  `send` alt adındadır; DKIM'i `resend._domainkey` adındadır. Kök alandaki
  SPF'e `amazonses.com` eklenmez. Resend `noreply@ciftci365.com`'u DKIM ile
  imzaladığı için DMARC'tan geçer.
- **DMARC `p=none`:** yalnız izleme, hiçbir postayı engellemez. Resend
  kayıtları yayında ve doğrulanmışken birkaç hafta sonra
  `p=quarantine` yapılabilir. İkinci bir `_dmarc` kaydı eklenmez.
- ImprovMX DKIM kayıtları (`dkimprovmx1/2._domainkey`) yalnız ImprovMX
  SMTP ile gönderim için (ücretli plan); yönlendirmede gerekmez.
- Gmail'den "info@ adına gönder" (smtp.gmail.com, uygulama şifresi)
  ImprovMX'e göre SPF/DKIM'siz kalır, bazı sunucular reddedebilir;
  destek yanıtlarını şimdilik Gmail adresinden ver.

**Resend kayıtları (18 Aralık kontrolünde DNS'te YOK):** `send` (MX ve
TXT) ve `resend._domainkey` (TXT) ne herkese açık DNS'te ne İsimtescil'in
ad sunucusunda görünüyor. Resend panelinde Domains → `ciftci365.com`
sayfasındaki üç kaydı aynı adlarla ekle (değerler panelde; MX değeri
`feedback-smtp.<bölge>.amazonses.com` biçiminde, öncelik 10). Bunlar
olmadan Resend'den `noreply@ciftci365.com` ile posta gitmez; bugün
yalnız hesaplı giriş (kapalı) kullanıyor.

## 6. HTTPS'i zorunlu yap

1. Repo → **Settings → Pages**. "Custom domain" altında "DNS check
   successful" görünene kadar bekle.
2. Sertifika hazırlanınca (çoğu zaman 15 dakika–1 saat, en çok 24 saat)
   **Enforce HTTPS** kutusu açılır: işaretle.
3. Kutu gri kalıyorsa: Custom domain kutusunu boşaltıp **Save**, sonra
   yeniden `ciftci365.com` yazıp **Save**. Bu sertifika isteğini yeniler.
4. Panelde **CAA** kaydı varsa Let's Encrypt'e izin vermeli:
   `CAA @ 0 issue "letsencrypt.org"`. CAA kaydı hiç yoksa bir şey yapma.

## 7. Bütün kayıtlar (son hali)

**Şimdi girilecekler (site):**

| Tür | Ad (Host) | Değer | Amaç |
|---|---|---|---|
| A | `@` | `185.199.108.153` | Site (GitHub Pages) |
| A | `@` | `185.199.109.153` | Site |
| A | `@` | `185.199.110.153` | Site |
| A | `@` | `185.199.111.153` | Site |
| AAAA | `@` | `2606:50c0:8000::153` | Site (IPv6) |
| AAAA | `@` | `2606:50c0:8001::153` | Site (IPv6) |
| AAAA | `@` | `2606:50c0:8002::153` | Site (IPv6) |
| AAAA | `@` | `2606:50c0:8003::153` | Site (IPv6) |
| CNAME | `www` | `KULLANICI_ADI.github.io` | Site, www |
| TXT | `_github-pages-challenge-KULLANICI_ADI` | `<GitHub kodu>` | GitHub alan adı doğrulaması |

**E-posta hizmeti seçilince eklenecekler (adım 5A ya da 5B, yalnız biri):**
doğrulama TXT'si (ya da Zoho'da CNAME), MX kayıtları, kök alan adında TEK
SPF TXT'si, DKIM TXT'si (alt adda). Resend kayıtları Resend panelindeki
gibi (alt adlarda).

Olmaması gerekenler: kök alan adında CNAME/ALIAS ya da URL yönlendirmesi;
ikinci bir `v=spf1` TXT kaydı; `www` adında CNAME'den başka kayıt; kayıt
şirketinin park sayfası A kayıtları; e-posta hizmeti kurulunca eski MX
kayıtları.

## 8. Doğrulama (Mac'te Terminal)

```sh
# Site
dig ciftci365.com A +short
# beklenen: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153

dig ciftci365.com AAAA +short
# beklenen: 2606:50c0:8000::153 … 2606:50c0:8003::153

dig www.ciftci365.com CNAME +short
# beklenen: KULLANICI_ADI.github.io.

dig _github-pages-challenge-KULLANICI_ADI.ciftci365.com TXT +short
# beklenen: GitHub'ın verdiği kod

dig ciftci365.com CNAME +short
# beklenen: BOŞ (kök alan adında CNAME olmamalı)

# E-posta (hizmet kurulduktan sonra)
dig ciftci365.com MX +short
# ImprovMX (5C): 10 mx1.improvmx.com. / 20 mx2.improvmx.com.
# Zoho: 10 mx.zoho.eu. / 20 mx2.zoho.eu. / 50 mx3.zoho.eu.
# Google: 1 smtp.google.com.

dig ciftci365.com TXT +short
# yalnız BİR v=spf1 satırı (5C: "v=spf1 include:spf.improvmx.com ~all")
dig _dmarc.ciftci365.com TXT +short   # yalnız BİR "v=DMARC1; p=none"
dig send.ciftci365.com MX +short      # Resend: feedback-smtp….amazonses.com
dig resend._domainkey.ciftci365.com TXT +short   # Resend DKIM: "p=…"
# yalnız BİR v=spf1 satırı (include:zoho.eu ya da include:_spf.google.com)
# ve varsa doğrulama satırı

dig zmail._domainkey.ciftci365.com TXT +short    # Zoho
dig google._domainkey.ciftci365.com TXT +short   # Google
# beklenen: "v=DKIM1; k=rsa; p=…"

# Önbellekten bağımsız, genel DNS sunucularına sor:
dig @1.1.1.1 ciftci365.com A +short
dig @8.8.8.8 ciftci365.com A +short

# Site ve yönlendirmeler (HTTPS açıldıktan sonra):
curl -sI http://ciftci365.com | head -n 5        # 301 → https://ciftci365.com/
curl -sI https://www.ciftci365.com | head -n 5   # 301 → https://ciftci365.com/
curl -sI https://ciftci365.com/hesap-silme.html | head -n 1   # HTTP/2 200
```

E-posta denemesi (hizmet kurulunca): başka bir adresten
`info@ciftci365.com`'a yaz, gelen kutusunda gör; oradan bir Gmail adresine
yaz, Gmail'de mesaj → "Orijinali göster"de `SPF: PASS` ve `DKIM: PASS`
görünmeli.

## 9. Ne kadar sürer?

- Yeni kayıtlar genellikle birkaç dakika–birkaç saat içinde görünür. Eski
  kayıtların TTL'i uzunsa (ör. 86400 = 1 gün) değişiklik o kadar gecikebilir;
  nadiren 48 saate kadar.
- Sertifika DNS doğrulandıktan sonra hazırlanır (adım 6).
- Kendi bilgisayarında eski sonucu görüyorsan önbelleği temizle:
  `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`

## Ek: Cloudflare Pages'i seçersen

1. Alan adının ad sunucularını (nameserver) kayıt şirketinde Cloudflare'in
   verdiği iki adla değiştir (Cloudflare → Add a site → ücretsiz plan).
   Kök alan adını Cloudflare Pages'e bağlamak için bu gerekir. Taşımadan
   önce e-posta (MX, SPF, DKIM, doğrulama) ve Resend kayıtlarının Cloudflare'e
   aktarıldığını kontrol et; yoksa e-posta durur.
2. Cloudflare → Workers & Pages → Create → Pages → bu repoyu bağla (derleme
   komutu boş, çıktı klasörü `/`).
3. Proje → **Custom domains** → `ciftci365.com` ve `www.ciftci365.com` ekle;
   Cloudflare DNS kayıtlarını kendisi oluşturur ve HTTPS'i kendisi açar.
   Bu durumda adım 3–4'teki GitHub A/AAAA/CNAME kayıtları girilmez.
4. SSL/TLS → **Always Use HTTPS** açık. **Web Analytics kapalı kalmalı**
   (site izleme yapmıyor diyor).
5. Repodaki `CNAME` dosyası Cloudflare'de gereksizdir; gizlilik
   politikasında "GitHub Pages" yerine "Cloudflare Pages" yaz.
