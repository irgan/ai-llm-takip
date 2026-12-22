# #3 Google / DeepMind — Gemini ailesi

Tip: Laboratuvar (kalıcı) · İlk görülme: 2026-07-27 · Son güncelleme: 2026-12-22

## Şu anki durum

Google'ın güncel model ailesi Gemini 4'tür: Argon (genel kullanım), Carbon (en güçlü, 10 Kasım), Hydrogen (12 Kasım) ve Neon. 18 Aralık'ta hız ve verimlilik odaklı Gemini Helium çıktı; 16 Aralık'ta ise siber savunma için Gemini Titanium duyuruldu, ama yalnızca onaylı kurumlara açık. Bunların yanında metin üretmek yerine sabit cevaplar için olasılık skoru veren, çıktı ücreti alınmayan "karar modelleri" serisi var; 15 Aralık'ta Gemini Decision 2 çıktı. Sağlık alanında MedGemma 2 (3 Aralık) ve EmbeddingGemma for Biomedicine (17 Aralık) gibi açık, küçük modeller yayımlanıyor. Düzenleme tarafında Google, Gemini'yi 13 yaş altı çocuklara ebeveyn izni almadan sunduğu iddiasıyla FTC'ye 1 milyar dolar ödemeyi kabul etti (#34).

## Kronoloji

- **2026-12-22 — Gemini Helium (18 Aralık).** Hız ve verimlilik için tasarlanmış yeni model: Google'a göre varsayılan düşünme ayarında Gemini Hydrogen'ın üst zekâ puanını %40'tan fazla daha az çıktı token'ıyla yakalıyor, Artificial Analysis Intelligence Index'te en yüksek düşünme düzeyinde 55 puan alıyor (Hydrogen: 50; şirketin aktardığı rakam). 1 milyon token bağlam ve API için yeniden getirilen "minimal" düşünme düzeyi var; fiyat 1 milyon token için 1,50 dolar girdi / 7,50 dolar çıktı. Gemini API, AI Studio, Antigravity ve Gemini for business'ta aynı gün açıldı; Gemini uygulamasında tüm kullanıcılarda (ücretsiz kullanıcılarda otomatik model seçimiyle), Aramada AI Mode'da Pro ve Ultra abonelerinde. Kaynak: blog.google (birincil). Not: 19 Aralık raporunda yer almamıştı.
- **2026-12-22 — Gemini Titanium (16 Aralık).** Google'ın siber savunma modeli; zafiyet keşfi, exploit geliştirme, sızma testi, yama, kötü amaçlı yazılım tersine mühendisliği, güvenlik operasyonları ve AI red-team'i kapsıyor. Genel erişime açık değil: onaylı kritik altyapı işletmecileri, müttefik hükümetler ve yetkili red-team sağlayıcıları için yeni "Fairwind Beacon" kademesi var; seçilmiş ortaklar API'yi 1 milyon token için 6 dolar girdi / 30 dolar çıktıyla kullanabiliyor, Gemini for business ve CodeMender'a kademeli açılış "önümüzdeki haftalarda" planlanıyor. Google'ın kendi ölçümlerine göre SEC-bench Pro'da %92,2 (pass@1), ExploitBench PLUS'ta %63,5 başarılı Chrome kod çalıştırma; beş araştırmacı 48 saatte 100'den fazla sıfırıncı gün açığı bildirmiş (ifşa bekliyor). Kaynak: blog.google (birincil; ölçümler şirkete ait). Not: 19 Aralık raporunda yer almamıştı (#55).
- **2026-12-19 — Gemini Decision 2 (15 Aralık).** Google, metin yerine sabit cevap kümesi için olasılık skoru döndüren yeni karar modelini yayımladı. Google'ın kendi tablosuna göre Artificial Analysis Decision Index'te 79 puan aldı (Decision 1: 66), uçtan uca gecikmesi 120–170 ms. Fiyat 1 milyon girdi token'ı için 0,10 dolar, çıktı ücretsiz; tek istekte 256 bin token bağlam. Google AI Studio'da ve Gemini for business'ta önizleme olarak kullanılabiliyor. Kaynak: blog.google (birincil). Not: 16 Aralık raporunda doğrulanamadığı için yer almamıştı.
- **2026-12-19 — EmbeddingGemma for Biomedicine (17 Aralık).** Tıbbi görüntü, klinik kayıt ve hücre verisinde arama için açık "embedding" modelleri yayımlandı: 270M (yalnızca metin), 440M (metin ve görüntü) ve 740M parametrelik birleşik sürüm. Google'a göre model kartındaki 33 kıyas testinin 32'sinde temel modelleri, 27 görüntü ve klinik metin görevinin 26'sında MedSigLIP'i geçiyor. 200 MB'ın altındaki sürümler internet olmadan cihazda çalışabiliyor; kullanım HAI-DEF şartlarına tabi. Kaynak: blog.google (birincil).
- **2026-12-10 — Gemini Transcribe 1 ve Nano Banana 3 (8–10 Aralık; doğrulanmadı).** Bültenlere göre Google yeni bir konuşmadan-yazıya modeli ve nesne düzeyinde düzenleme yapabilen Nano Banana 3 görüntü modelini tanıttı; Google'ın kendi sayfaları açılamadı.
- **2026-12-04 — MedGemma 2 (3 Aralık).** Tıbbi kullanım için açık model ailesinin yeni sürümü yayımlandı.
- **2026-11-16 — Gemini 4 Hydrogen ve Orchestrator (12 Kasım).** Hydrogen, Artificial Analysis Intelligence Index'te 51 puan aldı. Orchestrator, planlamayı Carbon'a, uygulamayı Hydrogen'a yaptırarak Carbon'a yakın başarıyı daha az kotayla sağlıyor (Google'ın ölçümü).
- **2026-11-13 — Gemini 4 Carbon ve Decisions API (10–11 Kasım).** Carbon, 1 milyon token için 4/20 dolar fiyatla çıktı. Karar modelleri için Decisions API açıldı (Decision 1).
- **Eski dönem özeti (Temmuz–Kasım).** Gemini 4 Argon 13 Ekim'de genel kullanıma açıldı. Genie 4 dünya modeli, TPU 8tx ve TPU 8i Max çipleri, AlphaGenome 2 ve Gemini–Google Wallet bağlantısı (#45) bu dönemde duyuruldu. Konu 28 Eylül'de kısa süre arşivlenip 5 Ekim'de geri dönmüştü.

## İzlenecekler

- Lyria 4 müzik modeli (Google blogunda Aralık başlığıyla görüldü; ayrıntı incelenmedi).
- Titanium'un Gemini for business ve CodeMender'a açılış tarihi (#55).
- FTC uzlaşması sonrası okullarda ve çocuk hesaplarında yapılacak değişiklikler (#34).
