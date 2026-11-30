# app_licenses

Uygulamaların kullanım (lisans) durumu ve güncelleme bildirimi dosyaları.

| Uygulama | Lisans durumu | Güncelleme bildirimi |
|---|---|---|
| Zeytinyağı Üretim Otomasyonu (ApaydinOtomasyon) | [`apaydin_otomasyon/lisans.txt`](apaydin_otomasyon/lisans.txt) | [`apaydin_otomasyon/surum.txt`](apaydin_otomasyon/surum.txt) |

## Nasıl çalışır

Program her açılışta kendi dosyasını GitHub'dan **anahtarsız** okur (sürüm 3.5 ve sonrası).
Dosyayı GitHub'da düzenleyip kaydetmek yeterlidir; değişiklik genellikle 1 dakika içinde geçerli olur.

Dosyaları herkes okuyabilir, ama yalnızca depo sahibi değiştirebilir. Programı kapatma ve güncelleme
yayınlama yetkisi buradan gelir; güncellemeler ayrıca SHA-256 ile doğrulanır.

## Dikkat

- **Dosyalar herkese açıktır:** satırların yanına müşteri / firma adı, telefon veya kişisel not yazmayın.
  Yalnızca kurulum kodlarını (`AO-...`) yazın; hangi kodun kime ait olduğunu kendi bilgisayarınızda tutun.
- Bu depoyu **silmeyin, gizli yapmayın, adını değiştirmeyin**, dosyaların yerini değiştirmeyin.
  Programlar dosyayı okuyamazsa son bilinen durumla 7 gün çalışır, sonra kilitlenir.
- Sürüm 3.4 ve öncesi dosyayı eski bir okuma anahtarıyla okur. Tüm kurulumlar 3.5'e geçmeden
  o anahtar iptal edilmemelidir.
