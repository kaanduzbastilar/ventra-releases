# Ventra

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Sürümler](https://github.com/kaanduzbastilar/ventra-releases/releases) · [Hata bildir veya özellik öner](https://github.com/kaanduzbastilar/ventra-releases/issues/new/choose)

LCD'li fan ekranları için hızlı ve hafif Windows uygulaması: canlı sensör temaları, GIF ve videolar, birden çok fanda senkron animasyonlar ve tema editörü. Tek dosya, kurulum yok, tepside yaklaşık 80 MB bellek.

**[Son sürümü indir](https://github.com/kaanduzbastilar/ventra-releases/releases/latest)**

<img src="assets/themes.png" width="780" alt="Örnek değerlerle çizilmiş hazır temalar" />

## Özellikler

- **Canlı temalar:** CPU ve GPU sıcaklığı, yükü, gücü ve frekansı, bellek, fan hızı ve saat fan ekranında, saniyede 60 kareye kadar. 3D ve parçacık efektli 40'tan fazla hazır tema.
- **GIF ve video:** kendi dosyanı ekrana koy ya da Giphy'de ara. Birden çok fanda tek GIF ekranlara bölünüp senkron oynar; ya da her fana ayrı GIF koyup aynı anda veya sırayla oynat.
- **Müzik:** bilgisayarın sesine göre oynayan çubuk, halka veya dalga; çalan şarkının adı, sanatçısı, kapağı ve müzikle akan sözleri. Ses kaydedilmez.
- **Ekran yansıtma:** bilgisayar ekranını fan ekranında göster; yakınlaştır, kırp ya da fareyi izlet.
- **Tema editörü:** yazı, değer, halka, çubuk, grafik, resim ve efektler. Yazılar kayabilir, neon gibi yanabilir, bozulabilir, daktilo gibi yazılabilir ya da ekranın çevresinde dönebilir. Temalar dışa aktarılıp paylaşılabilir.
- **Ekran hafızası:** ekranın açılışta ve Ventra kapalıyken kendi oynattığı klibi seç.
- **Ekran başına ayar:** her ekranın parlaklığı, döndürmesi ve teması ayrı; istediğin ekranı tek başına kapat.
- **Uyku modu:** Windows kilitlenince ya da boşta kalınca ekranlar kapanır.
- **Güncelleme:** Ventra bu sayfaya bakar ve kendini güncelleyebilir; her indirme kurulmadan önce SHA-256 ile doğrulanır.
- **Türkçe ve İngilizce:** Windows diline uyar; Ayarlar → Görünüm'den değiştirilebilir.

## Windows x64'e kurulum

1. [Sürümler](https://github.com/kaanduzbastilar/ventra-releases/releases/latest) sayfasından adı `windows_x64.zip` ile biten dosyayı indirip aç.
2. Jungle Leopard programını kapat, `Ventra.exe`'yi çalıştır. Ekranı aynı anda tek program kullanabilir; Ventra orijinal programı senin yerine kapatabilir.
3. İlk açılışta Ventra **kurulmayı** önerir: Program Files'a kopyalanır, Başlat menüsüne ve masaüstüne kısayol eklenir, Windows'un *Yüklü uygulamalar* listesinden kaldırılabilir. İstersen kurmadan kullanabilir ya da sonra Ayarlar → Başlangıç'tan kurabilirsin.
4. CPU sıcaklığı ve anakart fan hızları için panelde bir kez **Yönetici izni ver**'e bas. Ventra bundan sonra UAC sormadan hep yönetici olarak açılır.

Uygulama imzasız olduğu için Windows SmartScreen uyarı gösterebilir (Ek bilgi → Yine de çalıştır).

## Desteklenen cihazlar

| Cihaz | USB | Durum |
|---|---|---|
| Jungle Leopard Interstellar V4 LCD fan (1,5", 360×360) | `33C3:7792` | **Tam destek**, her gün kullanılıyor (firmware 4.6) |
| Jungle Leopard fan / ARGB denetleyici | `1A86:8040`–`8044` (ayrıca `A012`, `AA12`) | Fan eğrisi ve kanal kanal hız. RGB efektleri ve RPM okuma henüz yok |
| Jungle Leopard 5,5", 6,67", 9,16" ve 11,88" kasa ekranları | `33C3:7788`, `33C3:7814` | Fan LCD'siyle aynı protokol, gerçek cihazda **denenmedi** |
| HID ekranlar, sıvı soğutucu, klavye | | Tanınır, sürücüsü henüz yok |

Denenmemiş bir cihazın mı var? Cihazlar → **Tanı kaydı** dosyasıyla [bildirim aç](https://github.com/kaanduzbastilar/ventra-releases/issues/new/choose), desteği birlikte doğrulayalım.

Anakart fanları (CPU_FAN, SYS_FAN) panelde görünür; hızlarını BIOS (Smart Fan) ya da anakartın kendi programı ayarlar.

## Firmware

Ventra ekranın firmware sürümünü gösterir, üretici yenisini yayınlayınca haber verir. **Güncelle** resmi dosyayı üreticinin sunucusundan indirir; eksiksiz, sağlam ve tam senin ekran modelin için olduğunu denetleyip yazar. Yukarıdaki gibi TXW818 ekranlarda orijinal program gerekmez. Değiştirilmiş firmware asla yazılmaz. Diğer ekran ailelerinde **Orijinal programla güncelle** ekranı bırakır, Jungle Leopard programını açar, onu kapatınca ekranı geri alır.

## Gizlilik

Ayarlar ve temalar `%APPDATA%\Ventra` klasöründe kalır. Ventra yeni sürüm için bu sayfaya, firmware için üreticinin herkese açık listesine bakar; senin ya da bilgisayarınla ilgili hiçbir bilgi gönderilmez, ikisi de Ayarlar'dan kapatılabilir. Giphy araması anahtar gerektirmeden çalışır; Giphy'ye yalnızca kullandığında arama kelimen gider. Şarkı sözleri lrclib.net'ten gelir: şarkı adı, sanatçı ve süre yalnızca söz gösteren bir tema açıkken oraya gönderilir.

## İndirdiğin dosyayı doğrula

Zip'in SHA-256 değerini sürümdeki `SHA256SUMS.txt` satırıyla karşılaştır:

```powershell
Get-FileHash .\Ventra_X.Y.Z_windows_x64.zip -Algorithm SHA256
```

Bağımsız bir yazılımdır, Jungle Leopard veya GIPHY ile bağlantısı yoktur. Bu depo indirme ve destek içindir.
