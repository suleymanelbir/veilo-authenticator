<p align="center">
  <img src="docs/og.png" alt="Veilo Authenticator" width="100%">
</p>

<h1 align="center">Veilo Authenticator</h1>

<p align="center">
  <b>Kod ekranda. Anahtar asla.</b><br>
  Anahtarları telefonun güvenli donanımında duran, internetsiz çalışan Android iki adımlı doğrulama uygulaması.
</p>

<p align="center">
  <a href="README.md">🇬🇧 English</a> · <b>🇹🇷 Türkçe</b>
</p>

<p align="center">
  <img alt="Sürüm" src="https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.5.14-1E3A8A">
  <img alt="Android" src="https://img.shields.io/badge/Android-11%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Ağ" src="https://img.shields.io/badge/internet-yok-16A34A">
  <img alt="Durum" src="https://img.shields.io/badge/Google%20Play-kapal%C4%B1%20test-F59E0B?logo=googleplay&logoColor=white">
  <img alt="Lisans" src="https://img.shields.io/badge/lisans-Apache%202.0-blue">
</p>

<p align="center">
  <a href="https://auth.veilo.tr">Web sitesi</a> ·
  <a href="#-ekranlar">Ekranlar</a> ·
  <a href="#-özellikler">Özellikler</a> ·
  <a href="#-anahtarlarınız-nasıl-korunur">Güvenlik</a> ·
  <a href="#-belgeler">Belgeler</a> ·
  <a href="#-yol-haritası">Yol haritası</a>
</p>

---

## 💡 Neden bir doğrulayıcı daha?

Çoğu doğrulayıcı, iki adımlı doğrulama anahtarlarını sıradan uygulama deposunda tutar ve bir bulut hesabına eşitler.
Veilo Authenticator tersini yapar:

| | Tipik doğrulayıcı | **Veilo Authenticator** |
|---|---|---|
| Anahtar nerede durur | Uygulama deposu / bulut | **StrongBox ya da TEE güvenli donanımı** |
| İnternet erişimi | Eşitleme için gerekli | **Yok** (izin uygulamadan çıkarıldı) |
| Hesap / üyelik | Çoğu zaman gerekli | **Yok** |
| Anahtarı telefondan kopyalamak | Mümkün | Cihaza bağlı hesaplarda **imkânsız** |
| Yeni telefona geçiş | Firmanın bulutu üzerinden | İki telefon arasında **şifreli QR zinciri** ya da şifreli dosya |
| Uygulamayı açmak | İsteğe bağlı kilit | Keystore'un zorladığı **biyometri ya da cihaz PIN'i** |

---

## 📱 Ekranlar

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/img/telefon-1-hesaplar-tr.webp" width="220"><br><sub><b>Hesaplar</b><br>Dokununca göster, kendiliğinden gizle, geri sayım</sub></td>
    <td align="center" width="33%"><img src="docs/img/telefon-2-giris-onayi.webp" width="220"><br><sub><b>Giriş onayı</b><br>Sayı eşleştirme (Kurumsal sürüm)</sub></td>
    <td align="center" width="33%"><img src="docs/img/telefon-3-kurumsal-kayit.webp" width="220"><br><sub><b>Kurumsal kayıt</b><br>Veilo Gateway QR (Kurumsal sürüm)</sub></td>
  </tr>
</table>

---

## ✨ Özellikler

<table>
<tr><td width="50%" valign="top">

### 🔑 Kodlar
- **TOTP** (RFC 6238) ve **HOTP** (RFC 4226)
- SHA-1 / SHA-256 / SHA-512, 6–8 hane, özel süreler
- `otpauth://` QR kodunu tarayarak ya da anahtarı yazarak ekleme
- Arama, gruplar, sabitlenmiş favoriler
- Kod değişmeden önce geri sayım sarıdan kırmızıya döner

</td><td width="50%" valign="top">

### 🛡️ Koruma
- Anahtarlar **StrongBox / TEE** içinde; her hesapta hangisi olduğu görünür
- Her anahtar **güçlü biyometri ya da cihaz kilidi** ister (Keystore zorlar)
- Kopyalanan kod hassas işaretlenir, **30 sn sonra panodan silinir**
- Ekrandan çıkınca kilitlenir; **ekran görüntüsü ve kayıt engelli**
- Root, değiştirilmiş sistem ya da bağlı hata ayıklayıcıda uyarır

