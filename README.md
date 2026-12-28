<div align="center">

# 🌍 Coğrafya Tahmin

**Dünyayı kürenin üzerinde keşfet: ülkeyi bul, başkentini bil.**

[![Oyna](https://img.shields.io/badge/▶_OYNA-cografya--tahmin-2c7a5b?style=for-the-badge)](https://bigdanthel.github.io/cografya-tahmin/)

[![Canlı site](https://img.shields.io/badge/canlı_site-bigdanthel.github.io%2Fcografya--tahmin-2c7a5b)](https://bigdanthel.github.io/cografya-tahmin/)
![Türkçe](https://img.shields.io/badge/dil-Türkçe-e30a17)
![Ülke](https://img.shields.io/badge/soru_havuzu-194_ülke-1f6feb)
![Teknoloji](https://img.shields.io/badge/React_·_TypeScript_·_Canvas_·_Vite-20232a)

</div>

---

## 🎮 Oyna

**[bigdanthel.github.io/cografya-tahmin](https://bigdanthel.github.io/cografya-tahmin/)**

Tarayıcıda açılır, kurulum gerektirmez. Türkçe, tamamen çevrimdışı çalışan bir
dünya küresi oyunu: ülkeleri kürenin üzerinde bul, başkentlerini tahmin et,
bayrakları tanı.

> **Masaüstü tarayıcılar için tasarlandı** (Chrome, Safari, Firefox).

## ✨ Neler var?

- **9 farklı oyun modu** — klasik ülke bulmadan serbest yazmalı başkent
  sorusuna, bayrak tanımadan süreli hıza kadar.
- **Gerçek 3B küre** — sürükleyerek döndür, imlecin altına yakınlaş.
- **Zengin ülke verisi** — 201 küratörlü ülke kaydı, 194 ülkelik soru havuzu;
  başkentler, kıtalar, komşuluklar, zorluk seviyeleri ve bayraklar.
- **Adil puanlama** — her ülkenin tıklanabilir merkez noktası özenle seçildi;
  komşu ülkeye tıklamak da kısmi puan kazandırır.
- **Öğrenme döngüsü** — istatistikler, zayıf ülkelerden çalışma, rehber gezinti
  ve günlük ülke serisi.
- **Kıta filtresi** — turları istediğin kıtaya daralt.
- **Kurulum yok, sunucu yok** — tüm oyun tarayıcıda çalışır.

## 🕹️ Modlar

| Mod | Tur | Ne yapar? |
| --- | :---: | --- |
| **Kolay** | 10 | Ülke adı verilir, kürede bulursun; ardından başkentini 5 şıktan seçersin |
| **Uzman** | 10 | Ülke adı verilir, başkentini serbestçe yazarsın; yakın yazımlar kısmi puan alır |
| **Başkentten Bul** | 10 | Başkentin adı verilir, ülkeyi kürede bulursun |
| **Bayrağı Bul** | 10 | Bayrak gösterilir, ülkeyi kürede bulursun |
| **Bayrağı Tanı** | 10 | Ülkeyi kürede bulur, ardından 5 bayraktan doğru olanı seçersin |
| **Körlük** | 8 | Ülke adı yok; ipuçları kademeli açılır ve her ipucu puandan düşer |
| **Süreli Hız** | 20 | 60 saniyede bulabildiğin kadar ülkeyi bulursun |
| **Günün Ülkesi** | 1 | Her gün herkese aynı ülke; günlük seri takip edilir |
| **En Kısa Yol** | 8 | İki uç ülke arasındaki komşuluk zincirini uçtan uca yazarsın |

### Nasıl oynanır?

1. Bir mod seç.
2. Küreyi sürükleyerek döndür, tekerlekle yakınlaştır.
3. Ülkeye tıkla ve **Onayla**.
4. Başkent (veya moda göre bayrak) sorusunu cevapla.

Klavye: `Enter` onaylar, `Esc` tıklamayı iptal eder.

## 💡 Mod ipuçları

- **Körlük:** İpuçları sırayla açılır; ilki (kıta) bedavadır. Konum, yaklaşık
  alan, başkent, komşular ve son olarak ülkenin adı puandan düşer.
- **En Kısa Yol:** Her adım, önceki ülkenin komşusu olmalı ve hedefe tam bir
  adım yaklaşmalıdır. Aynı uzunluktaki tüm rotalar kabul edilir.
- **Rehber Gezinti:** Yarışmasız serbest keşif; tıkladığın ülkenin adı, başkenti,
  kıtası, yüzölçümü ve bayrağı görünür.
- **İstatistikler:** Her turdan sonra ülke bazlı doğruluğun kaydedilir; zayıf
  olduğun ülkelerden özel tur başlatabilirsin.

## 🏗️ Teknik özet

| Katman | Tercih |
| --- | --- |
| Arayüz | React 19 + TypeScript |
| Çizim | HTML Canvas + d3-geo projeksiyonları |
| Derleme | Vite 8 |
| Geometri | Natural Earth 110m + 50m hibrit TopoJSON |
| Bayraklar | [flag-icons](https://github.com/lipis/flag-icons) SVG |
| Barındırma | GitHub Pages (statik, sunucusuz) |
| Veri | `world-atlas` / Natural Earth (kamu malı) |

Küre çizimi 110m geometriyle hızlı kalır; yakınlaştıkça 50m detay devreye girer.
Mikro devletler 50m verisinden seçilir. Böylece hem akıcı bir küre hem de
küçük ülkelerde doğru tıklama elde edilir.

## 📌 Bu depo hakkında

Bu depo, oyunun **herkese açık yayın deposudur**; `gh-pages` dalı yalnızca
derlenmiş site dosyalarını ve bu tanıtım sayfasını içerir. Oyunun kaynak kodu
ayrı özel depoda tutulur.

- **Canlı oyun:** <https://bigdanthel.github.io/cografya-tahmin/>
- **Kaynak:** özel depo (`bigdanthel/cografya-tahmin-kod`)

## 📄 Lisans ve kaynaklar

- **Kod:** özgür kullanım.
- **Coğrafi veriler:** [Natural Earth](https://www.naturalearthdata.com/) (public domain).
- **Bayraklar:** [flag-icons](https://github.com/lipis/flag-icons) (MIT).

<div align="center">

**[▶ Oyunu aç](https://bigdanthel.github.io/cografya-tahmin/)**

</div>
