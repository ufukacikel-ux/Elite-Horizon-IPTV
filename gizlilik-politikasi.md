# Gizlilik Politikası — Elite Horizon IPTV

[English](privacy-policy.md)

- **Uygulama:** Elite Horizon IPTV (`com.aistudio.elitehorizon.iptvkzm`)
- **Sürüm Kapsamı:** v52.0 ve sonrası
- **Veri Sorumlusu / Geliştirici:** Horizon Desing Software
- **İletişim E-postası:** ufukacikel@gmail.com
- **Yürürlük / Son Güncelleme:** 27 Aralık 2026

## 1. Kapsam ve Kendi İçeriğini Getir (BYO) Modeli

**Elite Horizon IPTV**, kullanıcıların yasal erişim hakkına sahip oldukları kendi IPTV çalma listelerini (**Xtream Codes API**, **M3U / M3U8** ve **Stalker Portal**) Android telefon, tablet, Android TV ve Android Auto (yalnızca ses) cihazlarında oynatmalarını sağlayan bir medya oynatıcı uygulamasıdır.

Uygulama **hiçbir TV kanalı, film, dizi, medya yayını veya içerik aboneliği sağlamaz, barındırmaz ve satmaz**. Kullanıcının eklediği çalma listeleri ve yayın kimlik bilgileri medya kataloğu olarak geliştirici sunucularına aktarılmaz.

## 2. İşlenen Veriler ve Kaynakları

### 2.1. Varsayılan Olarak Cihazda Yerel Saklanan Veriler

- **IPTV Sağlayıcı Bilgileri:** Kullanıcının eklediği sunucu adresleri, Xtream kullanıcı adı/parolası, Stalker MAC adresi ve erişim belirteçleri (cihaz üzerinde Android Keystore AES-256-GCM ile şifrelenir).
- **Profiller ve Ebeveyn Kontrolü:** Kullanıcı profilleri, Çocuk Modu ayarları, günlük ekran süresi sınırları ve sürümlemeli `PBKDF2-HMAC-SHA256` ile özetlenmiş (hash + salt) PIN verileri. PIN kodları asla düz metin saklanmaz.
- **Kullanım ve Tercih Verileri:** Favoriler, izleme geçmişi, kaldığın yerden devam konumları, arama geçmişi, EPG yayın hatırlatmaları, uygulama özel dizinine indirilen çevrimdışı VOD dosyaları ve oynatıcı ayarları.

### 2.2. Kararlılık ve Tanılama Verileri (İsteğe Bağlı, Varsayılan Olarak Kapalı)

Bu veriler yalnızca siz **Ayarlar → Tanılama ve hata raporları** seçeneğini açarsanız toplanır. Seçenek varsayılan olarak kapalıdır, istediğiniz an tekrar kapatabilirsiniz; kapalıyken Firebase'e çökme raporu veya kullanım istatistiği gönderilmez. Açıkken, uygulama çökmelerini gidermek ve kararlılığı izlemek amacıyla Google Firebase servisleri kullanılır:
- **Firebase Crashlytics:** Uygulama çökmeleri ve kritik hatalarda yığın izi (stack trace), cihaz üreticisi/modeli, Android sürümü, API seviyesi, boş/toplam RAM miktarı ve Crashlytics Kurulum UUID'si işlenir.
- **Firebase Analytics:** Ekran geçişleri ve içerik barındırmayan temel etkileşim olayları (ör. PiP moduna geçiş, sesli arama sorgu karakter uzunluğu) Firebase Uygulama Örneği Kimliği (App Instance ID) ile işlenir.
- **Reklam Kimliği Kullanılmaması:** Uygulama reklam içermez. Google Play dağıtımında `AD_ID` ve `ACCESS_ADSERVICES_*` izinleri manifestten kaldırılmıştır.

### 2.3. İsteğe Bağlı Özellikler ve Kullanıcı Bağlantılı Üçüncü Taraflar

- **Kullanıcının IPTV Sağlayıcıları:** Yayın, katalog ve EPG istekleri doğrudan cihazınız ile tanımladığınız IPTV sunucusu arasında gerçekleşir.
- **Google Drive Bulut Eşitleme (Tamamen İsteğe Bağlı):** Kullanıcı kendi isteğiyle Google hesabını bağlarsa, yalnızca en dar `https://www.googleapis.com/auth/drive.appdata` OAuth 2.0 kapsamı kullanılarak uygulama yedekleri doğrudan kullanıcının **kendi özel Google Drive `appDataFolder`** alanına kaydedilir. Kişisel Google Drive belgelerinize erişilmez ve geliştiriciye ait hiçbir bulut senkronizasyon sunucusu kullanılmaz. Hesap adı ve e-posta adresi yalnızca bağlı hesabı uygulama içinde göstermek için cihazda tutulur, geliştiriciye gönderilmez.
- **Drive Yedeğinin İçeriği ve Korunması:** Yedekte favoriler, izleme geçmişi, ayarlar ve eklediğiniz IPTV kaynakları (sunucu adresi, kullanıcı adı, parola, MAC adresi) bulunur. IPTV kaynakları `AES-256-GCM` ile şifrelenir. Eşitleme parolası belirlemezseniz şifre çözme anahtarı da aynı yedeğe eklenir; bu durumda yedeği Google hesabınızın güvenliği korur ve aynı hesapla giriş yapmak listelerinizi geri getirmeye yeter. Ayarlardan kendi parolanızı belirlerseniz anahtar yedeğe yazılmaz ve kaynaklar yalnızca bu parolayla açılır.
- **Trakt.tv ve Simkl (İsteğe Bağlı):** Kullanıcı OAuth ile hesabını bağlarsa izleme ilerlemesi ve izleme listesi güncellemeleri ilgili platforma iletilir.
- **TMDB ve OpenSubtitles (İsteğe Bağlı):** Afiş/açıklama veya altyazı eşleştirmesi istendiğinde içerik başlığı veya dosya özeti HTTPS üzerinden ilgili servise sorgulanır.
- **Dosya Seçimi, Kamera ve Mikrofon:** Yerel M3U ve altyazı seçimi geniş galeri izni (`READ_MEDIA_VIDEO` kullanılmaz) olmadan Android Sistem Dosya Seçicisi (SAF `GetContent`) ile yapılır. `CAMERA` yalnızca anlık QR kod taramada cihaz içinde kullanılır; `RECORD_AUDIO` yalnızca kullanıcı sesli arama düğmesine bastığında sistem konuşma tanıma servisine sorgu iletmek için kullanılır.
- **Google Cast ve DLNA:** Kullanıcı yerel ağdaki bir alıcıya yayın aktardığında akış adresi ve başlık bilgisi seçilen yerel cihaza iletilir.