</td></tr>
<tr><td valign="top">

### 🔄 Taşıma ve yedek
- Şifreli QR zinciriyle **telefondan telefona aktarım** (P-256 ECDH + HKDF + AES-256-GCM); bulut yok
- **Şifreli yedek dosyası** (Argon2id + AES-256-GCM)
- QR kodlu **yazdırılabilir PDF** yedek
- **Google Authenticator, Microsoft Authenticator, Aegis**'ten içe aktarma

</td><td valign="top">

### 🏢 Kurumlar için
- **MDM yönetilen yapılandırma:** cihaza bağlı anahtarı zorunlu kılma, dışa/içe aktarmayı ve taşımayı kapatma, root'lu cihazı engelleme
- Veilo Gateway ile **Kurumsal sürüm:** sayı eşleştirmeli onay, donanım anahtarı tasdiki, RADIUS/VPN, merkezden kayıt ve iptal
- Diller: **Türkçe, İngilizce, Arapça**

</td></tr>
</table>

---

## 🔐 Anahtarlarınız nasıl korunur

Her hesap iki saklama biçiminden birini seçer:

```mermaid
flowchart TB
  QR["QR kodu / anahtar girişi"] --> CHOICE{"Saklama biçimi"}
  CHOICE -- "Bu cihaza bağlı" --> HW["Android Keystore'a dışa<br>aktarılamaz HMAC anahtarı olarak<br>alınır (StrongBox → TEE)"]
  HW --> CODE1["Kod güvenli donanımın<br>içinde hesaplanır"]
  CHOICE -- "Yedeklenebilir" --> ENC["Anahtar, Keystore'daki<br>AES-256-GCM anahtarıyla şifrelenir"]
  ENC --> CODE2["Yalnız kod hesaplanırken<br>bellekte çözülür"]
  ENC --> BK["Şifreli yedek / QR aktarım"]
  GATE["Biyometri ya da cihaz PIN'i<br>(son 2 dakika içinde)"] -.-> HW
  GATE -.-> ENC
```

| Biçim | Kod nerede hesaplanır | Yedeklenir / taşınır mı | Uygun olduğu hesap |
|---|---|---|---|
| **Bu cihaza bağlı** | Güvenli donanımda; anahtar uygulama belleğine hiç dönmez | ❌ Hayır, bilerek | Kritik hesaplar (banka, e-posta, yönetici) |
| **Yedeklenebilir** | Uygulama belleğinde, kısa süre | ✅ Şifreli dosya ya da QR aktarım | Gündelik hesaplar |

