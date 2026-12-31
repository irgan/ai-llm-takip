# #29 Mistral AI

Tip: Laboratuvar (kalıcı) · İlk görülme: 2026-09-14 · Son güncelleme: 2026-12-31

## Şu anki durum

Avrupa'nın en büyük model geliştiricisi Mistral, Eylül'de 3 milyar euroluk yatırım aldı ve ağırlıklarını açık yayımladığı modellerle ilerliyor. 17 Aralık'ta Nvidia ile geliştirdiği Mistral 5 ailesinin ilk iki modelini (Nano ve Flash) önizleme olarak yayımladı. Bu modeller "Mistral Ecosystem Open-Weight" lisansıyla geliyor: kullanım ücretsiz, ancak modeli barındırıp hizmet olarak sunanlar ve büyük gelirli şirketler için ücretli. 22 Aralık'ta Mistral, bilimsel keşfe odaklanan yeni bir araştırma ekibi olan Mistral Discovery'yi tanıttı. 27 Aralık'ta Mistral, kodlama ve ofis ajanı Vibe'ın bulut kum havuzlarından bazılarına Kasım başında yetkisiz erişim olduğunu doğruladı (#12).

## Kronoloji

- **2026-12-31 — Vibe kum havuzlarında güvenlik olayı (olay 3–4 Kasım; açıklama 27 Aralık; önceki raporlarda eksik kalmıştı).** Mistral, Vibe Code ve Vibe Work'ün kum havuzlarından sınırlı sayıda olana yetkisiz erişim olduğunu söyledi; olay saatler içinde kontrol altına alındı, çalınan kimlik bilgileri iptal edildi, etkilenen ortamlar kapatıldı ve etkilenen müşterilere doğrudan haber verildi; kaynak kod, dosya, oturum geçmişi ve kimlik bilgilerinin erişilebilir olmuş olabileceği bildirildi. Mistral'in kendi haberler sayfasında bu konuda bir yazı yok; bilgi AFP, BleepingComputer ve The Next Web haberlerinden. Ayrıntılar #12'de.
- **2026-12-25 — Mistral Discovery (22 Aralık; 22 Aralık raporunda yer almamıştı).** Mistral, fizik, kimya ve matematik gibi alanlarda bilimsel keşfe odaklanan, yaklaşık on iki bilim insanından oluşan ve büyütülmesi planlanan yeni bir ekip kurduğunu duyurdu; ekip kısmen Bell Laboratuvarları örnek alınarak tasarlanmış, yöntemlerini, veri kümelerini ve düşünce izlerini açık yayımlayacağını söylüyor. CNRS, INRIA, CERN, ASML, Samsung ve École Polytechnique ile ortaklıklar sayılıyor; CNRS ve INRIA ile açık bir matematik veri kümesi hazırlanıyor. Yazıdaki rakamlar şirketin kendi iddiaları: Mistral 5 Flash 422 milyar parametreli, Nano ise Erdős problemlerinden dördünün çözümünü bir öğrenci dizüstü bilgisayarında 3 doların altında üretmiş; IMO'da Flash ve Claude Fable 5'in ikisi de 42 üzerinden 42 almış (Flash 1 dolardan az, Claude yaklaşık 51 dolar maliyetle); 5 Aralık Putnam yarışmasında iki Mistral modeli 12 sorunun 11'ini çözmüş. Bağımsız doğrulama yok. Kaynak: mistral.ai (birincil). Bkz. #39.
- **2026-12-19 — Mistral 5 Nano ve Flash (17 Aralık, önizleme).** Nano 95 milyar toplam / 7 milyar aktif parametreli ve tek bir Nvidia Hopper GPU'da çalışabiliyor; Flash 422 milyar toplam / 24 milyar aktif parametreli. Ağırlıklar Hugging Face'te; API fiyatı 1 milyon token için Flash'ta 0,21 dolar girdi / 0,60 dolar çıktı, Nano'da 0,105 / 0,30 dolar. Mistral'in kendi ölçümüne göre Flash, Artificial Analysis Intelligence Index'te 40,4 puan aldı ve Nano, Mistral'in iç kodlama testinde bir önceki büyük model Large 4'ü geçiyor. Bağlam penceresi açıklanmadı. Kaynak: mistral.ai/news/mistral-5 (birincil).
- **2026-12-04 — Clipstral (30 Kasım).** Metin ve görseli birlikte işleyen 1,24 milyar parametreli, Apache lisanslı embedding modeli.
- **2026-11-07 — Mistral Studio genişletmesi (5 Kasım).** Yönetilen ajanlar, iş akışları ve değerlendirme araçları; bulut, özel ağ ve şirket içi kurulum seçenekleri.
- **2026-11-01 — Mistral Large 4 açık ağırlık (29 Ekim).** 1 trilyon toplam / 52 milyar aktif parametreli model açık ağırlık olarak yayımlandı; API fiyatı 0,70/2,10 dolar.
- **Eski dönem özeti (Eylül–Ekim).** 8 Eylül'de 3 milyar euroluk D serisi yatırım; 6 Ekim'de Large 4 önizlemesi; CERN ile "Flare" işbirliği.

## İzlenecekler

- Mistral 5'in daha büyük modelleri ve önizlemeden çıkış tarihi.
- Mistral 5'in bağlam penceresi ve bağımsız ölçümleri.
- Mistral Discovery'nin açık veri kümesi ve ilk ortak çalışmalarının yayımlanması.
- Mistral'in olayın kapsamı ve müşteri verileri hakkında yazılı bir açıklama yapıp yapmayacağı (#12).