## 3. Verilerin İşlenme Amaçları

- **Uygulama İşlevselliği:** Kullanıcının eklediği medya kaynaklarını oynatmak, EPG zaman çizelgesini sunmak, çevrimdışı indirmeleri ve profil/ebeveyn kontrollerini yönetmek.
- **Analitik ve Kararlılık:** Çökme (crash), donma (ANR) ve oynatma hatalarını tespit edip düzeltmek.
- **Güvenlik:** Kimlik bilgilerini donanımsal anahtarlıkta şifrelemek ve yedekleme bütünlüğünü doğrulamak.
- **Kullanıcı İstekli Eşitleme:** Yalnızca kullanıcının açıkça bağladığı üçüncü taraf hesaplarla senkronizasyon sağlamak.

Verileriniz hiçbir koşulda **satılmaz** ve üçüncü taraf reklam hedeflemesi için **paylaşılmaz**.

## 4. Veri Güvenliği ve Saklama

- **Android Keystore Şifreleme:** Hassas kimlik bilgileri cihaz üzerinde `AES-256-GCM` ile korunur.
- **Ağ Güvenliği:** TMDB, Trakt, Simkl, OpenSubtitles, Google API'leri ve DoH sağlayıcıları `network_security_config` ile zorunlu **HTTPS/TLS** kullanır.
- **Şifreli Yedekleme:** Otomatik işletim sistemi bulut yedeği kapalıdır (`android:allowBackup="false"`). Dışa aktarılan `.iptvbackup` dosyaları `AES-256-GCM` ve `PBKDF2-HMAC-SHA256` (100.000 iterasyon) ile şifrelenir.
- **Log Maskeleme:** Tanılama günlüklerinde parola, token, MAC adresi ve hassas URL parametreleri maskelenir.

## 5. Veri Silme ve Hesap Kontrolleri

- **Cihaz İçi Tüm Verileri Silme:** Uygulama içinden **Ayarlar → Güvenlik → Tüm Hassas Verileri Sıfırla** seçeneğiyle veya Android sistem ayarlarından **Uygulamalar → Elite Horizon IPTV → Depolama → Verileri Temizle** adımıyla (ya da uygulamayı kaldırarak) tüm yerel veritabanı, şifreli kimlik bilgileri, profiller ve geçmiş kalıcı olarak silinir.
- **Google Drive Uygulama Yedeğini Silme:** Google Drive eşitlemesi bağlandıysa uygulama içinden **Ayarlar → Google Drive Bulut Eşitleme → Uygulama Bulut Yedeğini Sil** seçeneğiyle (yerel verilerinize ve kişisel Drive dosyalarınıza dokunmadan) yalnızca `appDataFolder` yedeklerini silebilir, **Google Hesabı Bağlantısını Kes** ile oturumu ayırabilir veya Google Drive ayarlarınızdan (*Ayarlar → Uygulamaları Yönet → Elite Horizon IPTV → Gizli uygulama verilerini sil*) kaldırabilirsiniz.
- **Üçüncü Taraf Bağlantıları:** Trakt ve Simkl erişim yetkileri uygulama içinden veya ilgili platformların hesap güvenliği sayfalarından istediğiniz an iptal edilebilir.
- **Geliştirici Sunucusunda Hesap Bulunmaması:** Elite Horizon IPTV geliştiriciye ait sunucularda kullanıcı hesabı oluşturmaz ve kullanıcı veritabanı barındırmaz. Gizlilik haklarınızla ilgili her türlü talep için **ufukacikel@gmail.com** adresine başvurabilirsiniz.

## 6. Çocukların Gizliliği

Elite Horizon IPTV 18 yaş ve üzeri genel/yetişkin kullanıcı kitlesine yönelik bir medya oynatıcı aracıdır; çocuklara yönelik tasarlanmamıştır. Uygulamadaki yerel **Çocuk Modu** ve **Ebeveyn PIN** özellikleri yalnızca yetişkin cihaz sahibinin hane içi erişimi sınırlandırmasına yardımcı olmak içindir.

## 7. Kullanıcı Hakları ve İletişim

6698 sayılı KVKK, AB GDPR ve yürürlükteki veri koruma mevzuatı kapsamındaki bilgi alma, düzeltme, silme ve itiraz haklarınız için **ufukacikel@gmail.com** adresinden veri sorumlusu (**Horizon Desing Software**) ile iletişime geçebilirsiniz.
