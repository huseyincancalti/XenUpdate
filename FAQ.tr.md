# SSS

**XenUpdate'i çalıştırmak için ne gerekiyor?**
Windows 11 ve uygulama güncellemeleri için `winget`; Windows 10'da denenmedi. .NET çalışma zamanı zip'in içinde, başka bir şey kurman gerekmiyor: zip'i aç ve `XenUpdate.exe` dosyasını çalıştır.

**Windows "Windows protected your PC" diyor. Ne yapmalıyım?**
"More info → Run anyway" seçeneğini kullan. Kaynak kodu bu repoda.

**Neden yönetici izni istiyor?**
Sürücü ve Windows güncellemesi kurmak ve geri yükleme noktası oluşturmak için gerekli, bu yüzden XenUpdate açılırken izin ister.

**Uygulama güncellemeleri "Could not start winget" diyor. Nasıl düzeltirim?**
Microsoft Store'daki "App Installer" paketinin kurulu ve güncel olduğunu kontrol et; `winget` onunla gelir.

**Ekran kartı sürücümü ya da BIOS'u kendisi kurar mı?**
Hayır. Bunlar için donanımını algılar ve rehberlerde elle yapılacak adımları gösterir.

**Ayarlar ve günlükler nerede?**
Ayarlar `%APPDATA%\XenUpdate\settings.json` dosyasında, günlükler `%APPDATA%\XenUpdate\logs` klasöründe.

**XenUpdate'i nasıl güncellerim?**
Yeni sürüm çıkınca haber verir ve sürüm sayfasını açar. XenUpdate'i kapat, yeni zip'i indirip aç.

**Ücretsiz mi?**
Evet, MIT lisanslı.
