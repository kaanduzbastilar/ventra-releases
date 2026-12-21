# Ventra

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Sürümler](https://github.com/kaanduzbastilar/ventra-releases/releases) · [Hata bildir veya özellik öner](https://github.com/kaanduzbastilar/ventra-releases/issues/new/choose)

LCD'li fan ekranları için canlı temalar, GIF'ler ve sıcaklık göstergeleri. Windows için tek dosya, kurulum yok.

**[Son sürümü indir](https://github.com/kaanduzbastilar/ventra-releases/releases/latest)**

<img src="assets/themes.png" width="780" alt="Örnek değerlerle çizilmiş hazır temalar" />

## Windows x64'e kurulum

1. Sürümler sayfasından adı `windows_x64.zip` ile biten dosyayı indirip aç.
2. Jungle Leopard programını kapat, `Ventra.exe` dosyasını çalıştır. Ekranı aynı anda tek program kullanabilir.
3. CPU sıcaklığı ve anakart fan hızları için **Yönetici olarak aç** düğmesine bas.

Uygulama imzasız olduğu için Windows SmartScreen uyarı gösterebilir.

## Desteklenen ekranlar

Tek cihazla denendi: Jungle Leopard 1.5 inç 360×360 LCD fan ekranı (USB `33C3:7792`, firmware 4.6). Diğer modeller çalışabilir ama denenmedi.

## Kullanım

- **Panel**: CPU, GPU ve bellek, ekranın canlı önizlemesi ve tema galerisi.
- **GIF / video koy** kendi dosyanı ekrana koyar. **Giphy** araması için [developers.giphy.com](https://developers.giphy.com/dashboard/) adresinden alacağın ücretsiz anahtar gerekir.
- **Tema Editörü**: yazı, değer, gösterge, resim ve efektlerle tema hazırla. Yazılar kayabilir, neon gibi yanabilir, bozulabilir, daktilo gibi yazılabilir veya ekranın çevresinde dönebilir.
- **Ayarlar**: vurgu rengi, uyku modu ve ekranın açılışta ve beklemede kendi oynattığı animasyonlar. Yeni animasyon fabrika çıkışının yerine geçer, Ventra eskisini geri yükleyemez.

Ventra anakart fanlarının hızını gösterir ama değiştirmez. Hız ayarı BIOS'tan yapılır.

## Gizlilik

Ayarlar ve temalar `%APPDATA%\Ventra` klasöründe kalır. Ventra açılışta bu sayfadan yeni sürüme, üreticinin herkese açık listesinden firmware sürümüne bakar. İkisi de **Ayarlar**'dan kapatılabilir. Giphy'ye yalnızca kullandığında arama kelimen ve anahtarın gider.

## İndirdiğin dosyayı doğrula

Dosyanın SHA-256 değerini sürümdeki `SHA256SUMS.txt` satırıyla karşılaştır. `Get-FileHash .\dosya.zip -Algorithm SHA256` komutunda örnek adın yerine indirdiğin dosyayı yaz.

Bağımsız bir yazılımdır, Jungle Leopard veya GIPHY ile bağlantısı yoktur. Bu depo indirme ve destek içindir.
