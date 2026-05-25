# CoffeeTruck Website

CoffeeTruck için hazırlanmış modern, görsel ağırlıklı ve mobil uyumlu bir tanıtım web sitesidir. Proje; markanın kahve kültürünü, menüsünü, kahve koleksiyonunu, konumunu ve iletişim bilgilerini sade ama premium bir arayüzle sunmak için tasarlanmıştır.

Site tamamen statik yapıdadır. HTML, CSS ve küçük JavaScript etkileşimleriyle geliştirilmiştir; herhangi bir backend, veritabanı veya kurulum gerektirmez.

## Proje Amacı

Bu web sitesi, CoffeeTruck markasının dijital vitrinini oluşturmak için hazırlandı. Kullanıcıların siteye girdiklerinde markayı hızlıca tanıması, menüyü incelemesi, kahve çeşitlerini görmesi ve işletmenin konum/iletişim bilgilerine kolayca ulaşması hedeflendi.

Tasarım dili koyu arka plan, güçlü görseller, büyük tipografi ve sıcak vurgu renkleri üzerine kuruldu. Böylece kahve markasına uygun, şık ve dikkat çekici bir atmosfer oluşturuldu.

## Öne Çıkan Özellikler

- Video arka planlı etkileyici ana sayfa
- Mobil, tablet ve masaüstü ekranlara uyumlu responsive tasarım
- Açılır/kapanır kategori yapısına sahip menü sayfası
- Filtrelenebilir kahve koleksiyonu sayfası
- Google Maps gömülü adres ve iletişim bölümü
- Marka hikayesini anlatan hakkımızda sayfası
- Görsel odaklı galeri ve ürün kartları
- Koyu tema ve kahve tonlarıyla premium görünüm
- Ek kurulum gerektirmeyen statik dosya yapısı

## Mobil Uyumluluk

Site farklı ekran boyutlarında rahat kullanılacak şekilde düzenlendi. Mobil görünümde menü, kartlar, görseller ve metin alanları tek sütunlu yapıya geçerek daha okunabilir hale gelir.

Responsive yapı sayesinde:

- Navigasyon bağlantıları küçük ekranlarda alt alta ve ortalanmış şekilde görünür.
- Ana sayfa başlığı ve açıklama metinleri mobil ekrana uygun boyutlara iner.
- Menü kategorileri masaüstünde çok sütunlu, mobilde tek sütunlu görünür.
- Ürün kartları ve galeri görselleri mobilde taşma yapmadan ekran genişliğine uyum sağlar.
- Butonlar ve fiyat alanları dokunmatik kullanım için daha rahat hale gelir.
- Adres/iletişim sayfasındaki harita ve bilgiler mobilde alt alta sıralanır.

Bu sayede site hem telefonda hızlı incelenebilen bir menü gibi, hem de masaüstünde güçlü bir marka sunumu gibi çalışır.

## Sayfa Yapısı

### `index.html`

Ana sayfadır. Video arka planlı hero bölümü, marka mesajı, öne çıkan ürünler ve galeri alanı içerir. Kullanıcıyı menü sayfasına yönlendiren ana aksiyon butonu bulunur.

### `hakkimizda.html`

CoffeeTruck ekibini ve marka hikayesini anlatır. Büyük metin alanı, premium görsel düzeni ve kısa marka mesajlarıyla kurumsal bir tanıtım sayfası gibi tasarlanmıştır.

### `menu.html`

Ürün kategorilerinin listelendiği ana menü sayfasıdır. Her kategori görsel bir kartla sunulur. Kullanıcı kategori başlığına veya görsele tıklayarak ürün listesini açıp kapatabilir.

### `ckahveler.html`

Paket kahve ve özel kahve koleksiyonunun gösterildiği ürün sayfasıdır. Kullanıcılar kahveleri "Tüm Kahveler", "Single Origin", "Espresso Blend" ve "Hediyelik" filtreleriyle inceleyebilir.

### `adres-iletisim.html`

İşletmenin adres, telefon, Instagram ve çalışma saati bilgilerini içerir. Sayfada gömülü Google Maps alanı ve harita yönlendirme bağlantısı bulunur.

## Kullanılan Teknolojiler

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts
- Google Maps Embed

## Dosya Yapısı

```text
.
├── index.html
├── hakkimizda.html
├── menu.html
├── ckahveler.html
├── adres-iletisim.html
├── style.css
├── menu.css
├── ckahveler.css
├── video.mp4
├── *.jpg
└── README.md
```

## Çalıştırma

Projeyi yerelde görüntülemek için `index.html` dosyasını tarayıcıda açmanız yeterlidir.

İsterseniz basit bir yerel sunucu ile de çalıştırabilirsiniz:

```bash
python -m http.server 5500
```

Ardından tarayıcıda şu adresi açabilirsiniz:

```text
http://localhost:5500
```

## GitHub'a Yükleme Notu

Projede `.gitignore` dosyası bulunur. Bu dosya `.vscode/`, `.vs/` ve işletim sistemi tarafından oluşturulabilecek gereksiz dosyaların GitHub'a eklenmesini engeller.

`.vscode` veya `.vs` klasörleri proje için zorunlu değildir. Bunlar editör ayarlarıdır; GitHub'a eklenmemesi daha temiz olur.

## Görsel Kullanımı

Projede yer alan bazı ekstra fotoğraflar örnek amaçlı eklenmiştir. Bu görseller sayfa düzenini, kart yapılarını, galeri alanlarını ve menü bölümlerini göstermek için kullanılmıştır.

Bu nedenle projedeki tüm görseller nihai marka görseli veya gerçek ürün fotoğrafı olarak değerlendirilmemelidir. İhtiyaç halinde bu alanlar işletmenin güncel ve resmi görselleriyle kolayca değiştirilebilir.

## Not

Bu proje portföy ve tanıtım amacıyla paylaşılabilir. Marka adı, görseller, menü içerikleri ve iletişim bilgileri CoffeeTruck projesi için hazırlanmıştır.
