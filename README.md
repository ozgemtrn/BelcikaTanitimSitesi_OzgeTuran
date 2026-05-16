# Belçika Tanıtım Web Sitesi

Bu proje, Belçika'yı tanıtmak amacıyla yapılmış çok sayfalı bir web sitesidir. Saf HTML ve CSS kullanılarak yazılmıştır, herhangi bir framework veya kütüphane kullanılmamıştır.

---

## Dosyalar

```
belgica-sitesi/
├── index.html
├── kultur.html
├── sehirler.html
├── iletisim.html
├── style.css
└── README.md
```

---

## Nasıl Açılır

Tüm dosyaları aynı klasöre koy. `index.html` dosyasını tarayıcıda aç, çalışır. VS Code kullanıyorsan Live Server eklentisiyle de açabilirsin.

Fontlar Google Fonts üzerinden yüklendiği için internet bağlantısı gerekiyor.

---

## Sayfalar

**Ana Sayfa** — Hero alanı, neden Belçika bölümü ve ülke hakkında kısa bilgiler.

**Kültür ve Tarih** — Belçika tarihini anlatan bir zaman tüneli ve öne çıkan kültürel değerler.

**Şehirler** — Brüksel, Bruges, Gent, Antwerp ve Liège hakkında kısa tanıtımlar.

**İletişim** — Haber bültenine kayıt formu ve iletişim bilgileri.

---

## Tasarım Hakkında

Renk paleti Belçika bayrağından ilham alınarak oluşturuldu; siyah, altın ve kırmızı tonları kullanıldı. Başlıklarda Playfair Display, gövde metninde ise Lato fontu tercih edildi, ikisi de Google Fonts üzerinden dahil edildi.

Tüm sayfa düzenleri Flexbox ile kuruldu. Grid veya hazır bir layout sistemi kullanılmadı. Küçük ekranlarda düzen dikey hale geçecek şekilde media query yazıldı.

---

## Teknik Notlar

Projede dört farklı Flexbox layout kullanıldı. Hero bölümünde yatay iki sütun, özellikler bölümünde üç yan yana kart, hakkında bölümünde metin ve istatistik kutusu, kültür sayfasında ise dikey zaman tüneli.

İletişim sayfasındaki form; ad, soyad, e-posta, ilgi alanı seçimi ve onay kutusu içeriyor. Gönderim sonrası başarı mesajı küçük bir JavaScript fonksiyonuyla gösteriliyor.

---

*Proje bir ülke tanıtım sitesi örneği olarak geliştirilmiştir.*
