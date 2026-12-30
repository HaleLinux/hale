# Hale

*[English](../README.md)*

Hale, masaüstü ve dizüstü bilgisayarlar için bir Linux. Ne istediğini kendi sözlerinle yazarsın, yardımcın Memo yapar.
Sisteme dokunan bir iş olduğunda ise önce sana sorulur; hem de hiçbir programın senin yerine onay veremeyeceği bir ekranda.

*Hale*, ayın çevresindeki ışık halkasıdır. Logo da yardımcının durumu da aynı halkadır: her şey yolundaysa kapalıdır, seni
bekleyen bir şey varsa açılır.

![Tan, Hale'nin kendi masaüstü: solda işlerin, gökyüzünde günün halkası](../pictures/tan.webp)

Nasıl görüneceğini kurarken seçersin, sonra tek tıkla değiştirirsin:

| | |
|---|---|
| ![Ada: üstte çubuk, altta uygulamalar](../pictures/ada.webp) **Ada**, Mac'ten geliyorsan | ![Pano: Başlat düğmesi, görev çubuğu, masaüstünde simgeler](../pictures/pano.webp) **Pano**, Windows'tan geliyorsan |

## Farkı ne?

* **Yabancılık çekmeyeceğin bir masaüstü.** Tan, Ada ve Pano; her birinin gecesi ve gündüzü var. İstediğin kadar da kendi
  tasarımını saklarsın: [Hale'yi kendine göre yapmak](docs/design.md).
* **Her şey tek alandan.** Meta tuşuna bas, yazmaya başla: uygulama, dosya, ayar ya da Memo'ya bir cümle.
* **Önce soran bir yardımcı.** Memo uygulama kurmayı, ses ve ekran ayarını kendi halleder. Hizmetler, güvenlik duvarı ve
  güncelleme için Enter'ı iki saniye basılı tutarsın; geri alınamayan işler için parolanı yazarsın. Ayrıntısı:
  [Memo ve diğer yardımcılar](docs/memo.md).
* **Bütün olarak güncellenen bir sistem.** Yeni sürüm arka planda hazırlanır, yeniden başlatınca devreye girer. Önceki sürüm
  bilgisayarda kalır; dönmek tek adımdır.
* **Terminal şart değil.** İyi bir terminali var (Alacritty ve fish), ama günlük kullanımda hiçbir şey onu gerektirmez.

| | |
|---|---|
| ![Gece görünümünde komut alanı](../pictures/desktop-night-field.webp) Komut alanı, gece görünümü | ![Bronz onay ekranı](../pictures/approval.webp) Onay ekranı |
| ![Kurulumun özet sayfası](../pictures/installer-summary.webp) Kurulumdan önceki son sayfa | ![Hale Merkezi her şeyin yolunda olduğunu söylüyor](../pictures/hale-merkezi.webp) Hale Merkezi |

Sistem Türkçe ve İngilizce konuşur.

## Sürüm

**1.0 beta.** Güncellemeler imzalıdır ve kendiliğinden gelir: [Güncellemeler ve imza](docs/updates.md). Her sürümde nelerin
değiştiği [Releases](https://github.com/HaleLinux/image/releases) sayfasında. Kurmadan önce dosyalarını yedekle.

## Ne ister?

| | en az | önerilen |
|---|---|---|
| Bellek | 4 GB | 8 GB |
| Disk | 30 GB | uygulamaların ve dosyaların için daha fazlası |
| İşlemci | 64 bit, Intel ya da AMD (x86-64) | |

UEFI ile, Secure Boot açıkken ve eski bilgisayarlarda BIOS ile açılır. Yapay zekâ modelini kendi bilgisayarında çalıştırmak
istersen en az 8 GB bellek gerekir; istemezsen Memo internetteki bir modeli kullanır.

## Belgeler

| | |
|---|---|
| [Kurulum](docs/install.md) | kurulum ortamları, kurulumun sayfaları, Windows'un yanına kurmak, şifreleme |
| [Hale'yi kullanmak](docs/use.md) | komut alanı, yan panel, Akış, onay ekranı, Hale Merkezi, önceki sürüme dönmek |
| [Hale'yi kendine göre yapmak](docs/design.md) | üç masaüstü, söyleyerek, resim göstererek, kendi tasarımını saklamak, varsayılana dönüş |
| [Küçük uygulamalar](docs/apps.md) | Aktar, Yer Aç, Yedek, İlk Adımlar |
| [Memo ve diğer yardımcılar](docs/memo.md) | neler yapabilirler, kim karar verir, yazdıkların nereye gider |
| [Güncellemeler ve imza](docs/updates.md) | yeni sürüm nasıl gelir, nasıl imzalanır |
| [Sorular ve sorunlar](docs/faq.md) | kısa yanıtlar |
| [Mimari](docs/architecture.md) | parçalar ve birbirleriyle nasıl konuştukları |
| [Derleme](docs/building.md) | kaynak koddan imaja ve kurulum ortamına |
| [Testler](docs/testing.md) | neyin nasıl denendiği |
| [Güvenlik](SECURITY.md) | nasıl korunduğu, nerede korumadığı, açık bildirmek |
| [Katkı](CONTRIBUTING.md) | burada nasıl çalışıldığı |

## Depolar

Bu depoda yalnızca belgeler var. Kod, konusuna göre ayrı depolarda durur; her depo kendi başına derlenir ve denenir.

| Depo | Ne işe yarar? |
|---|---|
| [image](https://github.com/HaleLinux/image) | sistemin tarifi: Fedora'nın imaj tabanı ve özenle seçilmiş bir Plasma |
| [core](https://github.com/HaleLinux/core) | hizmetler: `haled`, `hale-session`, ilk açılış, `hale` komutu; parçalar arasındaki sözleşme de burada |
| [desktop](https://github.com/HaleLinux/desktop) | masaüstleri: gökyüzü, şerit, uygulama çubuğu, komut alanı, Akış, takvim; pencere çerçevesi ve Ayarlar |
| [theme](https://github.com/HaleLinux/theme) | renkler, pencere çerçeveleri, kilit ve çıkış ekranları, KDE ayarları |
| [brand](https://github.com/HaleLinux/brand) | görsel kurallar, logo, simgeler, duvar kâğıtları, yazı tipi, sesler |
| [ui](https://github.com/HaleLinux/ui) | Hale'nin kendi ekranlarının çizim takımı; onay ekranı, giriş ekranı, parola penceresi |
| [design](https://github.com/HaleLinux/design) | kişinin tasarımı: uygular, güncellemelerde korur, geri alır |
| [apps](https://github.com/HaleLinux/apps) | Aktar, Yer Aç, Yedek, İlk Adımlar |
| [center](https://github.com/HaleLinux/center) | Hale Merkezi: durum, güncellemeler, Memo'nun yetkisi, geçmiş, rapor |
| [boot](https://github.com/HaleLinux/boot) | açılış ekranı, disk parolası, açılış menüsü |
| [terminal](https://github.com/HaleLinux/terminal) | Hale için ayarlanmış Alacritty ve fish |
| [memo-package](https://github.com/HaleLinux/memo-package) | Memo'yu imaja yerleştirir |
| [guard](https://github.com/HaleLinux/guard) | yardımcıyı çekirdeğin içinden izler |
| [installer](https://github.com/HaleLinux/installer) | kurulum programı: işi yapan motor ve ekranlar |
| [iso](https://github.com/HaleLinux/iso) | kurulum ortamı |
| [tooling](https://github.com/HaleLinux/tooling) | derleme makinesi, deneme makineleri |
| [agents](https://github.com/HaleLinux/agents) | yapay zekâ yardımcıları Hale üzerinde nasıl çalışır: kurallar, son durum, sürüm çıkarma |

Depoların hepsi herkese açık.

## Lisans

Kod GPL-3.0-or-later, belgeler ve görseller CC BY-SA 4.0. Memo ayrı bir projedir ve AGPL-3.0-or-later ile dağıtılır. Ayrıntılar ve tam metinler: [LICENSE.md](LICENSE.md).
