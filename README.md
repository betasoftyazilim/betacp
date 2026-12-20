# BetaCP Modül Kataloğu

**[BetaCP](https://www.betacp.com)** — Bulut, Hosting ve Otomasyon Platformu. NVMe hosting, bulut VDS, dedicated sunucu, alan adı, SSL ve otomatik lisans yönetimini tek panelden sunar. Bu depo, BetaCP yönetim panelinden kurulan **modüllerin resmi kataloğudur**.

- Web sitesi: https://www.betacp.com
- Modül sayısı: **42** (sürümler `registry.json` içinde tutulur)

## Nasıl kurulur?

1. BetaCP yönetim panelinde **Modüller** sayfasını açın.
2. Kurmak istediğiniz modülün satırında **Kur** düğmesine basın. Panel paketi bu depodan indirir, SHA-256 özetini doğrular ve sunucuya yükler.
3. Modül ayarlarını girip **Aktif** yapın. Yeni sürüm yayımlandığında satırda **Güncelle** düğmesi çıkar; ayarlarınız korunur.

Aşağıdaki bağlantılardan paketi elle de indirebilirsiniz (`.zip`). Elle indirdiğiniz paketi panelden **Modül Yükle** ile yükleyin.

> **Durum sütunu:** *Hazır* = bağlayıcı yazıldı ve sahte-API testinden geçti (gerçek sağlayıcı hesabıyla henüz denenmedi); *Yazıldı (denenmedi)* = bağlayıcı yazıldı, sahte-API testi ve gerçek hesap denemesi yapılmadı; *Hazırlanıyor* = bağlayıcı henüz yazılmadı (etkinleştirilemez). **Standart** = BetaCP ile birlikte hazır gelir.

## İçindekiler
- [Ödeme Modülleri](#ödeme-modülleri) (19)
- [Alan Adı (Registrar) Modülleri](#alan-adı-registrar-modülleri) (2)
- [Sunucu ve Panel Modülleri](#sunucu-ve-panel-modülleri) (12)
- [SMS Modülleri](#sms-modülleri) (2)
- [E-Posta Modülleri](#e-posta-modülleri) (2)
- [Captcha Modülleri](#captcha-modülleri) (2)
- [Kur Modülleri](#kur-modülleri) (2)
- [Kimlik Doğrulama](#kimlik-doğrulama) (1)

## Ödeme Modülleri

Faturaların online tahsilatı: sanal POS, ödeme geçidi, havale ve kripto ödeme yöntemleri.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **Adyen** | Adyen Ödeme Bağlantısı ile kart ve yerel ödeme yöntemlerinde tahsilat; HMAC imzalı webhook ve iade. | 1.1.0 | Hazır | [adyen-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/adyen-1.1.0.zip) |
| **Akbank Sanal POS** | Akbank Sanal POS ile kart tahsilatı: Akbank'ın güvenli ödeme sayfası (PAY_HOSTING), HMAC-SHA512 imzalı geri dönüş. | 1.1.0 | Hazır | [akbank-pos-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/akbank-pos-1.1.0.zip) |
| **Authorize.Net** | Authorize.Net Accept Hosted ile kart tahsilatı: kart bilgisi Authorize.Net sayfasında girilir; imzalı webhook, API ile işlem doğrulama, iade/iptal. | 1.1.0 | Hazır | [authorize-net-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/authorize-net-1.1.0.zip) |
| **Coinbase Commerce** | Coinbase Commerce ile kripto para tahsilatı: barındırılan ödeme sayfası, HMAC-SHA256 imzalı webhook (charge:confirmed). | 1.1.0 | Hazır | [coinbase-commerce-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/coinbase-commerce-1.1.0.zip) |
| **CoinGate** | CoinGate ile kripto para tahsilatı: barındırılan ödeme sayfası; geri dönüşte sipariş CoinGate API'sinden doğrulanır. | 1.1.0 | Hazır | [coingate-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/coingate-1.1.0.zip) |
| **Garanti BBVA Sanal POS** | Garanti BBVA Sanal POS (GVP, 3D_PAY) ile kart tahsilatı: kart formu tarayıcıdan doğrudan bankaya gönderilir, BetaCP sunucusuna uğramaz; imzalı geri dönüş. | 1.1.0 | Hazır | [garanti-bbva-pos-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/garanti-bbva-pos-1.1.0.zip) |
| **Havale / EFT** | Havale / EFT ödeme bildirimi ve yönetici onay modülü. | 2.0.0 | Standart · Hazır | [bank-transfer-2.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/bank-transfer-2.0.0.zip) |
| **İş Bankası Sanal POS** | İş Bankası Sanal POS ile kart tahsilatı (Nestpay 3D_PAY_HOSTING): kart bilgisi bankanın sayfasında girilir; SHA-512 imzalı geri dönüş. | 1.1.0 | Hazır | [isbank-pos-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/isbank-pos-1.1.0.zip) |
| **iyzico** | iyzico ödeme geçidi üzerinden müşteri faturalarının online tahsilatını sağlar. | 1.0.0 | Standart · Hazır | [iyzico-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/iyzico-1.0.0.zip) |
| **Mollie** | Mollie ile tahsilat (kart, iDEAL, Bancontact ve diğer yöntemler): Mollie ödeme sayfasına yönlendirme, webhook sonrası ödeme API'den doğrulanır; iade desteklenir. | 1.1.0 | Hazır | [mollie-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/mollie-1.1.0.zip) |
| **NOWPayments** | NOWPayments ile kripto para tahsilatı: barındırılan fatura sayfası, HMAC-SHA512 imzalı IPN ve API ile ödeme doğrulama. | 1.1.0 | Hazır | [nowpayments-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/nowpayments-1.1.0.zip) |
| **Paddle** | Paddle Billing ile tahsilat (Merchant of Record): işlem oluşturulur, müşteri Paddle ödeme sayfasına yönlenir, imzalı webhook sonrası işlem API'den doğrulanır; tam iade desteklenir. | 1.1.0 | Hazır | [paddle-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/paddle-1.1.0.zip) |
| **PayPal** | PayPal (Orders v2) ile tahsilat: müşteri PayPal'da onaylar, webhook ile sonuç alınır ve ödeme yakalanır; imza PayPal API'siyle doğrulanır; iade desteklenir. | 1.1.0 | Hazır | [paypal-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/paypal-1.1.0.zip) |
| **PayTR** | PayTR iFrame/API sanal POS ödeme geçidi eklentisi. | 2.0.0 | Standart · Hazır | [paytr-2.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/paytr-2.0.0.zip) |
| **QNB Finansbank Nestpay** | QNB Finansbank Nestpay ile kart tahsilatı (Nestpay 3D_PAY_HOSTING): kart bilgisi bankanın sayfasında girilir; SHA-512 imzalı geri dönüş. | 1.1.0 | Hazır | [qnb-nestpay-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/qnb-nestpay-1.1.0.zip) |
| **Shopier** | Shopier ile kart tahsilatı: müşteri imzalı formla Shopier ödeme sayfasına gider; HMAC-SHA256 imzalı geri dönüş. | 1.1.0 | Hazır | [shopier-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/shopier-1.1.0.zip) |
| **Square** | Square Ödeme Bağlantısı (Checkout) ile tahsilat: müşteri Square sayfasına yönlenir, imzalı webhook sonrası ödeme/sipariş API'den doğrulanır; iade desteklenir. | 1.1.0 | Hazır | [square-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/square-1.1.0.zip) |
| **Stripe** | Stripe ödeme geçidi üzerinden müşteri faturalarının online tahsilatını sağlar. | 1.0.0 | Standart · Hazır | [stripe-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/stripe-1.0.0.zip) |
| **Ziraat / Halkbank 3D POS** | Ziraat / Halkbank 3D POS ile kart tahsilatı (Nestpay 3D_PAY_HOSTING): kart bilgisi bankanın sayfasında girilir; SHA-512 imzalı geri dönüş. | 1.1.0 | Hazır | [ziraat-halkbank-3d-pos-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ziraat-halkbank-3d-pos-1.1.0.zip) |

## Alan Adı (Registrar) Modülleri

Alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini ilgili sağlayıcı üzerinden otomatikleştirir.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **GoDaddy** | GoDaddy Domains API ile alan adı sorgulama, kayıt, yenileme, transfer, nameserver, kilit, WHOIS gizliliği ve EPP kodu. | 1.1.0 | Hazır | [godaddy-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/godaddy-1.1.0.zip) |
| **Namecheap** | Namecheap API ile alan adı sorgulama, kayıt, yenileme, transfer, nameserver, kayıt kilidi, WhoisGuard ve WHOIS. | 1.1.0 | Hazır | [namecheap-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/namecheap-1.1.0.zip) |

## Sunucu ve Panel Modülleri

Hosting kontrol panelleri ile sanallaştırma/dedicated sunucu altyapılarında hesap açma, askıya alma ve silme işlemlerini otomatikleştirir.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **aaPanel** | aaPanel üzerinde hesap ve web sitesi açma, askıya alma, açma, silme, paket ve şifre değiştirme. | 1.1.0 | Yazıldı (denenmedi) | [aapanel-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/aapanel-1.1.0.zip) |
| **CentOS Web Panel** | CentOS Web Panel (CWP) üzerinde hesap açma, askıya alma, açma, silme, paket ve şifre değiştirme. | 1.1.0 | Yazıldı (denenmedi) | [cwp-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cwp-1.1.0.zip) |
| **cPanel & WHM** | cPanel/WHM üzerinde hosting hesabı açma, askıya alma, açma, silme, paket ve şifre değiştirme (WHM API 1). | 1.1.0 | Standart · Hazır | [cpanel-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cpanel-1.1.0.zip) |
| **CyberPanel** | CyberPanel üzerinde web sitesi (hosting) açma, askıya alma, açma, silme, paket ve şifre değiştirme. | 1.1.0 | Yazıldı (denenmedi) | [cyberpanel-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cyberpanel-1.1.0.zip) |
| **DirectAdmin** | DirectAdmin üzerinde hosting hesabı açma, askıya alma, açma, silme, paket ve şifre değiştirme. | 1.1.0 | Standart · Hazır | [directadmin-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/directadmin-1.1.0.zip) |
| **FASTPANEL** | FASTPANEL üzerinde kullanıcı ve site açma, askıya alma, açma, silme, limit şablonu ve şifre değiştirme. | 1.1.0 | Yazıldı (denenmedi) | [fastpanel-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/fastpanel-1.1.0.zip) |
| **HestiaCP** | HestiaCP üzerinde kullanıcı ve web alan adı açma, askıya alma, açma, silme, paket ve şifre değiştirme. | 1.1.0 | Yazıldı (denenmedi) | [hestiacp-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/hestiacp-1.1.0.zip) |
| **Hetzner Cloud** | Hetzner Cloud'da sanal sunucu oluşturma, kapatma, açma, silme, paket (sunucu tipi) ve root şifresi sıfırlama. | 1.1.0 | Yazıldı (denenmedi) | [hetzner-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/hetzner-1.1.0.zip) |
| **ISPConfig** | ISPConfig üzerinde müşteri ve web sitesi açma, askıya alma, açma, silme, şablon (paket) ve şifre değiştirme. | 1.1.0 | Yazıldı (denenmedi) | [ispconfig-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ispconfig-1.1.0.zip) |
| **Plesk** | Plesk üzerinde müşteri ve abonelik (hosting) açma, askıya alma, açma, silme, servis planı ve şifre değiştirme (REST API / CLI). | 1.1.0 | Standart · Hazır | [plesk-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/plesk-1.1.0.zip) |
| **Proxmox VE 8** | Proxmox VE 8 üzerinde sanal/fiziksel sunucu oluşturma, açma-kapama, askıya alma ve silme işlemlerini otomatikleştirir. | 2.0.0 | Standart · Hazır | [proxmox-ve-2.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/proxmox-ve-2.0.0.zip) |
| **SolusVM** | SolusVM üzerinde sanal sunucu oluşturma, askıya alma, açma, silme, plan ve root şifresi değiştirme. | 1.1.0 | Yazıldı (denenmedi) | [solusvm-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/solusvm-1.1.0.zip) |

## SMS Modülleri

Müşteriye ve yöneticiye SMS bildirimi gönderir.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **İleti Merkezi** | İleti Merkezi ile müşteri ve yönetici SMS bildirimleri gönderir. | 2.0.0 | Standart · Hazır | [ileti-merkezi-2.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ileti-merkezi-2.0.0.zip) |
| **Netgsm** | Netgsm ile müşteri ve yönetici SMS bildirimleri gönderir. | 1.1.0 | Standart · Hazır | [netgsm-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/netgsm-1.1.0.zip) |

## E-Posta Modülleri

Sistem e-postalarının gönderim altyapısı.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **SendGrid** | SendGrid Web API v3 ile BetaCP e-posta kuyruğunu gönderir (SMTP yerine). | 1.1.0 | Hazır | [sendgrid-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/sendgrid-1.1.0.zip) |
| **SMTP** | SMTP ile sistem e-postalarını gönderir. | 1.0.0 | Standart · Hazırlanıyor | [smtp-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/smtp-1.0.0.zip) |

## Captcha Modülleri

Formlarda bot koruması.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **Cloudflare Turnstile** | Cloudflare Turnstile ile giriş, kayıt ve iletişim formlarını botlara karşı korur. | 1.0.0 | Standart · Hazır | [turnstile-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/turnstile-1.0.0.zip) |
| **Google reCAPTCHA** | Google reCAPTCHA ile giriş, kayıt ve iletişim formlarını botlara karşı korur. | 1.0.0 | Standart · Hazır | [recaptcha-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/recaptcha-1.0.0.zip) |

## Kur Modülleri

Döviz kurlarını otomatik çeker ve günceller.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **ECB Döviz Kurları** | ECB Döviz Kurları kaynağından döviz kurlarını çekip sistem kurlarını günceller. | 1.0.0 | Standart · Hazır | [ecb-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ecb-1.0.0.zip) |
| **TCMB Döviz Kurları** | TCMB Döviz Kurları kaynağından döviz kurlarını çekip sistem kurlarını günceller. | 1.0.0 | Standart · Hazırlanıyor | [tcmb-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/tcmb-1.0.0.zip) |

## Kimlik Doğrulama

İki adımlı doğrulama ve giriş güvenliği.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **TOTP 2FA** | TOTP 2FA ile iki adımlı doğrulama sağlar. | 1.0.0 | Standart · Hazır | [totp-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/totp-1.0.0.zip) |

## Güvenlik

Paketler yalnızca bu depodan, `registry.json` içindeki SHA-256 özetiyle doğrulanarak kurulur. Özet uyuşmazsa kurulum durdurulur.

---
© BetaCP · https://www.betacp.com
