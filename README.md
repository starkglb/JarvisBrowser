# JarvisBrowser

![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square&logo=windows)
![Engine](https://img.shields.io/badge/Engine-Chromium%20WebView2-E63946?style=flat-square)
![Version](https://img.shields.io/badge/Release-v2.0.0-E63946?style=flat-square)

**JarvisBrowser**, Windows için **.NET 10**, **C# WinForms** ve **Chromium (WebView2)** altyapısıyla geliştirilmiş; **düşük RAM tüketimi**, **yüksek hız**, **gizlilik** ve **tamamen özgün modern arayüz** odaklı yeni nesil bir web tarayıcısıdır.

---

## Öne Çıkan Özellikler

### Özgün Arayüz & Tasarım
- **Çerçevesiz Modern Pencere:** Windows 11/10 yuvarlak köşe desteği, tek satırda sekme çubuğu, sol ince hızlı araç çubuğu ve animasyonlu açılış ekranı.
- **Stark Renk Paleti & Otomatik Sistem Teması:** Klasik Koyu ve Açık tema; **Mark Kırmızısı**, **Arc Mavisi**, **Reaktör Altını** ve **Titanyum Gümüş** vurgu seçenekleri. Windows sistem temasını otomatik algılar ve tüm web sitelerini buna göre Koyu/Açık modda açar.
- **Akıllı Adres Çubuğu (Omnibox):** Odak kaybetmeyen anlık otomatik tamamlama, site izinleri penceresi, yakınlaştırma rozeti, reklam kalkanı ve yer imi yıldızı.
- **GPU Hızlandırmalı Dahili Sayfalar:** Modern HTML5/CSS3/JS ile tasarlanmış `browser://newtab`, `browser://settings`, `browser://downloads`, `browser://history` ve `browser://bookmarks` sayfaları.

### Hız, Bellek Tasarrufu & Gizlilik
- **Agresif Sekme Uyutma (Tab Sleeping):** Arka planda pasif kalan sekmeleri `TrySuspendAsync` ile dondurur, tıklandığında anında uyandırır.
- **Canlı RAM Göstergesi & Tek Tık Temizlik:** Üst çubukta gerçek özel bellek (`PrivateMemorySize`) tüketimini gösterir ve tek tıkla pasif sekmeleri uyutup belleği temizler.
- **Yerleşik Reklam & Takipçi Engelleyici:** Bilinen reklam ve izleyici ağlarını istek aşamasında engeller; site bazlı beyaz liste (whitelist) ve `Do Not Track (DNT: 1)` desteği sunar.
- **Gerçek Gizli Pencere:** Geçmiş, çerez ve form verisi tutmayan izole geçici profil (`Ctrl+Shift+N`).
- **Geniş Site Uyumluluğu:** Kick, Twitch, YouTube ve Google servisleri için tam Chrome User-Agent & Client Hints uyumluluğu.

### Yerleşik Jarvis DevTools (F12)
- Tarayıcıya özel olarak sıfırdan geliştirilmiş, **Alt / Sağ** konumlandırılabilir geliştirici paneli:
  - **Elements:** Canlı DOM ağacı ve arama.
  - **Console:** Gerçek zamanlı log/hata yakalama ve canlı JavaScript çalıştırıcı (REPL).
  - **Network:** Canlı HTTP/HTTPS istek tablosu, durum kodu, boyut, süre ve tür filtreleri.
  - **Storage:** `Cookies`, `localStorage` ve `sessionStorage` görüntüleme/silme.
  - **Performance:** JS Heap, DOM düğümü, Layout ve gerçek zamanlı RAM metrikleri.

### Otomatik Güncelleme & Modern Kurulum
- **Chrome / Brave Tarzı Kurulum (`JarvisBrowserSetup.exe`):** Yönetici izni (UAC) gerektirmez, eksikse WebView2 Runtime'ı otomatik kurar.
- **Otomatik GitHub Güncelleme:** Yeni sürüm yayınlandığında açılışta otomatik günceller; tarayıcı açıksa bildirim şeridiyle tek tıkta günceller.

---

## Kurulum

1. [Releases](https://github.com/KULLANICI_ADIN/JarvisBrowser/releases/latest) sayfasından **`JarvisBrowserSetup.exe`** dosyasını indirin.
2. Dosyaya çift tıklayıp **Kurulumu Başlat** butonuna basın.
3. Kurulum tamamlandığında **JarvisBrowser** otomatik olarak açılacaktır.

---

## Klavye Kısayolları

| Kısayol | İşlev |
| :--- | :--- |
| `Ctrl + T` | Yeni sekme |
| `Ctrl + W` | Sekmeyi kapat |
| `Ctrl + Shift + T` | Kapatılan sekmeyi geri aç |
| `Ctrl + N` / `Ctrl + Shift + N` | Yeni pencere / Gizli pencere |
| `Ctrl + L` / `Alt + D` | Adres çubuğuna odaklan |
| `Ctrl + F` | Sayfada bul |
| `Ctrl + H` / `Ctrl + J` | Geçmiş / İndirmeler |
| `Ctrl + D` / `Ctrl + Shift + B` | Yer imi ekle / Yer imleri çubuğu |
| `Ctrl + Shift + A` | Açık sekmelerde ara |
| `Ctrl + ,` | Ayarlar |
| `F11` | Tam ekran |
| `F12` / `Ctrl + Shift + I` | Jarvis DevTools |

---

## Kaynaktan Derleme

**Gereksinimler:** Windows 10/11 (64-bit), [.NET 10 SDK](https://dotnet.microsoft.com/)

```powershell
git clone https://github.com/KULLANICI_ADIN/JarvisBrowser.git
cd JarvisBrowser
dotnet build JarvisBrowser\JarvisBrowser.csproj -c Release
