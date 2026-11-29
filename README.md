# Bal Şifa – Çok Mağazalı E-Ticaret Platformu

## Proje Hakkında

Bal Şifa, farklı mağazaların bal ürünlerini sergileyebildiği ve kullanıcıların bu ürünleri inceleyebildiği PHP ve MySQL tabanlı bir e-ticaret uygulamasıdır.

Proje kapsamında kullanıcı, mağaza sahibi ve yönetici olmak üzere farklı kullanıcı rolleri için ayrı işlevler geliştirilmiştir. Üyelik sistemi, mağaza yönetimi, ürün listeleme, sepet işlemleri ve sipariş takibi gibi temel e-ticaret özellikleri bulunmaktadır.

## Özellikler

### Kullanıcı İşlemleri
- Üye olma ve giriş yapma
- Ürünleri listeleme ve arama
- Ürün detaylarını görüntüleme
- Sepete ürün ekleme ve çıkarma
- Sipariş ve kargo durumunu görüntüleme
- Ürün ve mağazalara yorum yapma
- Profil ve adres bilgilerini güncelleme
- İletişim formu üzerinden mesaj gönderme

### Mağaza Yönetimi
- Yeni mağaza oluşturma
- Mağaza adı, profil ve banner görsellerini düzenleme
- Ürün ekleme, güncelleme ve silme
- Ürün fiyatı, stok ve açıklama bilgilerini yönetme
- Gelen siparişleri görüntüleme
- Siparişlerin kargo durumunu güncelleme

### Yönetici Paneli
- Ana sayfa slider görsellerini yönetme
- Sosyal medya ve alt bilgi bağlantılarını düzenleme
- İletişim mesajlarını görüntüleme ve silme
- Yönetici hesap bilgilerini güncelleme

## Kullanılan Teknolojiler

| Teknoloji | Kullanım Alanı |
|---|---|
| PHP | Sunucu taraflı uygulama geliştirme |
| MySQL | Veritabanı yönetimi |
| HTML5 | Sayfa yapısı |
| CSS3 | Görsel tasarım |
| JavaScript | İstemci taraflı işlemler |
| Bootstrap | Arayüz ve responsive tasarım |

## Proje Yapısı

```text
balsifa-web/
│
├── admin/          # Yönetici paneli
├── magaza/         # Mağaza ve satıcı işlemleri
├── member/         # Üyelik ve giriş işlemleri
├── site/           # Kullanıcı arayüzü ve işlemleri
├── source/         # CSS, JavaScript ve ortak dosyalar
├── index.php       # Ana sayfa
└── yc196502005.sql # Veritabanı dosyası
```

## Veritabanı

Projede MySQL kullanılmıştır. Veritabanı dosyası (`yc196502005.sql`) temel tablo yapılarını ve başlangıç verilerini içermektedir.

Veritabanında kullanıcılar, mağazalar, ürünler, sepet kayıtları, kargo durumları, yorumlar, iletişim mesajları ve yönetici bilgileri gibi veriler tutulmaktadır.

## Kurulum

1. Bilgisayarınıza XAMPP veya benzeri bir PHP ve MySQL geliştirme ortamı kurun.
2. Projeyi indirin ve web sunucusunun kök dizinine yerleştirin.
3. MySQL üzerinden `yc196502005` adında bir veritabanı oluşturun.
4. `yc196502005.sql` dosyasını phpMyAdmin üzerinden içe aktarın.
5. `source/include/baglan.php` dosyasındaki veritabanı bağlantı ayarlarını kendi yerel ortamınıza göre düzenleyin.
6. Projeyi aşağıdaki adres üzerinden açın:

```text
http://localhost/yc196502005/
```

## Geliştirme Notu

Bu proje eğitim ve uygulama geliştirme amacıyla hazırlanmıştır. Mevcut kaynak kodunda SQL Injection, düz metin parola saklama, oturum ve yetkilendirme kontrolleri ile dosya yükleme güvenliği gibi iyileştirilmesi gereken noktalar bulunmaktadır.

Üretim ortamında kullanılmadan önce güvenlik açıklarının giderilmesi ve gerekli kontrollerin uygulanması gerekmektedir.