**Neye karşı korumaz** (açıkça): kodu kendi elinizle yazdığınız oltalama siteleri, tamamen ele geçirilmiş (root'lu/istismar edilmiş) işletim sistemi, doğrulayan sunucudaki anahtar kopyası ve zayıf yedek parolası. Cihazın ekran kilidini kaldırmak bütün donanım anahtarlarını siler.

<details>
<summary><b>İzinler</b></summary>

| İzin | Neden |
|---|---|
| `CAMERA` | QR kodu taramak |
| ~~`INTERNET`~~ | Herkese açık sürümün birleşik manifest'inden **çıkarıldı**. Android bulut yedeği ve cihazdan cihaza aktarım da kapalı. |

Ağ erişimi yalnız ayrı Kurumsal sürümde var; o da kurumun kendi Veilo Gateway sunucusuyla konuşmak için.

</details>

---

## 📚 Belgeler

| Belge | İçerik |
|---|---|
| 🛡️ [Güvenlik değerlendirmesi](docs/SECURITY-ASSESSMENT.md) | İç güvenlik incelemesi: mimari, tehdit modeli, saldırı yüzeyi, 11 güvenlik katmanı, bulgular (kritik / yüksek yok) |
| 🔬 [Kriptografi tasarımı](docs/pentest/CRYPTO-DESIGN.md) | Anahtar hiyerarşisi, yedek ve aktarım protokolleri |
| 🎯 [Sızma testi kapsamı](docs/pentest/SCOPE.md) | Bağımsız sızma testi için hazırlanan kapsam |
| 🔁 [Tekrarlanabilir derleme](docs/REPRODUCIBLE-BUILDS.md) | Bir sürümün kaynak koduyla aynı olduğunu doğrulama |
| 🏢 [Yönetici kılavuzu](docs/ADMIN-GUIDE.tr.md) · [EN](docs/ADMIN-GUIDE.md) | MDM yönetilen yapılandırma anahtarları ve politikalar |
| 🔒 [Gizlilik politikası](https://auth.veilo.tr/privacy.html) · [Kurumsal](https://auth.veilo.tr/privacy-enterprise.html) | Veri toplanmaz; hiçbir şey telefondan çıkmaz |

> Herkese açık uygulamanın kaynak kodu yeniden düzenleniyor ve bu depoda tekrar yayımlanacak. Depo şu an web sitesini (`docs/`, [auth.veilo.tr](https://auth.veilo.tr) adresinde yayında) ve belgeleri barındırıyor.

---

## 🧱 Teknik altyapı

| Alan | Teknoloji |
|---|---|
| Dil / arayüz | Kotlin, Jetpack Compose, Material 3 |
| Anahtar deposu | Android Keystore: StrongBox, TEE, `setUserAuthenticationParameters` |
| OTP çekirdeği | Saf Kotlin/JVM modülü, RFC 4226 / 6238 test vektörleriyle sınanır |
| Yedek | Argon2id + AES-256-GCM |
| Aktarım | QR zinciri üzerinden P-256 ECDH + HKDF-SHA-256 + AES-256-GCM |
| En düşük Android | 11 (API 30): Keystore anahtarının "güçlü biyometri ya da cihaz kilidi" isteyebildiği ilk sürüm |
| Hedef | API 36 |

```text
core/   Saf Kotlin: OTP algoritmaları, Base32, otpauth:// ayrıştırma, yedek kabı + içeriği (birim testli)
app/    Android uygulaması: security/ (Keystore, biyometri) · data/ (hesaplar, yedek) · ui/ (Compose)
```

---

## 🗺️ Yol haritası

| Sürüm | Konu | Durum |
|---|---|---|
| **v0.1** | Çevrimdışı doğrulayıcı: OTP çekirdeği, donanım anahtarları, biyometrik kilit, şifreli yedek | ✅ Yayımlandı |
| **v0.2** | Geçiş ve cila: Google / Microsoft / Aegis içe aktarma, PDF yedek, Arapça, güvenlik raporu | ✅ Yayımlandı |
| **v0.3** | Bulutsuz eşitleme: QR zinciriyle aktarım, şifreli üst veri, tekrarlanabilir derleme | 🧪 Kapalı test |
| **v0.4** | Kurumsal temel: MDM yönetilen yapılandırma, politika durumu | 🧪 Testte |
| **v0.5** | Kurumsal bağlantı: Veilo Gateway kaydı, tasdik, sayı eşleştirme, RADIUS | 🧪 Cihazda doğrulandı |
| **v0.6** | Passkey (FIDO2), iOS uygulaması, yalnız görüntüleyen masaüstü uygulaması | 📝 Planlandı |

Açık kalanlar: bağımsız üçüncü taraf sızma testi, Managed Google Play kaydı.

---

## 🧩 Veilo ekosisteminin parçası

| Ürün | Ne yapar |
|---|---|
| [**Veilo**](https://veilo.tr) | Kurumun kendi sunucusunda, uçtan uca şifreli kurumsal mesajlaşma |
| [**Voltbox**](https://volt.veilo.tr) | Sunucunun parolayı hiç görmediği kurumsal parola ve sır kasası |
| [**Veilo Gateway**](https://gateway.veilo.tr) | Kurum içi MFA sunucusu: telefonda onay, donanım anahtarı, RADIUS/VPN |
| **Veilo Authenticator** | Bu uygulama: bireysel, çevrimdışı, ücretsiz |

Veilo Enterprise ve Veilo Gateway ticari ürünlerdir.

---

## 🐞 Güvenlik açığı bildirimi

Açık ayrıntılarını herkese açık bir issue'ya yazmayın. Teknik ayrıntı içermeyen "Güvenlik iletişim talebi" başlıklı bir issue açın; size gizli bir kanal bildirilir. Bildirime uygulama sürümünü, cihaz modelini ve Android sürümünü ekleyin.

## 📄 Lisans

[Apache License 2.0](LICENSE)
