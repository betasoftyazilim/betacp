# BetaCP Modül Kataloğu

**[BetaCP](https://www.betacp.com)** — Bulut, Hosting ve Otomasyon Platformu. NVMe hosting, bulut VDS, dedicated sunucu, alan adı, SSL ve otomatik lisans yönetimini tek panelden sunar. Bu depo, BetaCP yönetim panelinden kurulan **modüllerin resmi kataloğudur**.

- Web sitesi: https://www.betacp.com
- Modül sayısı: **106** (sürümler `registry.json` içinde tutulur)

## Nasıl kurulur?

1. BetaCP yönetim panelinde **Modüller** sayfasını açın.
2. Kurmak istediğiniz modülün satırında **Kur** düğmesine basın. Panel paketi bu depodan indirir, SHA-256 özetini doğrular ve sunucuya yükler.
3. Modül ayarlarını girip **Aktif** yapın. Yeni sürüm yayımlandığında satırda **Güncelle** düğmesi çıkar; ayarlarınız korunur.

Aşağıdaki bağlantılardan paketi elle de indirebilirsiniz (`.zip`). Elle indirdiğiniz paketi panelden **Modül Yükle** ile yükleyin.

> **Durum sütunu:** *Hazır* = bağlayıcı yazıldı ve sahte-API testinden geçti (gerçek sağlayıcı hesabıyla henüz denenmedi); *Yazıldı (denenmedi)* = bağlayıcı yazıldı, sahte-API testi ve gerçek hesap denemesi yapılmadı; *Hazırlanıyor* = bağlayıcı henüz yazılmadı (etkinleştirilemez). **Standart** = BetaCP ile birlikte hazır gelir.

## İçindekiler
- [Ödeme Modülleri](#ödeme-modülleri) (27)
- [Alan Adı (Registrar) Modülleri](#alan-adı-registrar-modülleri) (22)
- [Sunucu ve Panel Modülleri](#sunucu-ve-panel-modülleri) (18)
- [SMS Modülleri](#sms-modülleri) (2)
- [E-Posta Modülleri](#e-posta-modülleri) (2)
- [Captcha Modülleri](#captcha-modülleri) (2)
- [Kur Modülleri](#kur-modülleri) (2)
- [Sahtekârlık Denetimi](#sahtekârlık-denetimi) (1)
- [Kimlik Doğrulama](#kimlik-doğrulama) (1)
- [Sosyal Giriş](#sosyal-giriş) (3)
- [Depolama ve Yedekleme](#depolama-ve-yedekleme) (5)
- [SSL Sertifika Ürünleri](#ssl-sertifika-ürünleri) (5)
- [IP ve Ağ Modülleri](#ip-ve-ağ-modülleri) (5)
- [Eklentiler](#eklentiler) (9)
- [İçe Aktarım](#içe-aktarım) (1)
- [E-Posta Pipe](#e-posta-pipe) (1)

## Ödeme Modülleri

Faturaların online tahsilatı: sanal POS, ödeme geçidi, havale ve kripto ödeme yöntemleri.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **2Checkout (Verifone)** | 2Checkout (Verifone) ödeme geçidi üzerinden müşteri faturalarının online tahsilatını sağlar. | 1.0.0 | Hazırlanıyor | [two-checkout-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/two-checkout-1.0.0.zip) |
| **Adyen** | Adyen Ödeme Bağlantısı ile kart ve yerel ödeme yöntemlerinde tahsilat; HMAC imzalı webhook ve iade. | 1.1.0 | Hazır | [adyen-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/adyen-1.1.0.zip) |
| **Akbank Sanal POS** | Akbank Sanal POS ile kart tahsilatı: Akbank'ın güvenli ödeme sayfası (PAY_HOSTING), HMAC-SHA512 imzalı geri dönüş. | 1.1.0 | Hazır | [akbank-pos-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/akbank-pos-1.1.0.zip) |
| **Authorize.Net** | Authorize.Net Accept Hosted ile kart tahsilatı: kart bilgisi Authorize.Net sayfasında girilir; imzalı webhook, API ile işlem doğrulama, iade/iptal. | 1.1.0 | Hazır | [authorize-net-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/authorize-net-1.1.0.zip) |
| **Braintree** | Braintree ödeme geçidi üzerinden müşteri faturalarının online tahsilatını sağlar. | 1.0.0 | Hazırlanıyor | [braintree-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/braintree-1.0.0.zip) |
| **Coinbase Commerce** | Coinbase Commerce ile kripto para tahsilatı: barındırılan ödeme sayfası, HMAC-SHA256 imzalı webhook (charge:confirmed). | 1.1.0 | Hazır | [coinbase-commerce-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/coinbase-commerce-1.1.0.zip) |
| **CoinGate** | CoinGate ile kripto para tahsilatı: barındırılan ödeme sayfası; geri dönüşte sipariş CoinGate API'sinden doğrulanır. | 1.1.0 | Hazır | [coingate-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/coingate-1.1.0.zip) |
| **Garanti BBVA Sanal POS** | Garanti BBVA Sanal POS (GVP, 3D_PAY) ile kart tahsilatı: kart formu tarayıcıdan doğrudan bankaya gönderilir, BetaCP sunucusuna uğramaz; imzalı geri dönüş. | 1.1.0 | Hazır | [garanti-bbva-pos-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/garanti-bbva-pos-1.1.0.zip) |
| **Havale / EFT** | Havale / EFT ödeme bildirimi ve yönetici onay modülü. | 2.0.0 | Standart · Hazır | [bank-transfer-2.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/bank-transfer-2.0.0.zip) |
| **İş Bankası Sanal POS** | İş Bankası Sanal POS ile kart tahsilatı (Nestpay 3D_PAY_HOSTING): kart bilgisi bankanın sayfasında girilir; SHA-512 imzalı geri dönüş. | 1.1.0 | Hazır | [isbank-pos-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/isbank-pos-1.1.0.zip) |
| **iyzico** | iyzico ödeme geçidi üzerinden müşteri faturalarının online tahsilatını sağlar. | 1.0.0 | Standart · Hazır | [iyzico-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/iyzico-1.0.0.zip) |
| **Mollie** | Mollie ile tahsilat (kart, iDEAL, Bancontact ve diğer yöntemler): Mollie ödeme sayfasına yönlendirme, webhook sonrası ödeme API'den doğrulanır; iade desteklenir. | 1.1.0 | Hazır | [mollie-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/mollie-1.1.0.zip) |
| **NOWPayments** | NOWPayments ile kripto para tahsilatı: barındırılan fatura sayfası, HMAC-SHA512 imzalı IPN ve API ile ödeme doğrulama. | 1.1.0 | Hazır | [nowpayments-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/nowpayments-1.1.0.zip) |
| **Ozan Business** | Ozan Business ödeme geçidi üzerinden müşteri faturalarının online tahsilatını sağlar. | 1.0.0 | Hazırlanıyor | [ozan-business-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ozan-business-1.0.0.zip) |
| **Paddle** | Paddle Billing ile tahsilat (Merchant of Record): işlem oluşturulur, müşteri Paddle ödeme sayfasına yönlenir, imzalı webhook sonrası işlem API'den doğrulanır; tam iade desteklenir. | 1.1.0 | Hazır | [paddle-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/paddle-1.1.0.zip) |
| **ParamPOS** | ParamPOS ile kredi/banka kartı (3D Secure) tahsilatı yapar; ödeme sonucu faturaya otomatik işlenir. | 1.0.0 | Hazırlanıyor | [parampos-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/parampos-1.0.0.zip) |
| **Paynet** | Paynet ödeme geçidi üzerinden müşteri faturalarının online tahsilatını sağlar. | 1.0.0 | Hazırlanıyor | [paynet-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/paynet-1.0.0.zip) |
| **PayPal** | PayPal (Orders v2) ile tahsilat: müşteri PayPal'da onaylar, webhook ile sonuç alınır ve ödeme yakalanır; imza PayPal API'siyle doğrulanır; iade desteklenir. | 1.1.0 | Hazır | [paypal-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/paypal-1.1.0.zip) |
| **PayTR** | PayTR iFrame/API sanal POS ödeme geçidi eklentisi. | 2.0.0 | Standart · Hazır | [paytr-2.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/paytr-2.0.0.zip) |
| **QNB Finansbank Nestpay** | QNB Finansbank Nestpay ile kart tahsilatı (Nestpay 3D_PAY_HOSTING): kart bilgisi bankanın sayfasında girilir; SHA-512 imzalı geri dönüş. | 1.1.0 | Hazır | [qnb-nestpay-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/qnb-nestpay-1.1.0.zip) |
| **Shopier** | Shopier ile kart tahsilatı: müşteri imzalı formla Shopier ödeme sayfasına gider; HMAC-SHA256 imzalı geri dönüş. | 1.1.0 | Hazır | [shopier-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/shopier-1.1.0.zip) |
| **Sipay** | Sipay ödeme geçidi üzerinden müşteri faturalarının online tahsilatını sağlar. | 1.0.0 | Hazırlanıyor | [sipay-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/sipay-1.0.0.zip) |
| **Square** | Square Ödeme Bağlantısı (Checkout) ile tahsilat: müşteri Square sayfasına yönlenir, imzalı webhook sonrası ödeme/sipariş API'den doğrulanır; iade desteklenir. | 1.1.0 | Hazır | [square-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/square-1.1.0.zip) |
| **Stripe** | Stripe ödeme geçidi üzerinden müşteri faturalarının online tahsilatını sağlar. | 1.0.0 | Standart · Hazır | [stripe-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/stripe-1.0.0.zip) |
| **Wise Business** | Wise Business ile uluslararası banka transferi ödemelerini alır ve faturayla eşleştirir. | 1.0.0 | Hazırlanıyor | [wise-business-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/wise-business-1.0.0.zip) |
| **Yapı Kredi Posnet** | Yapı Kredi Posnet ile kredi/banka kartı (3D Secure) tahsilatı yapar; ödeme sonucu faturaya otomatik işlenir. | 1.0.0 | Hazırlanıyor | [yapi-kredi-posnet-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/yapi-kredi-posnet-1.0.0.zip) |
| **Ziraat / Halkbank 3D POS** | Ziraat / Halkbank 3D POS ile kart tahsilatı (Nestpay 3D_PAY_HOSTING): kart bilgisi bankanın sayfasında girilir; SHA-512 imzalı geri dönüş. | 1.1.0 | Hazır | [ziraat-halkbank-3d-pos-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ziraat-halkbank-3d-pos-1.1.0.zip) |

## Alan Adı (Registrar) Modülleri

Alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini ilgili sağlayıcı üzerinden otomatikleştirir.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **Cloudflare Registrar** | Cloudflare Registrar üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [cloudflare-registrar-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cloudflare-registrar-1.0.0.zip) |
| **DomainNameAPI** | DomainNameAPI üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [domainnameapi-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/domainnameapi-1.0.0.zip) |
| **Dynadot** | Dynadot üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [dynadot-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/dynadot-1.0.0.zip) |
| **Enom** | Enom üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [enom-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/enom-1.0.0.zip) |
| **EuroDNS** | EuroDNS üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [eurodns-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/eurodns-1.0.0.zip) |
| **Gandi** | Gandi üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [gandi-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/gandi-1.0.0.zip) |
| **Global Registrar** | Global Registrar üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [global-registrar-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/global-registrar-1.0.0.zip) |
| **GoDaddy** | GoDaddy Domains API ile alan adı sorgulama, kayıt, yenileme, transfer, nameserver, kilit, WHOIS gizliliği ve EPP kodu. | 1.1.0 | Hazır | [godaddy-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/godaddy-1.1.0.zip) |
| **Internet.bs** | Internet.bs üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [internet-bs-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/internet-bs-1.0.0.zip) |
| **Metunic** | Metunic üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [metunic-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/metunic-1.0.0.zip) |
| **Namecheap** | Namecheap API ile alan adı sorgulama, kayıt, yenileme, transfer, nameserver, kayıt kilidi, WhoisGuard ve WHOIS. | 1.1.0 | Hazır | [namecheap-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/namecheap-1.1.0.zip) |
| **NameSilo** | NameSilo üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [namesilo-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/namesilo-1.0.0.zip) |
| **Netim** | Netim üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [netim-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/netim-1.0.0.zip) |
| **OnlineNIC** | OnlineNIC üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [onlinenic-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/onlinenic-1.0.0.zip) |
| **Openprovider** | Openprovider üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [openprovider-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/openprovider-1.0.0.zip) |
| **OpenSRS** | OpenSRS üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [opensrs-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/opensrs-1.0.0.zip) |
| **OVHcloud** | OVHcloud üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [ovhcloud-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ovhcloud-1.0.0.zip) |
| **Porkbun** | Porkbun üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [porkbun-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/porkbun-1.0.0.zip) |
| **ResellerClub** | ResellerClub üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [resellerclub-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/resellerclub-1.0.0.zip) |
| **Spaceship** | Spaceship üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [spaceship-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/spaceship-1.0.0.zip) |
| **TRABİS** | TRABİS üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [trabis-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/trabis-1.0.0.zip) |
| **Tucows** | Tucows üzerinden alan adı sorgulama, kayıt, transfer ve yenileme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [tucows-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/tucows-1.0.0.zip) |

## Sunucu ve Panel Modülleri

Hosting kontrol panelleri ile sanallaştırma/dedicated sunucu altyapılarında hesap açma, askıya alma ve silme işlemlerini otomatikleştirir.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **aaPanel** | aaPanel sunucusunda hosting hesabı açma, askıya alma, devam ettirme ve silme işlemlerini siparişe bağlı olarak otomatik yapar. | 1.0.0 | Hazırlanıyor | [aapanel-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/aapanel-1.0.0.zip) |
| **CloudPanel** | CloudPanel sunucusunda hosting hesabı açma, askıya alma, devam ettirme ve silme işlemlerini siparişe bağlı olarak otomatik yapar. | 1.0.0 | Hazırlanıyor | [cloudpanel-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cloudpanel-1.0.0.zip) |
| **cPanel & WHM** | cPanel/WHM üzerinde hosting hesabı açma, askıya alma, açma, silme, paket ve şifre değiştirme (WHM API 1). | 1.1.0 | Standart · Hazır | [cpanel-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cpanel-1.1.0.zip) |
| **CWP (Control Web Panel)** | CWP (Control Web Panel) sunucusunda hosting hesabı açma, askıya alma, devam ettirme ve silme işlemlerini siparişe bağlı olarak otomatik yapar. | 1.0.0 | Hazırlanıyor | [cwp-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cwp-1.0.0.zip) |
| **CyberPanel** | CyberPanel sunucusunda hosting hesabı açma, askıya alma, devam ettirme ve silme işlemlerini siparişe bağlı olarak otomatik yapar. | 1.0.0 | Hazırlanıyor | [cyberpanel-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cyberpanel-1.0.0.zip) |
| **Dell iDRAC / IPMI / KVM** | Dell iDRAC / IPMI / KVM üzerinde sanal/fiziksel sunucu oluşturma, açma-kapama, askıya alma ve silme işlemlerini otomatikleştirir. | 1.4.2 | Hazırlanıyor | [dell-idrac-1.4.2.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/dell-idrac-1.4.2.zip) |
| **DirectAdmin** | DirectAdmin üzerinde hosting hesabı açma, askıya alma, açma, silme, paket ve şifre değiştirme. | 1.1.0 | Standart · Hazır | [directadmin-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/directadmin-1.1.0.zip) |
| **FastPanel** | FastPanel sunucusunda hosting hesabı açma, askıya alma, devam ettirme ve silme işlemlerini siparişe bağlı olarak otomatik yapar. | 1.0.0 | Hazırlanıyor | [fastpanel-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/fastpanel-1.0.0.zip) |
| **HestiaCP** | HestiaCP üzerinde kullanıcı ve web alan adı açma, askıya alma, açma, silme, paket ve şifre değiştirme. | 1.1.0 | Yazıldı (denenmedi) | [hestiacp-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/hestiacp-1.1.0.zip) |
| **Hetzner Robot / Cloud** | Hetzner Robot / Cloud üzerinde sanal/fiziksel sunucu oluşturma, açma-kapama, askıya alma ve silme işlemlerini otomatikleştirir. | 1.3.5 | Hazırlanıyor | [hetzner-1.3.5.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/hetzner-1.3.5.zip) |
| **ISPConfig** | ISPConfig sunucusunda hosting hesabı açma, askıya alma, devam ettirme ve silme işlemlerini siparişe bağlı olarak otomatik yapar. | 1.0.0 | Hazırlanıyor | [ispconfig-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ispconfig-1.0.0.zip) |
| **Plesk** | Plesk üzerinde müşteri ve abonelik (hosting) açma, askıya alma, açma, silme, servis planı ve şifre değiştirme (REST API / CLI). | 1.1.0 | Standart · Hazır | [plesk-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/plesk-1.1.0.zip) |
| **Proxmox VE 8** | Proxmox VE 8 üzerinde sanal/fiziksel sunucu oluşturma, açma-kapama, askıya alma ve silme işlemlerini otomatikleştirir. | 2.0.0 | Standart · Hazır | [proxmox-ve-2.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/proxmox-ve-2.0.0.zip) |
| **Proxmox VE Datacenter** | Proxmox VE Datacenter üzerinde sanal/fiziksel sunucu oluşturma, açma-kapama, askıya alma ve silme işlemlerini otomatikleştirir. | 2.1.0 | Hazırlanıyor | [proxmox-ve-datacenter-2.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/proxmox-ve-datacenter-2.1.0.zip) |
| **SolusVM 2** | SolusVM 2 üzerinde sanal/fiziksel sunucu oluşturma, açma-kapama, askıya alma ve silme işlemlerini otomatikleştirir. | 2.0.1 | Hazırlanıyor | [solusvm-2.0.1.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/solusvm-2.0.1.zip) |
| **VMware ESXi** | VMware ESXi üzerinde sanal/fiziksel sunucu oluşturma, açma-kapama, askıya alma ve silme işlemlerini otomatikleştirir. | 1.8.0 | Hazırlanıyor | [vmware-esxi-1.8.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/vmware-esxi-1.8.0.zip) |
| **VMware vCenter** | VMware vCenter üzerinde sanal/fiziksel sunucu oluşturma, açma-kapama, askıya alma ve silme işlemlerini otomatikleştirir. | 1.0.0 | Hazırlanıyor | [vmware-vcenter-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/vmware-vcenter-1.0.0.zip) |
| **ZPanel** | ZPanel sunucusunda hosting hesabı açma, askıya alma, devam ettirme ve silme işlemlerini siparişe bağlı olarak otomatik yapar. | 1.0.0 | Hazırlanıyor | [zpanel-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/zpanel-1.0.0.zip) |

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

## Sahtekârlık Denetimi

Siparişlerde sahtekârlık riskini değerlendirir.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **MaxMind minFraud** | MaxMind minFraud ile yeni siparişlerde sahtekârlık riskini puanlar. | 1.0.0 | Hazırlanıyor | [maxmind-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/maxmind-1.0.0.zip) |

## Kimlik Doğrulama

İki adımlı doğrulama ve giriş güvenliği.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **TOTP 2FA** | TOTP 2FA ile iki adımlı doğrulama sağlar. | 1.0.0 | Standart · Hazır | [totp-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/totp-1.0.0.zip) |

## Sosyal Giriş

Üçüncü taraf hesaplarla oturum açma.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **Apple** | Apple hesabıyla tek tıkla giriş ve kayıt sağlar. | 1.0.0 | Hazırlanıyor | [apple-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/apple-1.0.0.zip) |
| **Google** | Google hesabıyla tek tıkla giriş ve kayıt sağlar. | 1.0.0 | Hazırlanıyor | [google-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/google-1.0.0.zip) |
| **Microsoft** | Microsoft hesabıyla tek tıkla giriş ve kayıt sağlar. | 1.0.0 | Hazırlanıyor | [microsoft-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/microsoft-1.0.0.zip) |

## Depolama ve Yedekleme

Yedeklerin bulut, FTP/SFTP ve yerel hedeflere alınması.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **Backblaze B2** | Backblaze B2 hedefine yedek alma ve geri yükleme desteği ekler. | 1.3.0 | Hazırlanıyor | [backblaze-b2-1.3.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/backblaze-b2-1.3.0.zip) |
| **S3 Depolama** | S3 Depolama hedefine yedek alma ve geri yükleme desteği ekler. | 1.0.0 | Hazırlanıyor | [s3-storage-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/s3-storage-1.0.0.zip) |
| **Uzak FTP / SFTP Yedekleme** | Uzak FTP / SFTP Yedekleme hedefine yedek alma ve geri yükleme desteği ekler. | 1.4.0 | Hazırlanıyor | [remote-backup-1.4.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/remote-backup-1.4.0.zip) |
| **Wasabi Cloud Storage** | Wasabi Cloud Storage hedefine yedek alma ve geri yükleme desteği ekler. | 1.2.1 | Hazırlanıyor | [wasabi-1.2.1.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/wasabi-1.2.1.zip) |
| **Yerel Yedekleme** | Yerel Yedekleme hedefine yedek alma ve geri yükleme desteği ekler. | 1.0.0 | Hazırlanıyor | [local-backup-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/local-backup-1.0.0.zip) |

## SSL Sertifika Ürünleri

Satılabilir SSL sertifikası sağlayıcıları.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **DigiCert CertCentral** | DigiCert CertCentral üzerinden SSL sertifikası siparişi ve yenilemesini yönetir. | 1.3.0 | Hazırlanıyor | [digicert-certcentral-1.3.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/digicert-certcentral-1.3.0.zip) |
| **GlobalSign SSL** | GlobalSign SSL üzerinden SSL sertifikası siparişi ve yenilemesini yönetir. | 1.2.0 | Hazırlanıyor | [globalsign-ssl-1.2.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/globalsign-ssl-1.2.0.zip) |
| **Sectigo SSL** | Sectigo SSL üzerinden SSL sertifikası siparişi ve yenilemesini yönetir. | 1.6.1 | Hazırlanıyor | [sectigo-ssl-1.6.1.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/sectigo-ssl-1.6.1.zip) |
| **SSL Sağlayıcı** | SSL Sağlayıcı üzerinden SSL sertifikası siparişi ve yenilemesini yönetir. | 1.0.0 | Hazırlanıyor | [ssl-provider-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ssl-provider-1.0.0.zip) |
| **ZeroSSL** | ZeroSSL üzerinden SSL sertifikası siparişi ve yenilemesini yönetir. | 1.1.4 | Hazırlanıyor | [zerossl-1.1.4.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/zerossl-1.1.4.zip) |

## IP ve Ağ Modülleri

IP havuzu, DNS/rDNS ve ağ yönetimi.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **Cloudflare DNS & WAF** | Cloudflare DNS & WAF ile IP/DNS yönetimi işlevini ekler. | 1.7.0 | Hazırlanıyor | [cloudflare-dns-1.7.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cloudflare-dns-1.7.0.zip) |
| **GeoIP Lookup** | GeoIP Lookup ile IP/DNS yönetimi işlevini ekler. | 1.0.0 | Hazırlanıyor | [geoip-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/geoip-1.0.0.zip) |
| **IPv4 / IPv6 Havuz Yöneticisi** | IPv4 / IPv6 Havuz Yöneticisi ile IP/DNS yönetimi işlevini ekler. | 1.4.0 | Hazırlanıyor | [ip-pool-1.4.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/ip-pool-1.4.0.zip) |
| **NetBox IPAM** | NetBox IPAM ile IP/DNS yönetimi işlevini ekler. | 1.1.0 | Hazırlanıyor | [netbox-ipam-1.1.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/netbox-ipam-1.1.0.zip) |
| **PowerDNS rDNS (PTR)** | PowerDNS rDNS (PTR) ile IP/DNS yönetimi işlevini ekler. | 1.2.3 | Hazırlanıyor | [powerdns-rdns-1.2.3.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/powerdns-rdns-1.2.3.zip) |

## Eklentiler

Panele ek işlevler kazandıran paketler.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **Bulut Yedekleme Bağlayıcı** | Bulut Yedekleme Bağlayıcı eklentisi panele ek işlev kazandırır. | 1.3.0 | Hazırlanıyor | [cloud-backup-1.3.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/cloud-backup-1.3.0.zip) |
| **e-Devlet Kimlik Doğrulama** | e-Devlet Kimlik Doğrulama eklentisi panele ek işlev kazandırır. | 1.0.0 | Hazırlanıyor | [edevlet-auth-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/edevlet-auth-1.0.0.zip) |
| **e-Fatura / e-Arşiv** | e-Fatura / e-Arşiv ile fatura ve muhasebe/e-belge süreçlerini entegre eder. | 1.0.0 | Hazırlanıyor | [einvoice-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/einvoice-1.0.0.zip) |
| **Google Analytics Köprü** | Google Analytics Köprü eklentisi panele ek işlev kazandırır. | 1.0.4 | Hazırlanıyor | [google-analytics-1.0.4.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/google-analytics-1.0.4.zip) |
| **Lisans Yönetimi** | Lisans Yönetimi ile yazılım ve panel lisanslarını üretir, doğrular ve yönetir. | 1.0.0 | Hazırlanıyor | [license-manager-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/license-manager-1.0.0.zip) |
| **Paraşüt** | Paraşüt ile fatura ve muhasebe/e-belge süreçlerini entegre eder. | 1.0.0 | Hazırlanıyor | [parasut-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/parasut-1.0.0.zip) |
| **Telegram Yönetici Uyarı** | Telegram Yönetici Uyarı ile bildirimleri mesajlaşma kanalına iletir. | 1.1.2 | Hazırlanıyor | [telegram-alerts-1.1.2.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/telegram-alerts-1.1.2.zip) |
| **UyumSoft API** | UyumSoft API ile fatura ve muhasebe/e-belge süreçlerini entegre eder. | 1.0.0 | Hazırlanıyor | [uyumsoft-api-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/uyumsoft-api-1.0.0.zip) |
| **WhatsApp Bildirimleri** | WhatsApp Bildirimleri ile bildirimleri mesajlaşma kanalına iletir. | 1.0.0 | Hazırlanıyor | [whatsapp-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/whatsapp-1.0.0.zip) |

## İçe Aktarım

Dış kaynaklardan veri aktarımı.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **CSV İçe Aktarım** | CSV İçe Aktarım ile dış kaynaklardan toplu veri aktarımı yapar. | 1.0.0 | Hazırlanıyor | [csv-import-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/csv-import-1.0.0.zip) |

## E-Posta Pipe

Gelen e-postaları destek taleplerine dönüştürür.

| Modül | Açıklama | Sürüm | Durum | İndir |
|---|---|---|---|---|
| **E-Posta Pipe** | E-Posta Pipe ile gelen e-postaları destek talebine dönüştürür. | 1.0.0 | Hazırlanıyor | [email-pipe-1.0.0.zip](https://github.com/betasoftyazilim/betacp/raw/main/dist/email-pipe-1.0.0.zip) |

## Güvenlik

Paketler yalnızca bu depodan, `registry.json` içindeki SHA-256 özetiyle doğrulanarak kurulur. Özet uyuşmazsa kurulum durdurulur.

---
© BetaCP · https://www.betacp.com
