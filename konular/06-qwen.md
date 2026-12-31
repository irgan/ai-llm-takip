# #6 Alibaba / Qwen

Tip: Laboratuvar (kalıcı) · İlk görülme: 2026-07-27 · Son güncelleme: 2026-12-31

## Şu anki durum

Alibaba'nın güncel ailesi Qwen 4'tür. En büyük modeli Qwen4-Max (16 Kasım) yaklaşık 2,4 trilyon parametreli ve ağırlıkları kapalı; buna karşılık cihazda çalışmaya uygun Qwen4-35B-A3B (4 Aralık) Apache-2.0 lisansıyla açık ve 1 milyon token bağlamı destekliyor. Qwen modelleri açık ağırlık ekosisteminin en çok kullanılan temeli olmaya devam ediyor; başka şirketler de kendi modellerini Qwen üzerine kuruyor. Alibaba'nın müzik modeli HappyShrimp 2.0 da 25 Aralık'ta çıktı (aşağıda). 30 Aralık'ta Alibaba görsel üretim ve düzenleme modeli Qwen-Image-3.5'i duyurdu; ağırlıkları kapalı, yalnızca API ile sunuluyor (aşağıda).

## Kronoloji

- **2026-12-31 — Qwen-Image-3.5 (30 Aralık).** Alibaba'nın yeni görsel üretim ve düzenleme modeli metinden görsele, görselden görsele ve çok turlu düzenleme yapıyor; Qwen'in duyuru sayfası e-ticaret, marka reklamı ve film storyboard'unu kullanım örnekleri olarak sayıyor. The Decoder'ın aktardığına göre Alibaba, önceki sürüme göre daha hızlı üretim, daha iyi talimat takibi ve düzenlenmeyen bölgelerin daha iyi korunduğunu, 100'den fazla art arda düzenlemede piksel düzeyinde tutarlılık sağlandığını (Alibaba'nın kendi demoları: Mona Lisa üzerinde 500 kıyafet değişimi, 158 adımlı bir el yazısı mektup), istek başına en çok 10 referans görsel alındığını, doğrudan RGBA (saydam arka planlı) görsel üretildiğini ve onlarca dilde yazı çizilebildiğini söylüyor; web araması yapan bir "ajan modu" da var ama ayrıntısı verilmemiş. Uluslararası API fiyatı 1K görsel için 0,012 dolar, 2K görsel için 0,024 dolar; Alibaba bunun Qwen-Image-3.0'dan %60'a kadar ucuz olduğunu söylüyor. Ağırlıklar açık değil, lisans bilgisi yok ve bağımsız ölçüm yok; tüm iddialar şirketin kendisine ait. Kaynak: qwen.ai (birincil), The Decoder.
- **2026-12-28 — HappyShrimp 2.0 müzik modeli (25 Aralık; önceki raporlarda eksik kalmıştı).** Alibaba'nın müzik üretim modeli, 10 dakikaya kadar şarkı üretebiliyor, bir şarkıcının söyleyiş biçimini, telaffuzunu ve bölgesel aksanını taklit edebiliyor, en çok üç referans ses kaydını (melodi, ses rengi, tarz) birleştirebiliyor ve şarkının yalnızca bir bölümünü ya da sözlerini baştan üretmeden değiştirmeye izin veriyor; iki sesli düet de destekleniyor. Çin'de web ve Android uygulamasından kullanılabiliyor ve API açıldı. Ses taklidi rıza ve telif sorularını gündeme getiriyor; TechNode haberi rıza önlemlerinden söz etmiyor. Kaynak: Alibaba Cloud Model Studio kılavuzu (birincil), IT Home ve TechNode.
- **2026-12-19 — Matilda Quokka 1 (doğrulanmadı).** The Neuron'a göre Avustralyalı Maincode, iki Qwen modelinden türettiği 40 milyar parametreli açık bir akıl yürütme modeli yayımladı; performans iddiaları şirkete ait, birincil sayfa açılmadı.
- **2026-12-10 — HappyWan video modeli (8 Aralık; doğrulanmadı).** Bülten aktarımına göre Alibaba tek seferde 45 saniyelik, diyalog ve müzikli video üreten bir model tanıttı.
- **2026-12-07 — Qwen4-35B-A3B (4 Aralık).** Cihazda çalışmaya uygun, Apache-2.0 lisanslı, 1 milyon token bağlamlı açık model yayımlandı. Aktif parametre sayısı kaynaklarda 3B ile 3,8B arasında çelişkili veriliyor; model kartı 3B diyor. Bir GitHub projesinin modeli 8 GB belleğe sahip iPhone'da çalıştırdığı iddiası doğrulanamadı.
- **2026-11-16 — Qwen4-Max (16 Kasım).** Alibaba'nın en güçlü modeli yaklaşık 2,4 trilyon toplam / 71 milyar aktif parametreyle çıktı; ağırlıkları açık değil. Kaynak: Alibaba Cloud basın odası (birincil).
- **Eski dönem özeti (Temmuz–Kasım).** Qwen 3.8 ailesi ve QwenWork platformu yazın çıktı; Qwen 4 serisi 22 Eylül'de duyuruldu. Konu 20 Ekim'de arşivlenip 1 Kasım'da geri dönmüştü.

## İzlenecekler

- Qwen4-Max'in ağırlıklarının açılıp açılmayacağı.
- HappyShrimp 2.0'ın Çin dışında açılıp açılmayacağı ve ses taklidi için rıza önlemleri.
- Qwen-Image-3.5 için bağımsız görsel kalitesi ölçümleri; ağırlıkların açılıp açılmayacağı.
