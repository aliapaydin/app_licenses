# app_licenses

Uygulamaların kullanım (lisans) durum dosyaları. **Gizli depo.**

| Uygulama | Dosya |
|---|---|
| Zeytinyağı Üretim Otomasyonu (ApaydinOtomasyon) | [`apaydin_otomasyon/lisans.txt`](apaydin_otomasyon/lisans.txt) |

## Nasıl çalışır

Program her açılışta kendi dosyasını GitHub API ile, yalnızca bu depoyu **okuma** yetkisi olan bir erişim anahtarıyla (fine-grained token) okur.
Dosyayı GitHub'da düzenleyip kaydetmek yeterlidir; değişiklik genellikle 1 dakika içinde geçerli olur.

## Dikkat

- Bu depoyu **silmeyin, adını değiştirmeyin**, dosyaların yerini değiştirmeyin.
- Programdaki okuma anahtarının **süresi dolarsa** ya da anahtar silinirse programlar dosyayı okuyamaz;
  son bilinen durumla 7 gün çalışır, sonra kilitlenir. Anahtarı yenilemek gerekirse programın yeni sürümü dağıtılmalıdır.
