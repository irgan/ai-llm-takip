# #46 Tencent Hunyuan

Tip: Laboratuvar (kalıcı) · İlk görülme: 2026-11-22 · Son güncelleme: 2026-12-31

## Şu anki durum

Tencent'in güncel dil modeli ailesi Hunyuan Hy4'tür (Tencent artık "Hy" markasını kullanıyor); Hy4 Flash yaklaşık 224 milyar toplam / 12 milyar aktif parametreli, 1 milyon token bağlamlı ve metin ile görseli işleyebiliyor. Görsel üretimde Hy Image 3.5'in kesin sürümü 16 Aralık'ta duyuruldu. Tencent 2 Aralık'ta Hy4'ün açık matematik problemlerinde 65 çözüme ulaştığını yazdı (şirket iddiası, #39). Hugging Face'te hem Hy4 (yaklaşık 770 milyar toplam / 49 milyar aktif parametreli, metin ve görsel anlayan amiral gemisi) hem de Hy4 flash model kartları indirilebilir olarak listeleniyor; yani ağırlıklar açık. Tencent hakkındaki bilgilerin bir kısmı hâlâ bülten aktarımına dayanıyor; şirketin kendi sayfaları her çalışmada kontrol edilmeli. Tencent 22 Aralık'ta metin, görsel ya da panoramadan gezilebilir ve sonradan düzenlenebilir 3 boyutlu dünyalar üreten Hy World 3'ü tanıttı. Hugging Face'te ayrıca 23–24 Aralık'ta yayımlanan Hy4.1 flash (yaklaşık 220 milyar parametre) listeleniyor.

## Kronoloji

- **2026-12-31 — Hy4.1 flash (23–24 Aralık; önceki raporlarda eksik kalmıştı).** Hugging Face'in trend listesinde tencent/Hy4.1-flash, metin ve görsel anlayan, yaklaşık 220 milyar parametreli bir model olarak görülüyor; model sayfalarının yayın tarihi iki ikincil sitede 23 ve 24 Aralık diye değişiyor. AIBase'e göre Tencent modeli halka açık beta olarak sundu ve Hy4'ün günde 100 trilyon token'ı aştığını söyledi; bu rakamlar tek ikincil kaynakta, doğrulanmadı. Güvenilirlik: Hugging Face listesi (birincil, yalnızca varlık için).
- **2026-12-28 — Hy World 3 (22 Aralık; arXiv raporu 21 Aralık; önceki raporlarda eksik kalmıştı).** Tencent Hunyuan, metinden, tek ya da birden çok görselden veya panoramadan gezilebilir ve düzenlenebilir 3 boyutlu dünyalar üreten bir dünya modeli tanıttı: sistem 8K bir panorama üretiyor, bunu 3 boyutlu Gauss nokta bulutu temsiline dönüştürüyor ve bir kodlama ajanı sahnedeki nesneleri değiştirip taşıyabiliyor (haberdeki örnekte bir sandalye Blender'da yerinden oynatıldı). Tencent'in kendi değerlendirmesinde insan değerlendiriciler modele 5 üzerinden 3,07 verdi; karşılaştırılan Hy-World 2.1 için 2,71, Marble 1.1-Plus için 2,67, Lyra 2.0 için 1,50 (şirketin kendi ölçümü, bağımsız doğrulama yok). Ağırlıkların açık olup olmadığı haberlerde belirtilmiyor. Kaynak: TechNode, Pandaily (birbirinden bağımsız iki haber); Tencent'in teknik raporu arama sonuçlarında görüldü.
- **2026-12-22 — Hy Image 3.5 kesin sürüm (16 Aralık) ve matematik çalışması (2 Aralık).** Tencent Hy'nin araştırma sayfasında Hy Image 3.5 kesin sürümü 16 Aralık'ta, "Açık modelleri matematikçilerin yardımcısı yapmak" yazısı 2 Aralık'ta, HyBioBench (yaşam bilimleri ajan değerlendirme ölçütü) 30 Kasım'da listeleniyor. Matematik yazısında Tencent 140 açık problemden Hy4'ün 65'ini çözdüğünü ve çözümleri, düşünce izlerini ve HyProver sistemini açık yayımladığını söylüyor (şirketin kendi iddiası). Kaynak: hunyuan.tencent.com (birincil). Bu, 19 Aralık'taki doğrulanmamış TechNode aktarımını birincil kaynakla teyit ediyor.
- **2026-12-22 — Hy4 ağırlıkları (arama sonuçlarında görüldü).** Hugging Face'teki tencent/Hy4 sayfası modeli 770 milyar toplam / 49 milyar aktif parametreli bir uzman karışımı olarak, tencent/Hy4-flash sayfası ise Hy4 flash, Hy4 flash-FP8 ve Hy4 flash-base'in Hugging Face, ModelScope ve AtomGit'te açık ağırlık yayımlandığını yazıyor; Hy4 flash'ın değerlendirme sonuçları şirketin kendi ölçümü. Kaynak: huggingface.co model kartları (birincil; sayfalar doğrudan açılmadı, arama sonuçlarında görüldü).
- **2026-12-19 — Hy Image 3.5 (17 Aralık; doğrulanmadı).** TechNode'a atfen yapılan habere göre Tencent Cloud'da görsel başına yaklaşık 0,03 dolara 2K görsel üreten ve beş referans görsele kadar kabul eden yeni model çıktı; TechNode sayfası açılmadı.
- **2026-11-28 — DFly2 (doğrulanmadı).** Tencent'in açık kaynak bir çıkarım hızlandırıcısı yayımladığı bildirildi; iddialar şirkete ait.
- **2026-11-22 — Hy4 Flash (18 Kasım).** Yaklaşık 224 milyar / 12 milyar aktif parametre, 1 milyon token bağlam, metin ve görsel girdi.

## İzlenecekler

- Hy Image 3.5'in fiyat ve ağırlık bilgisi; Hy4 ailesinin yeni modelleri.
- Hy World 3'ün erişim biçimi ve ağırlıkların açılıp açılmayacağı.
