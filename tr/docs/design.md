# Hale'yi kendine göre yapmak

*[English](../../docs/design.md) · [Genel bakış](../README.md)*

## Üç masaüstü

Birini kurarken seçersin, istediğin zaman değiştirirsin: Hale Merkezi, *Temalar*, tek tık. Her birinin açık ve koyu hâli, kendi
duvar kâğıtları var.

| | |
|---|---|
| **Tan** | Hale'nin kendi masaüstü; seçim yapmazsan bu gelir. Yandaki şeritte işlerin, uygulamaların, Memo ve saat durur; gün, gökyüzünde bir halka olarak ilerler. |
| **Ada** | Mac'ten gelenler için: üstte bir çubuk, altta uygulamalar, çubuğun ortasında da çalan şarkıyı ve Memo'nun ne yaptığını gösteren bir ada. |
| **Pano** | Windows'tan gelenler için: *Başlat* düğmesi, görev çubuğu, sağ altta saat, masaüstünde simgeler. |

Pencereler, simgeler, *Ayarlar* ve Hale'nin kendi uygulamaları da onunla birlikte değişir. Dosyaların ve uygulamaların olduğu gibi
kalır; Firefox gibi başkalarının uygulamaları kendi simgesini korur.

**Denemek zarar vermez.** Küçük bir çubuk *Bunu kullan* mı, *Geri dön* mü diye sorar. Önceki masaüstün, kendi yaptığın bütün
değişikliklerle birlikte saklanır ve tek tıkla geri gelir.

**Hale'yi 1.0'dan önce kurduysan** güncelleme masaüstüne dokunmaz. Seninki listede *Ufuk* adıyla durur; yenilerin geldiğini
bir kez bildirimle öğrenirsin.

## Geri kalanı değiştirmek

Renkler, pencereler, terminal, yazı tipleri ve kısayollar için ayar aramazsın. Ne istediğini söylersin.

## Söyleyerek

Komut alanına ya da yan panele yaz:

* "saatin yanında tarih de olsun"
* "daha sıcak renkler istiyorum, terminal de uysun"
* "tarayıcı Meta+B ile açılsın"

## Resim göstererek

Beğendiğin bir masaüstünün ekran görüntüsünü yan panele (**Meta+M**) yapıştır ya da sürükle, "buna benzet" de. Memo resmin renklerini,
çubuklarını ve pencerelerini okur, Hale'de karşılığı olanı uygular. Resmi görebilen bir model gerekir. Sonuç birebir kopya olmaz;
yapılamayan kısmı Memo söyler.

## Hazır tasarımlar

Hale Merkezi'nin *Temalar* sayfasında hepsi bir aradadır: **Senin tasarımların**, **Hale'nin temaları** (yukarıdaki masaüstleri) ve
**Renk seç**: Lavanta, Plak, Kağıt, Cam, Fosfor, Kutup, Gün batımı ve Nane. Bu renkler *Ufuk* masaüstünündür.

Memo ile yaptığın bir tasarımı beğenince *Bu tasarımı kaydet*'e basıp ad verirsin. Artık o da ötekiler gibi bir tık uzağındadır.

## Geri dönmek

* **Son değişikliği:** "geri al" de ya da *Temalar* sayfasındaki listeden seç.
* **Her şeyi:** Hale Merkezi, *Temalar*, varsayılana dön. Önce neyin gideceğini gösterir, sonra ayrı bir düğmeyi basılı tutmanı ister.
  Bunun bir kısayolu yoktur, yanlışlıkla olmasın diye. Hemen ardından bundan da vazgeçebilirsin.

## Güncellemeler tasarımını bozmaz

Hale yalnızca senin seçtiklerini saklar. Yeni sürüm gelince seçtiklerin olduğu gibi kalır, dokunmadıkların yeni sürümün haline geçer.

## Neler kaldırılamaz

Bazı parçaların görünüşü değişir ama kendileri gitmez: halka ve komut alanı, yan panel, Akış, ağ, ses ve pil simgeleri, ayarlar
ve varsayılana dönüş. Yazılar okunmayacak kadar soluk ya da küçük olamaz. Onay ekranı hiçbir tasarımla değişmez; onu her zaman
tanıyabilmelisin.

## Yapılamayanlar

* Pencere köşelerinin yuvarlaklığı serbestçe seçilemez.
* Pencere kenarları tek renktir, renk geçişi olmaz.
* Pencereler kendiliğinden yan yana dizilmez.
* Açık duran bir düzenleyici, yazı renklerini yeniden açılınca değiştirir.
